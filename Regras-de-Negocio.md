# Regras de Negócio

As regras RN01 a RN18 são as do README do projeto. Aqui cada uma está detalhada e com o lugar onde está implementada. No fim há outras regras que o código aplica.

| Código | Resumo | Onde está |
|---|---|---|
| RN01 | Horários de 30 em 30 min, no expediente, sem consultas nem bloqueios | `agendaService.horariosDisponiveis`, `utils/datas.intervaloDeHorarios` |
| RN02 | Hoje, só horários depois da hora atual | `agendaService.horariosDisponiveis` |
| RN03 | Elegibilidade: paciente ativo, especialidade ativa, convênio, carteirinha | `agendaService.verificarElegibilidade` |
| RN04 | Cancelar libera o horário na hora | `agendaService.horariosDisponiveis`, `consultaController.alterarStatus` |
| RN05 | Remarcar volta a confirmação para "Sem resposta" | `consultaController.remarcar` |
| RN06 | Só o paciente confirma, e só depois do pedido da recepção | `consultaController.alterarStatus`, `enviarLembrete` |
| RN07 | Cobrança só do particular e só após realizada | `cicloConsultaService.prepararCobranca` |
| RN08 | Valor definido no servidor; valor menor não é aceito | `stripeService.criarSessao`, `pagamentoService.sincronizarComStripe` |
| RN09 | Desativados mantêm histórico e não aceitam agendamento | `agendaService`, controladores de status |
| RN10 | Exclusão completa de médico e paciente | `pacienteController.excluir`, `profissionalController.excluir` |
| RN11 | Antes / atendimento / encerrada e quem age em cada momento | `cicloConsultaService.momentoDaConsulta`, `consultaController.alterarStatus` |
| RN12 | Encerramento automático 1 h após o horário | `cicloConsultaService.encerrarVencidas` |
| RN13 | Consulta encerrada travada; correção pela recepção; lembrete de pagamento a cada 24 h | `consultaController.alterarStatus`, `lembrarPagamentoPendente` |
| RN14 | Aviso de ausência com convite para reagendar | `cicloConsultaService.avisarAusencia` |
| RN15 | Carteirinha completa para convênio | `models/Paciente.js` (pre-validate) |
| RN16 | Lista de espera por horário, até 5, com alternativa | `filaEsperaService.entrarNaFila` |
| RN17 | Oferta reservada por 2 h; aceitar ou passar ao próximo | `filaEsperaService.oferecerVaga`, `aceitarOferta`, `rotinaDaFila` |
| RN18 | Aviso do dia, uma única vez | `cicloConsultaService.enviarAvisosDoDia` |

---

## RN01 · Horários de 30 em 30 minutos

Os horários livres de um médico num dia são calculados assim (`horariosDisponiveis`):

1. Pega o expediente do dia da semana em `profissional.disponibilidade` (chave `"0"` a `"6"`). Dia desligado: nenhum horário.
2. Gera os horários de 30 em 30 minutos, do `inicio` (incluso) ao `fim` (excluso). Ex.: 08:00 a 12:00 → 08:00, 08:30, ..., 11:30.
3. Tira os horários com consulta **não cancelada** desse médico nesse dia.
4. Tira os horários dentro de um **bloqueio** (de `horaInicio`, incluso, até `horaFim`, excluso) em qualquer dia do período do bloqueio.
5. Tira os horários **reservados** para alguém da lista de espera com oferta válida (exceto para a própria pessoa da oferta, quando a chamada informa o paciente).

Médico inativo ou inexistente: nenhum horário. Ao agendar, se o horário pedido não estiver na lista: **409** "Horário indisponível para este profissional".

## RN02 · Horários a partir da hora atual

- Data no passado: lista vazia. Ao agendar ou remarcar: **400** "Não é possível agendar em uma data que já passou" / "Não é possível remarcar para uma data que já passou".
- Hoje: só horários **depois** da hora atual (`minutos(hora) > agora`), no fuso `TZ_CLINICA`.

## RN03 · Elegibilidade para agendar

`verificarElegibilidade(paciente, especialidade, data)` responde `{ ok, motivo }`. Ela é usada ao agendar, remarcar e entrar na lista de espera (erro **422** com o motivo). Ordem das checagens:

| Situação | `ok` | Motivo |
|---|---|---|
| Paciente não existe | false | Paciente sem cadastro na clínica. |
| Paciente inativo | false | Cadastro do paciente está inativo. |
| Especialidade não existe ou inativa | false | Especialidade indisponível no momento. |
| Paciente Particular (ou sem convênio) | **true** | Atendimento particular para X. |
| Convênio não existe ou inativo | false | O convênio X não é mais aceito pela clínica. Atualize o cadastro do paciente. |
| Carteirinha sem número ou sem validade | false | Cadastre a carteirinha do X (número, validade e plano) para agendar. |
| Carteirinha vencida **no dia da consulta** | false | A carteirinha do X venceu em DD/MM/AAAA. Atualize a validade no cadastro. |
| Convênio não cobre a especialidade | false | O convênio X não cobre Y. |
| Tudo certo | **true** | X cobre Y. |

`coberturas` vazia significa que o convênio cobre todas as especialidades.

## RN04 · Cancelar libera o horário

A consulta cancelada continua no banco (para o histórico), mas todas as buscas de ocupação ignoram `status: "Cancelada"`. Ao cancelar (`alterarStatus`):

- a equipe recebe a notificação "Horário liberado";
- o primeiro da [lista de espera](Lista-de-Espera) daquele horário recebe a oferta (`oferecerVaga`);
- o paciente recebe o e-mail "Consulta cancelada".

## RN05 · Remarcar pede nova confirmação

Em `remarcar`, a consulta recebe a nova data e hora e:

- `status` → `Remarcada`;
- `respostaConfirmacao` → `Sem resposta`;
- `lembreteEnviadoEm` → `null` (a recepção precisa enviar um novo pedido);
- `avisoDoDiaEm` → `null` (o aviso do dia vale para a nova data).

O horário antigo é oferecido à lista de espera dele. O médico não muda na remarcação.

## RN06 · Confirmação só pelo paciente, após o pedido

- Toda consulta nasce `Agendada` com `respostaConfirmacao: "Sem resposta"`. A opção `confirmacaoAutomatica` da configuração **não é mais usada**.
- A equipe envia o **pedido de confirmação** (`POST /consultas/:id/lembrete` ou em lote `POST /consultas/lembretes`). Ele vai pelo portal ("Confirme sua consulta") e por e-mail.
- **Um único pedido** por data marcada: segundo pedido dá **409** "O lembrete desta consulta já foi enviado. Só é permitido um lembrete por consulta."
- Só antes do horário e só se a consulta não estiver confirmada.
- Só o **paciente** aplica `Confirmada`. Sem pedido: **409** "A confirmação fica disponível quando a recepção enviar o pedido de confirmação".
- Confirmar grava `respostaConfirmacao: "Confirmou"`; cancelar grava `"Cancelou"`.

## RN07 · Cobrança só do particular, após realizada

`prepararCobranca(consulta)` roda quando a consulta vira `Realizada` (manual ou automática):

- se já existe cobrança (`pagamento.status` preenchido), não faz nada;
- se o convênio do paciente **não** é `Particular`, não cobra;
- senão, cria `pagamento: { status: "Pendente", valor: valorConsulta }` e o paciente é avisado (portal e e-mail).

Não há cobrança antes de a consulta ser realizada (**409** "Não há pagamento liberado para esta consulta...").

## RN08 · Valor definido no servidor

- O valor vem de `Configuracao.valorConsulta` no momento em que a cobrança nasce. O cliente nunca envia valor.
- A sessão do Stripe é criada com esse valor em centavos (`unit_amount`).
- Ao confirmar, a API busca a sessão no Stripe e confere `amount_total`. Se for menor que o cobrado, **não** marca como paga (só registra o erro no console).
- A sessão também precisa ter `metadata.consulta` igual ao id da consulta.

## RN09 · Desativar preserva o histórico

| Desativado | Efeito |
|---|---|
| Paciente (`status: "Inativo"`) | Não agenda (elegibilidade); o login dele também fica inativo e não entra |
| Médico (`ativo: false`) | Fica sem horários livres; o login fica inativo |
| Especialidade (`ativo: false`) | "Especialidade indisponível no momento." |
| Convênio (`ativo: false`) | Pacientes desse convênio não agendam |

Nenhum desses apaga consultas antigas.

## RN10 · Exclusão completa

- **Paciente** (`DELETE /pacientes/:id`, equipe): apaga a ficha, os logins (pelo id e pelo e-mail com perfil paciente), **todas** as consultas (inclusive pagas), as notificações dele ou das consultas dele e as entradas na fila. O CPF e o e-mail ficam livres para novo cadastro.
- **Médico** (`DELETE /profissionais/:id`, só administrador): apaga o médico, o login, os bloqueios, **todas** as consultas dele (inclusive pagas), as notificações ligadas e as listas de espera dos horários dele.

## RN11 · Momentos da consulta

`momentoDaConsulta(consulta)` usa o horário marcado, no fuso da clínica:

| Momento | Quando | O que é permitido |
|---|---|---|
| `antes` | Antes do horário | Pedido de confirmação, confirmar, remarcar, cancelar |
| `atendimento` | Do horário até 1 hora depois | Registrar `Realizada` ou `Não compareceu` |
| `encerrada` | Passou 1 hora, ou o status já não é aberto | Nada muda (exceto correção pela equipe e a cobrança) |

- O **médico** registra o resultado só no momento `atendimento`.
- A **equipe** registra o resultado **a qualquer momento**, inclusive antes do horário, e pode corrigi-lo depois.
- Cancelar e confirmar só no momento `antes` (para todos os perfis).

Veja o [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta).

## RN12 · Encerramento automático

`encerrarVencidas()` procura consultas abertas cujo horário passou há mais de 1 hora:

- `Confirmada` → `Realizada` (com cobrança, se particular);
- `Agendada` ou `Remarcada` → `Não compareceu` (com aviso de ausência).

Registra no histórico "Encerrada automaticamente como ... 1 hora após o horário" e avisa a recepção ("Consultas encerradas"). Roda de minuto em minuto e também antes de cada `GET /consultas`. Cada consulta é encerrada uma única vez, mesmo com várias execuções ao mesmo tempo (atualização condicionada ao status anterior). Veja [Rotinas Automáticas](Rotinas-Automaticas).

## RN13 · Consulta encerrada e correções

- Consulta `Cancelada` não muda mais (**409** "A consulta foi cancelada e não pode mais ser alterada").
- Consulta `Realizada` ou `Não compareceu` não pode ser cancelada nem remarcada (**409**).
- A equipe pode **trocar entre `Realizada` e `Não compareceu`** a qualquer momento:
  - de `Realizada` para `Não compareceu` com cobrança **pendente**: a cobrança é cancelada (histórico: "Cobrança cancelada: a consulta deixou de constar como realizada");
  - com cobrança **paga**: bloqueado (**409** "Esta consulta já foi paga e não pode deixar de ser realizada");
  - de `Não compareceu` para `Realizada`: gera a cobrança do particular.
- O lembrete de pagamento pendente pode ser enviado no máximo **uma vez a cada 24 horas** (`pagamento.lembreteEm`).

## RN14 · Aviso de ausência

Quando a consulta vira `Não compareceu` (manual ou automática), `avisarAusencia` cria a notificação "Sentimos sua falta" com `acao: "remarcar"` e envia o e-mail "Vamos agendar um novo horário?" com o botão "Agendar novo horário" (página `/paciente/agendar` do site).

## RN15 · Carteirinha do convênio

No modelo `Paciente`, ao cadastrar ou mudar o convênio ou a carteirinha, se o convênio não é `Particular`, exige:

- `carteirinha.numero`;
- `carteirinha.validade` no formato `AAAA-MM-DD`;
- `carteirinha.plano`.

Particular não precisa de carteirinha. A validade é conferida no agendamento (RN03), contra o **dia da consulta**.

## RN16 · Lista de espera por horário

- Só para um horário **já ocupado** por consulta não cancelada (se estiver livre: **409** "Esse horário está livre: é só agendar direto").
- Até **5** pessoas por horário (`LIMITE_POR_HORARIO`).
- O paciente precisa escolher uma **alternativa**: um horário livre (que é agendado na hora) ou uma consulta aberta que ele já tem. A recepção pode pôr alguém na lista sem alternativa.
- Não pode entrar duas vezes no mesmo horário, nem na lista de um horário que já é dele.
- Vale a elegibilidade (RN03).

Veja [Lista de Espera](Lista-de-Espera).

## RN17 · Oferta da vaga

- Quando o horário vaga (cancelamento, remarcação, aceite de outra oferta), o primeiro da lista (prioridade `Alta` primeiro, depois ordem de chegada) recebe a oferta.
- A vaga fica **reservada** para ele por **2 horas** ou até o horário começar, o que vier primeiro.
- Ele é avisado no portal (`acao: "fila"`) e por e-mail.
- **Aceitar:** a consulta alternativa passa para o horário desejado (ou uma consulta nova é marcada, se não havia alternativa). O horário alternativo liberado é oferecido à lista dele.
- **Recusar** ou **prazo vencido:** a entrada sai da lista e a vaga vai para o próximo.

## RN18 · Aviso do dia

`enviarAvisosDoDia()` avisa o paciente quando faltam as horas de `antecedenciaLembreteHoras` (padrão 24) para a consulta:

- só consultas abertas, uma única vez por data marcada (`avisoDoDiaEm`);
- entre o início do prazo e o horário da consulta;
- consulta **criada depois** que o prazo já tinha começado não recebe (o e-mail "Consulta marcada" acabou de chegar);
- título "Sua consulta é hoje" (mesmo dia) ou "Sua consulta está chegando".

---

## Outras regras aplicadas pelo código

| Regra | Onde |
|---|---|
| O código da consulta é sequencial e único (primeiro `1001`) | `models/Contador.js`, `marcarConsulta` |
| A especialidade da consulta é a do médico | `marcarConsulta` |
| Não se aplica o mesmo status duas vezes (**409** "A consulta já está como ...") | `alterarStatus` |
| No momento `atendimento`, o paciente não cancela e ninguém confirma: só se registra o resultado | `alterarStatus` |
| CPF validado pelos dígitos e gravado como `000.000.000-00`; CPF e e-mail únicos | `models/Paciente.js`, `utils/cpf.js` |
| E-mail de login único entre todos os perfis | `models/Usuario.js` |
| Senha com no mínimo 6 caracteres (cadastro, troca, redefinição) | `authController` |
| Administrador não desativa o próprio acesso | `usuarioController` |
| Médico só edita o próprio cadastro (nome, telefone, e-mail) | `profissionalController.atualizar` |
| Médico só envia documento a paciente com quem tem consulta | `notificacaoController.criar` |
| Renomear especialidade atualiza médicos, coberturas e fila | `especialidadeController.atualizar` |
| Bloqueio: data final não antes da inicial; hora final depois da inicial | `models/Bloqueio.js` |
| Expediente: fim depois do início | `profissionalController.definirDisponibilidade` |
| Paciente só usa o pagamento manual quando o Stripe não está configurado | `consultaController.pagar` |
| Pagamento confirmado uma única vez (webhook repetido não duplica) | `pagamentoService.confirmarPagamento` |
