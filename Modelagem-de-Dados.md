# Modelagem de Dados

O banco é MongoDB, acessado pelo Mongoose. Cada modelo fica em `src/models/` e grava numa coleção com nome em português.

| Modelo | Coleção | Conteúdo |
|---|---|---|
| `Usuario` | `usuarios` | Acessos de todos os perfis, com senha em hash |
| `Paciente` | `pacientes` | Ficha do paciente e convênio |
| `Profissional` | `profissionais` | Médicos, especialidade, CRM e expediente |
| `Consulta` | `consultas` | Agendamentos, status, histórico e pagamento |
| `Bloqueio` | `bloqueios` | Períodos sem atendimento na agenda de um médico |
| `Especialidade` | `especialidades` | Catálogo de especialidades |
| `Convenio` | `convenios` | Convênios e especialidades cobertas |
| `FilaEspera` | `fila_espera` | Lista de espera por horário |
| `Notificacao` | `notificacoes` | Avisos do portal, lembretes e documentos |
| `Configuracao` | `configuracoes` | Documento único com os dados da clínica |
| `Contador` | `contadores` | Sequência dos códigos das consultas |

Regras gerais:

- Todos os modelos (menos `Contador`) têm `createdAt` e `updatedAt` automáticos.
- Na resposta JSON, `_id` vira `id` e `__v` some.
- Datas de agenda são **texto** `AAAA-MM-DD`; horas são **texto** `HH:MM`. Isso permite comparar como texto.
- As referências entre especialidade, convênio e médico/paciente são feitas **pelo nome** (texto), não por id.

## Relacionamentos

```mermaid
erDiagram
    USUARIO |o--o| PACIENTE : "paciente (id)"
    USUARIO |o--o| PROFISSIONAL : "profissional (id)"
    PACIENTE ||--o{ CONSULTA : "paciente (id)"
    PROFISSIONAL ||--o{ CONSULTA : "profissional (id)"
    PROFISSIONAL ||--o{ BLOQUEIO : "profissional (id)"
    ESPECIALIDADE ||--o{ PROFISSIONAL : "especialidade (nome)"
    ESPECIALIDADE ||--o{ CONSULTA : "especialidade (nome)"
    CONVENIO }o--o{ ESPECIALIDADE : "coberturas (nomes)"
    CONVENIO ||--o{ PACIENTE : "convenio (nome)"
    PACIENTE ||--o{ FILA_ESPERA : "paciente (id)"
    PROFISSIONAL ||--o{ FILA_ESPERA : "profissional (id)"
    CONSULTA |o--o{ FILA_ESPERA : "consultaAlternativa (id)"
    PACIENTE |o--o{ NOTIFICACAO : "paciente (id)"
    PROFISSIONAL |o--o{ NOTIFICACAO : "profissional (id)"
    CONSULTA |o--o{ NOTIFICACAO : "consulta (id)"
    FILA_ESPERA |o--o{ NOTIFICACAO : "fila (id)"
    USUARIO }o--o{ NOTIFICACAO : "lidaPor (ids)"
```

## `Usuario` (`usuarios`)

Login de qualquer perfil. Paciente e profissional têm, além do usuário, uma ficha própria (`Paciente` ou `Profissional`) ligada por id.

| Campo | Tipo | Padrão | Validações e observações |
|---|---|---|---|
| `nome` | String | | Obrigatório ("Informe o nome"), sem espaços nas pontas |
| `email` | String | | Obrigatório, **único**, minúsculo, formato `x@y.z` ("E-mail inválido") |
| `senha` | String | | Obrigatória. Gravada com **bcrypt** (custo 10). Nunca volta nas consultas (`select: false`) nem no JSON |
| `tipo` | String | | Obrigatório: `paciente`, `recepcionista`, `profissional` ou `administrador` |
| `status` | String | `Ativo` | `Ativo`, `Inativo` ou `Pendente`. Só `Inativo` bloqueia o login |
| `telefone` | String | `""` | |
| `paciente` | ObjectId → `Paciente` | `null` | Preenchido no perfil paciente |
| `profissional` | ObjectId → `Profissional` | `null` | Preenchido no perfil profissional |
| `tokenRedefinicao` | String | | Hash SHA-256 do código de 6 dígitos. Oculto |
| `tokenRedefinicaoExpira` | Date | | Validade do código (15 min). Oculto |
| `tentativasRedefinicao` | Number | `0` | Erros no código. Oculto |

## `Paciente` (`pacientes`)

| Campo | Tipo | Padrão | Validações e observações |
|---|---|---|---|
| `nome` | String | | Obrigatório ("Informe o nome do paciente") |
| `iniciais` | String | | Calculado ao salvar quando o nome muda (ex.: "Marina Costa" → "MC") |
| `cpf` | String | | Obrigatório, **único**. Gravado como `000.000.000-00`. Dígitos verificadores conferidos ("CPF inválido. Confira os números.") |
| `telefone` | String | `""` | |
| `email` | String | | Obrigatório, **único**, minúsculo, formato válido |
| `dataNascimento` | String | `""` | `AAAA-MM-DD` |
| `convenio` | String | `Particular` | Nome de um `Convenio` |
| `carteirinha.numero` | String | `""` | |
| `carteirinha.validade` | String | `""` | `AAAA-MM-DD` |
| `carteirinha.plano` | String | `""` | |
| `status` | String | `Ativo` | `Ativo` ou `Inativo` |

**Carteirinha obrigatória:** ao cadastrar, ou ao trocar o convênio ou a carteirinha, se o convênio não for `Particular`, os três campos são exigidos ("Informe o número da carteirinha do convênio", "Informe a validade da carteirinha", "Informe o plano do convênio"). Cadastros antigos sem carteirinha continuam válidos até alguém mexer no convênio.

## `Profissional` (`profissionais`)

| Campo | Tipo | Padrão | Validações e observações |
|---|---|---|---|
| `nome` | String | | Obrigatório |
| `iniciais` | String | | Calculado ao salvar (ignora "Dr."/"Dra.") |
| `especialidade` | String | | Obrigatório. Nome de uma `Especialidade` |
| `crm` | String | | Obrigatório |
| `telefone` | String | `""` | |
| `email` | String | | Obrigatório, **único**, minúsculo, formato válido |
| `cor` | String | `bg-info` | Cor usada na agenda do site |
| `ativo` | Boolean | `true` | Inativo não aparece com horários livres |
| `disponibilidade` | Map de dias | ver abaixo | Chaves `"0"` (domingo) a `"6"` (sábado) |

Cada dia da `disponibilidade` tem `ativo` (Boolean, padrão `false`), `inicio` e `fim` (texto `HH:MM`, padrão `08:00` e `17:00`). O padrão de um médico novo é segunda a sexta das 08:00 às 17:00 e sábado desligado. O domingo não vem no padrão (sem atendimento).

## `Consulta` (`consultas`)

| Campo | Tipo | Padrão | Validações e observações |
|---|---|---|---|
| `codigo` | String | | Obrigatório, **único**. Sequencial (o primeiro é `1001`), gerado pelo `Contador` |
| `data` | String | | Obrigatório, `AAAA-MM-DD` ("Use a data no formato AAAA-MM-DD") |
| `hora` | String | | Obrigatório, `HH:MM` ("Use o horário no formato HH:MM") |
| `paciente` | ObjectId → `Paciente` | | Obrigatório |
| `profissional` | ObjectId → `Profissional` | | Obrigatório |
| `especialidade` | String | | Obrigatório. Copiado do médico ao agendar |
| `status` | String | `Agendada` | `Agendada`, `Confirmada`, `Remarcada`, `Realizada`, `Cancelada`, `Não compareceu` |
| `observacoes` | String | `""` | |
| `canal` | String | `Recepção` | `Paciente` ou `Recepção` (quem agendou) |
| `lembreteEnviadoEm` | String | `null` | Data (`AAAA-MM-DD`) do pedido de confirmação. Só um por data marcada |
| `avisoDoDiaEm` | Date | `null` | Quando o aviso "sua consulta está chegando" foi tratado |
| `respostaConfirmacao` | String | `Sem resposta` | `Confirmou`, `Cancelou` ou `Sem resposta` |
| `historico` | Lista de `{ em, texto }` | `[]` | Registro de cada mudança (`em` é `AAAA-MM-DD`) |
| `pagamento` | Objeto | ver abaixo | Cobrança do particular |

Os status `Agendada`, `Confirmada` e `Remarcada` são os **abertos** (`STATUS_ABERTOS`). Veja o [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta).

### `pagamento`

| Campo | Tipo | Padrão | Observações |
|---|---|---|---|
| `status` | String | `null` | `Pendente`, `Pago` ou `null` (sem cobrança) |
| `valor` | Number | `0` | Copiado de `valorConsulta` da configuração quando a cobrança nasce |
| `metodo` | String | `""` | Ex.: `Pix`, `Cartão de crédito`, `Dinheiro` |
| `codigo` | String | `""` | Comprovante (`PAG-...` no balcão, `ST-...` no Stripe) |
| `pagoEm` | Date | `null` | |
| `gateway` | String | `""` | `""`, `Stripe` ou `Recepção` |
| `sessaoId` | String | `""` | Sessão do Checkout do Stripe |
| `transacaoId` | String | `""` | Payment Intent do Stripe |
| `situacaoGateway` | String | `""` | Ex.: `open`, `aguardando confirmação`, `paid` |
| `lembreteEm` | Date | `null` | Último lembrete de pagamento (no máximo um a cada 24 h) |

Índices: `{ profissional, data, hora }` e `{ paciente, data: -1 }`.

## `Bloqueio` (`bloqueios`)

| Campo | Tipo | Padrão | Validações |
|---|---|---|---|
| `profissional` | ObjectId → `Profissional` | | Obrigatório |
| `dataInicio` | String | | Obrigatório |
| `dataFim` | String | | Obrigatório. Na criação, se vier vazio, vira igual a `dataInicio`. Não pode ser antes da inicial |
| `horaInicio` | String | | Obrigatório |
| `horaFim` | String | | Obrigatório. Precisa ser depois da inicial |
| `motivo` | String | `""` | |

O bloqueio vale **em cada dia** do período, apenas entre `horaInicio` (inclusa) e `horaFim` (exclusa).

## `Especialidade` (`especialidades`)

| Campo | Tipo | Padrão | Validações |
|---|---|---|---|
| `nome` | String | | Obrigatório, **único** |
| `ativo` | Boolean | `true` | Inativa não aceita agendamento |

## `Convenio` (`convenios`)

| Campo | Tipo | Padrão | Validações |
|---|---|---|---|
| `nome` | String | | Obrigatório, **único** |
| `coberturas` | Lista de String | `[]` | Nomes das especialidades cobertas. **Lista vazia = cobre todas** |
| `ativo` | Boolean | `true` | Inativo impede o agendamento de quem tem esse convênio |

## `FilaEspera` (`fila_espera`)

| Campo | Tipo | Padrão | Observações |
|---|---|---|---|
| `paciente` | ObjectId → `Paciente` | | Obrigatório |
| `especialidade` | String | | Obrigatório (copiado do médico) |
| `profissional` | ObjectId → `Profissional` | `null` | Horário desejado. Entradas antigas, só por especialidade, não têm |
| `data` | String | `""` | Horário desejado |
| `hora` | String | `""` | Horário desejado |
| `consultaAlternativa` | ObjectId → `Consulta` | `null` | Consulta já marcada que muda para o horário desejado se o paciente aceitar |
| `preferencia` | String | `""` | Usado nas entradas antigas |
| `prioridade` | String | `Normal` | `Alta` ou `Normal`. Alta passa na frente |
| `status` | String | `Aguardando` | `Aguardando`, `Oferecido` ou `Convidado` (este só nas entradas antigas) |
| `oferta.em` | Date | `null` | Quando a vaga foi oferecida |
| `oferta.expiraEm` | Date | `null` | Até quando a vaga está reservada |
| `entradaEm` | String | | Obrigatório, `AAAA-MM-DD` |

Índice: `{ profissional, data, hora, status }`. Veja [Lista de Espera](Lista-de-Espera).

## `Notificacao` (`notificacoes`)

| Campo | Tipo | Padrão | Observações |
|---|---|---|---|
| `titulo` | String | | Obrigatório |
| `texto` | String | | Obrigatório |
| `publico` | Lista de perfis | | Pelo menos um perfil ("Informe ao menos um perfil") |
| `paciente` | ObjectId → `Paciente` | `null` | Se preenchido, só esse paciente vê (entre os pacientes) |
| `profissional` | ObjectId → `Profissional` | `null` | Se preenchido, só esse médico vê (entre os médicos) |
| `consulta` | ObjectId → `Consulta` | `null` | Consulta ligada ao aviso |
| `acao` | String | `""` | `""`, `pagamento`, `documento`, `remarcar` ou `fila` |
| `fila` | ObjectId → `FilaEspera` | `null` | Entrada da fila ligada ao aviso (`acao: "fila"`) |
| `lidaPor` | Lista de ObjectId → `Usuario` | `[]` | Quem já leu. Na resposta, vira o campo `lida` (true/false) |

Veja [E-mails e Notificações](E-mails-e-Notificacoes).

## `Configuracao` (`configuracoes`)

Documento **único**. `Configuracao.obter()` devolve o existente ou cria um com os padrões.

| Campo | Tipo | Padrão | Observações |
|---|---|---|---|
| `nome` | String | `Clínica Vita` | O setup grava "Clínica Senai" |
| `cnpj` | String | `""` | |
| `telefone` | String | `""` | Aparece no rodapé dos e-mails |
| `email` | String | `""` | Aparece no rodapé dos e-mails |
| `antecedenciaLembreteHoras` | Number | `24` | Mínimo 1. Antecedência do aviso do dia |
| `confirmacaoAutomatica` | Boolean | `false` | **Não é mais usado**: só o paciente confirma |
| `valorConsulta` | Number | `150` | Mínimo 0. Valor cobrado do particular |
| `atualizacoes` | Lista de String | `[]` | Ids das atualizações de dados já aplicadas pelo setup |

## `Contador` (`contadores`)

| Campo | Tipo | Observações |
|---|---|---|
| `_id` | String | Nome da sequência (ex.: `consulta`) |
| `valor` | Number | Último número usado |

`Contador.proximo("consulta")` cria a sequência começando em 1000 (se não existir) e soma 1 de forma atômica. Por isso a primeira consulta de um banco novo tem o código `1001`.
