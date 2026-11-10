# Ciclo de Vida da Consulta

Esta página explica os status de uma consulta, quando cada um pode ser aplicado e por quem. O código está em `src/controllers/consultaController.js` (`alterarStatus`, `remarcar`, `enviarLembrete`) e `src/services/cicloConsultaService.js`.

## Status

São seis status (`Consulta.STATUS`):

| Status | Significado | Aberto? |
|---|---|---|
| `Agendada` | Marcada, ainda sem confirmação do paciente | Sim |
| `Confirmada` | O paciente confirmou a presença | Sim |
| `Remarcada` | Mudou de data; espera nova confirmação | Sim |
| `Realizada` | O atendimento aconteceu | Não |
| `Cancelada` | Cancelada antes do horário; o horário foi liberado | Não |
| `Não compareceu` | O paciente faltou | Não |

Os três primeiros são os **status abertos** (`STATUS_ABERTOS`). Não existe status "Em atendimento": o atendimento é um **momento** calculado pelo relógio, não um status gravado.

## Diagrama

```mermaid
stateDiagram-v2
    state "Não compareceu" as NaoCompareceu
    [*] --> Agendada: paciente ou equipe agenda
    Agendada --> Confirmada: paciente confirma (após o pedido)
    Remarcada --> Confirmada: paciente confirma (após novo pedido)
    Agendada --> Remarcada: paciente ou equipe (antes)
    Confirmada --> Remarcada: paciente ou equipe (antes)
    Remarcada --> Remarcada: nova data (antes)
    Agendada --> Cancelada: paciente ou equipe (antes)
    Confirmada --> Cancelada: paciente ou equipe (antes)
    Remarcada --> Cancelada: paciente ou equipe (antes)
    Agendada --> Realizada: médico (atendimento) ou equipe
    Confirmada --> Realizada: médico, equipe ou automático 1 h depois
    Remarcada --> Realizada: médico (atendimento) ou equipe
    Agendada --> NaoCompareceu: médico, equipe ou automático 1 h depois
    Remarcada --> NaoCompareceu: médico, equipe ou automático 1 h depois
    Confirmada --> NaoCompareceu: médico (atendimento) ou equipe
    Realizada --> NaoCompareceu: equipe corrige (se não foi paga)
    NaoCompareceu --> Realizada: equipe corrige
    Realizada --> [*]
    Cancelada --> [*]
    NaoCompareceu --> [*]
```

A lista de espera também mexe na consulta: ao aceitar uma oferta, a **consulta alternativa** muda de data/hora (e talvez de médico) e volta a `Agendada` sem confirmação. Veja [Lista de Espera](Lista-de-Espera).

## Os três momentos

A partir do horário marcado (`data` + `hora`, no fuso `TZ_CLINICA`), a função `momentoDaConsulta` diz em que momento a consulta está:

```mermaid
flowchart LR
    A["antes<br/>até o horário marcado"] --> B["atendimento<br/>do horário até 1 h depois"] --> C["encerrada<br/>passou 1 h"]
```

| Momento | Regra | Pode acontecer |
|---|---|---|
| **antes** | agora < horário | pedido de confirmação, confirmar, remarcar, cancelar |
| **atendimento** | horário ≤ agora < horário + 60 min | registrar `Realizada` ou `Não compareceu` |
| **encerrada** | agora ≥ horário + 60 min, **ou** status já não é aberto | nada, exceto a correção pela equipe e a cobrança |

A janela de 1 hora é a constante `JANELA_MINUTOS = 60`.

## Quem pode aplicar cada status

Pela rota `PATCH /api/consultas/:id/status`:

| Status | Paciente | Profissional | Recepção / Administrador |
|---|---|---|---|
| `Confirmada` | ✔ só a própria, **antes**, depois do pedido de confirmação | — | — |
| `Cancelada` | ✔ só a própria, **antes** | — | ✔ **antes** |
| `Realizada` | — | ✔ só as dele, no **atendimento** | ✔ a qualquer momento |
| `Não compareceu` | — | ✔ só as dele, no **atendimento** | ✔ a qualquer momento |
| `Agendada`, `Remarcada` | — | — | — (a remarcação tem rota própria) |

Pela rota `PATCH /api/consultas/:id/remarcar`: paciente (a própria) e equipe, **antes** do horário, com consulta aberta.

### Ordem das checagens em `alterarStatus`

1. O status existe? Senão **400**.
2. O perfil pode aplicar esse status? Senão **403**.
3. A consulta existe e o perfil pode vê-la? Senão **404**.
4. Já está nesse status? **409** "A consulta já está como ...".
5. `Confirmada` sem pedido de confirmação (`lembreteEnviadoEm` vazio)? **409**.
6. Está `Cancelada`? **409** "A consulta foi cancelada e não pode mais ser alterada".
7. Está fechada e **não** é uma correção da equipe? **409** "A consulta já foi encerrada como ...".
8. Regras de horário (não valem quando a **equipe** registra resultado):
   - momento `encerrada` → **409** "A consulta foi encerrada: já passou 1 hora do horário marcado";
   - resultado no momento `antes` → **409** "O resultado só pode ser registrado a partir do horário da consulta";
   - confirmar ou cancelar no `atendimento` → **409** "O horário da consulta já começou: registre se ela foi realizada ou se o paciente não compareceu".
9. Tirar `Realizada` de uma consulta **paga**? **409** "Esta consulta já foi paga e não pode deixar de ser realizada".

## Confirmação: só pelo paciente, após o pedido da recepção

```mermaid
sequenceDiagram
    autonumber
    actor R as Recepção
    participant A as API
    actor P as Paciente
    R->>A: POST /consultas (ou o paciente agenda)
    A-->>P: e-mail "Consulta marcada" (ainda não confirmada)
    R->>A: POST /consultas/:id/lembrete (ou /consultas/lembretes em lote)
    A->>A: grava lembreteEnviadoEm (um único pedido)
    A-->>P: portal "Confirme sua consulta" + e-mail
    P->>A: PATCH /consultas/:id/status { "status": "Confirmada" }
    A->>A: status Confirmada, respostaConfirmacao "Confirmou"
    A-->>P: e-mail "Presença confirmada"
    A-->>R: portal "Consulta confirmada"
```

- O pedido só pode ser enviado **uma vez** por data marcada e **antes** do horário.
- Se a consulta for remarcada, o pedido é zerado: a recepção envia outro, e só então o paciente confirma a nova data.
- O pedido em lote (`POST /consultas/lembretes`) pega as consultas `Agendada`/`Remarcada`, sem resposta, de hoje em diante, sem pedido e que ainda não começaram.

## Resultado do atendimento

- O **médico** registra `Realizada` ou `Não compareceu` só das consultas dele e só na janela de atendimento (do horário até 1 h depois).
- A **recepção/administração** registra a qualquer momento, até antes do horário.

### Correção pela recepção

A equipe pode trocar o resultado entre `Realizada` e `Não compareceu` mesmo depois de encerrada:

| De → Para | O que acontece |
|---|---|
| `Não compareceu` → `Realizada` | Se o paciente for particular e não houver cobrança, nasce a cobrança pendente e ele é avisado |
| `Realizada` → `Não compareceu` (cobrança pendente) | A cobrança é cancelada (`pagamento` volta a vazio) e o histórico registra |
| `Realizada` → `Não compareceu` (cobrança paga) | **Bloqueado** (409) |

## Encerramento automático

Se ninguém registrar o resultado, a consulta é encerrada sozinha **1 hora após o horário**:

| Estava | Vira | Efeito |
|---|---|---|
| `Confirmada` | `Realizada` | Cobrança do particular + aviso "Pagamento da consulta disponível" |
| `Agendada` ou `Remarcada` | `Não compareceu` | Aviso "Sentimos sua falta" + e-mail para reagendar |

O histórico recebe "Encerrada automaticamente como ... 1 hora após o horário" e a recepção recebe a notificação "Consultas encerradas". Isso roda de minuto em minuto e também antes de cada listagem de consultas. Veja [Rotinas Automáticas](Rotinas-Automaticas).

## Cobrança

Quando a consulta de um paciente **Particular** vira `Realizada` (manual, correção ou automático), nasce `pagamento.status = "Pendente"` com o valor de `valorConsulta`. Convênio não recebe cobrança. Mesmo encerrada, a consulta continua aceitando o pagamento. Veja [Pagamentos](Pagamentos).

## Histórico

Cada mudança entra em `consulta.historico` como `{ em: "AAAA-MM-DD", texto }`. Exemplos de textos gravados:

- "Consulta criada (paciente)" / "Consulta criada (recepção)"
- "Pedido de confirmação enviado ao paciente"
- "Status alterado para Confirmada" (ou a `observacao` enviada no corpo)
- "Remarcada de 2026-11-20 09:00 para 2026-11-25 14:00"
- "Encerrada automaticamente como \"Não compareceu\" 1 hora após o horário"
- "Cobrança cancelada: a consulta deixou de constar como realizada"
- "Pagamento de R$ 150,00 via Pix (Stripe)"
- "Lembrete de pagamento enviado"
- "Trocada pelo horário da lista de espera (...); antes: ..."

## Notificações e e-mails de cada passo

| Passo | Portal | E-mail ao paciente |
|---|---|---|
| Agendar | "Informações da consulta" (recepção, médico, paciente) | "Consulta marcada" |
| Pedido de confirmação | "Confirme sua consulta" (paciente) | "Confirme sua consulta" |
| Confirmar | "Consulta confirmada" (paciente, recepção, médico) | "Presença confirmada" |
| Remarcar | "Consulta remarcada" (recepção, médico, paciente) | "Consulta remarcada" |
| Cancelar | "Horário liberado" (recepção, administração) | "Consulta cancelada" |
| Não compareceu | "Sentimos sua falta" (paciente, ação `remarcar`) | "Vamos agendar um novo horário?" |
| Realizada (particular) | "Pagamento da consulta disponível" (paciente, ação `pagamento`) | "Pagamento da consulta disponível" |
| Aviso do dia | "Sua consulta é hoje" / "Sua consulta está chegando" | mesmo assunto |

Lista completa em [E-mails e Notificações](E-mails-e-Notificacoes).
