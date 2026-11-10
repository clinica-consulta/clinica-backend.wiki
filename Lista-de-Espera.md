# Lista de Espera

A lista de espera é **por horário**: o paciente quer um horário que já está ocupado (médico + data + hora) e entra na fila dele. Se o horário vagar, ele recebe a oferta.

Código: `src/services/filaEsperaService.js`, `src/controllers/filaEsperaController.js`, modelo `src/models/FilaEspera.js`.

## Ideia em uma frase

Quem entra na lista **já sai com uma consulta marcada** (a alternativa). Se o horário desejado vagar e ele aceitar, essa consulta **muda** para o horário desejado. Se não, a alternativa continua valendo.

## Números importantes

| Regra | Valor | Constante |
|---|---|---|
| Pessoas por horário | até **5** | `LIMITE_POR_HORARIO` |
| Prazo da oferta | **2 horas**, ou até o horário começar (o que vier primeiro) | `PRAZO_OFERTA_MINUTOS = 120` |
| Frequência da rotina | a cada **1 minuto** | `iniciarEncerramentoAutomatico` |

## Status de uma entrada

| Status | Significado |
|---|---|
| `Aguardando` | Na fila, esperando a vez |
| `Oferecido` | O horário vagou e está reservado para essa pessoa até `oferta.expiraEm` |
| `Convidado` | Só nas entradas antigas (fila por especialidade, de versões anteriores) |

Entradas que saem da lista (aceitas, recusadas, vencidas ou de horário que já passou) são **apagadas**.

## Ordem da fila

1. Prioridade `Alta` primeiro.
2. Depois, ordem de chegada (`createdAt`).

A posição (`posicao`) aparece em cada item de `GET /api/fila-espera` (1 = a próxima a receber a vaga). Pela API atual, toda entrada nova nasce com prioridade `Normal`.

## Entrar na lista

`POST /api/fila-espera` (paciente ou equipe):

```json
{
  "profissional": "<id>",
  "data": "2026-11-20",
  "hora": "09:00",
  "alternativa": { "profissional": "<id>", "data": "2026-11-21", "hora": "10:00" }
}
```

Checagens, na ordem:

1. Paciente, médico, data e hora informados.
2. O horário ainda não passou.
3. O médico existe.
4. O horário está **ocupado** por consulta não cancelada. Se estiver livre: "Esse horário está livre: é só agendar direto".
5. A consulta do horário não é do próprio paciente.
6. O paciente é elegível ([RN03](Regras-de-Negocio#rn03--elegibilidade-para-agendar)).
7. Ele ainda não está nessa lista.
8. A lista tem menos de 5 pessoas.
9. Alternativa:
   - `consultaAlternativa`: uma consulta **aberta** dele que já existe; ou
   - `alternativa`: um horário livre, que é **agendado na hora** com todas as regras normais (e o e-mail "Consulta marcada");
   - sem nenhuma das duas: o **paciente** recebe **422** "Escolha também um horário livre como alternativa". A **recepção** pode pôr alguém na lista sem alternativa (por exemplo, quem já combinou outra consulta por telefone).

A recepção recebe a notificação "Entrada na lista de espera" com a posição.

## Quando o horário vaga

`oferecerVaga({ profissional, data, hora })` é chamada quando:

- uma consulta é **cancelada**;
- uma consulta é **remarcada** (o horário antigo vaga);
- alguém **aceita** uma oferta e libera o horário alternativo;
- alguém com oferta **recusa** ou **sai** da lista;
- uma oferta **vence** (rotina);
- a rotina de minuto em minuto encontra um horário livre com lista.

Ela não faz nada se o horário já passou, se ainda está ocupado, se já há uma oferta valendo ou se ninguém está aguardando. Senão, o primeiro `Aguardando` vira `Oferecido`, com `oferta.expiraEm` = agora + mín(2 h, tempo até o horário).

O paciente é avisado:

- **portal:** "O horário que você esperava vagou", com `acao: "fila"` e o campo `fila` apontando para a entrada;
- **e-mail:** "O horário que você esperava vagou", com especialidade, médico, data, hora e "Reservado até", e o botão "Ficar com este horário".

Enquanto a oferta vale, o horário aparece como **reservado** para os outros (`GET /consultas/ocupados` traz `reservado: true`) e não entra nos horários livres de ninguém além da pessoa da oferta.

## Aceitar

`POST /api/fila-espera/:id/aceitar`

1. A entrada precisa estar `Oferecido` (senão **409** "Ainda não chegou a sua vez nesse horário").
2. A oferta não pode ter vencido (**409** "O prazo para ficar com esse horário terminou").
3. O horário ainda precisa estar livre para ele (**409** "Esse horário não está mais disponível").
4. Com consulta alternativa: ela **passa para o horário desejado** (médico, especialidade, data e hora), volta a `Agendada`, sem confirmação, sem pedido e sem aviso do dia. O histórico registra a troca. O paciente recebe o e-mail "Você ficou com o horário da lista de espera" e o horário alternativo liberado é oferecido à lista **dele**.
5. Sem alternativa: uma consulta nova é marcada no horário desejado.
6. A entrada é apagada e a recepção recebe "Horário da lista de espera aceito".

A resposta é a consulta no novo horário.

## Recusar ou sair

`DELETE /api/fila-espera/:id` apaga a entrada. Se ela estava com oferta, a vaga passa para o próximo na hora. A consulta alternativa continua marcada.

## Expiração e rotina automática

A cada minuto, `rotinaDaFila()`:

1. Ofertas vencidas: apaga a entrada, avisa o paciente ("Prazo do horário da lista de espera terminou", dizendo que a alternativa continua marcada) e oferece ao próximo.
2. Entradas de horários que **já passaram**: apaga.
3. Para cada horário com lista ativa: tenta oferecer a vaga (útil se o horário vagou sem passar pelos gatilhos acima).

## Diagrama de sequência

```mermaid
sequenceDiagram
    autonumber
    actor P2 as Paciente na fila
    actor P1 as Paciente do horário
    participant A as API
    participant R as Rotina (1 min)
    P2->>A: POST /fila-espera { horário desejado, alternativa }
    A->>A: confere ocupado, elegível, até 5, não repetido
    A->>A: marca a consulta alternativa
    A-->>P2: 201 { posicao, consultaAlternativaCriada }
    P1->>A: PATCH /consultas/:id/status { Cancelada }
    A->>A: oferecerVaga: 1º da fila vira "Oferecido" (até 2 h)
    A-->>P2: portal (acao "fila") + e-mail "O horário que você esperava vagou"
    alt aceita dentro do prazo
        P2->>A: POST /fila-espera/:id/aceitar
        A->>A: consulta alternativa muda para o horário desejado
        A->>A: oferecerVaga no horário alternativo liberado
        A-->>P2: consulta + e-mail "Você ficou com o horário da lista de espera"
    else recusa
        P2->>A: DELETE /fila-espera/:id
        A->>A: oferecerVaga para o próximo
    else prazo vence
        R->>A: rotinaDaFila
        A->>A: apaga a entrada e oferece ao próximo
        A-->>P2: portal "Prazo do horário da lista de espera terminou"
    end
```

## Endpoints

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/fila-espera` | Paciente (as dele), Equipe (todas) | Lista, com `posicao`. Filtro `status` |
| POST | `/api/fila-espera` | Paciente, Equipe | Entra na lista |
| POST | `/api/fila-espera/:id/aceitar` | Paciente (a dele), Equipe | Fica com o horário |
| DELETE | `/api/fila-espera/:id` | Paciente (a dele), Equipe | Sai ou recusa |

Erros e corpos em [Referência da API](Referencia-da-API#lista-de-espera-fila-espera).

## Entradas antigas

Antes da versão 1.13.0 a fila era por **especialidade** (com `preferencia` e status `Convidado`). Essas entradas ainda podem existir (o seed de demonstração cria algumas). Elas não têm `profissional`, `data` e `hora`, aparecem com `posicao: null` e não participam das ofertas.
