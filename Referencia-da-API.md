# Referência da API

Todos os endpoints existentes em `src/routes/` (e o webhook registrado em `src/app.js`), conferidos no código da versão 1.13.0.

## Convenções

- **Endereço base:** `https://clinica-senai-api.onrender.com/api` (publicada) ou `http://localhost:3000/api` (local).
- **Formato:** JSON no corpo e na resposta (`Content-Type: application/json`).
- **Login:** rotas protegidas exigem `Authorization: Bearer <token>`. O token vem do `POST /api/auth/login`.
- **Ids:** todo documento volta com `id` (não `_id`).
- **Datas e horas:** `AAAA-MM-DD` e `HH:MM`, no fuso da clínica.
- **Erros:** sempre `{ "mensagem": "..." }`; erros de validação trazem também `detalhes`. Veja a tabela completa em [Arquitetura](Arquitetura#tratamento-de-erros).
- **Campos extras** no corpo são ignorados: cada endpoint copia só os campos permitidos.

### Abreviações de perfil

| Sigla | Perfis |
|---|---|
| **Público** | sem login |
| **Logado** | qualquer perfil com token válido |
| **Equipe** | `recepcionista` e `administrador` |
| **Admin** | só `administrador` |
| **Pac.** | `paciente` |
| **Prof.** | `profissional` |

### Erros comuns a todas as rotas protegidas

| Código | Mensagem |
|---|---|
| 401 | Faça login para continuar |
| 401 | Sessão expirada ou inválida. Faça login novamente |
| 401 | Usuário não encontrado |
| 403 | Seu acesso está desativado |
| 403 | Você não tem permissão para esta ação |
| 400 | Identificador inválido: `<valor>` |

### Exemplo rápido

```bash
# 1) Entrar
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"recepcao@senai.org.br","senha":"123456"}'

# 2) Usar o token
curl http://localhost:3000/api/consultas?data=2026-11-10 \
  -H "Authorization: Bearer SEU_TOKEN"
```

## Índice

- [Situação da API](#situação-da-api)
- [Acesso (`/auth`)](#acesso-auth)
- [Usuários da equipe (`/usuarios`)](#usuários-da-equipe-usuarios)
- [Pacientes (`/pacientes`)](#pacientes-pacientes)
- [Profissionais (`/profissionais`)](#profissionais-profissionais)
- [Bloqueios (`/bloqueios`)](#bloqueios-bloqueios)
- [Consultas (`/consultas`)](#consultas-consultas)
- [Pagamentos (`/consultas/:id/pagamento*` e `/pagamentos`)](#pagamentos)
- [Lista de espera (`/fila-espera`)](#lista-de-espera-fila-espera)
- [Notificações (`/notificacoes`)](#notificações-notificacoes)
- [Especialidades (`/especialidades`)](#especialidades-especialidades)
- [Convênios (`/convenios`)](#convênios-convenios)
- [Configurações (`/configuracoes`)](#configurações-configuracoes)
- [Relatórios (`/relatorios`)](#relatórios-relatorios)

---

## Situação da API

| Método | Caminho | Quem | Resposta |
|---|---|---|---|
| GET | `/` | Público | `{ "mensagem": "API Gestão de Consultas funcionando!", "documentacao": "/api" }` |
| GET | `/api` | Público | `{ "mensagem": "API Gestão de Consultas funcionando!" }` |

O Render usa `GET /` como verificação de saúde.

---

## Acesso (`/auth`)

Arquivo: `src/routes/authRoutes.js` → `authController.js`. Detalhes em [Autenticação e Perfis](Autenticacao-e-Perfis).

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| POST | `/api/auth/login` | Público | Entra e recebe o token |
| POST | `/api/auth/cadastro` | Público | Cadastra paciente e já entra |
| POST | `/api/auth/recuperar-senha` | Público | Envia o código de redefinição |
| POST | `/api/auth/redefinir-senha` | Público | Grava a nova senha com o código |
| GET | `/api/auth/me` | Logado | Dados do usuário logado |
| PUT | `/api/auth/me` | Logado | Atualiza o próprio nome e telefone |
| PATCH | `/api/auth/senha` | Logado | Troca a própria senha |

### `POST /api/auth/login`

Corpo: `{ "email": "...", "senha": "..." }`

Resposta **200**: `{ "token": "<jwt>", "usuario": { "id", "nome", "email", "tipo", "status", "telefone", "paciente", "profissional", ... } }`

| Código | Mensagem |
|---|---|
| 400 | Informe e-mail e senha |
| 401 | E-mail ou senha incorretos |
| 403 | Seu acesso está desativado |

### `POST /api/auth/cadastro`

Cria a ficha `Paciente` e o `Usuario` (perfil `paciente`) e já devolve o token.

```json
{
  "nome": "Lucas Ferreira",
  "cpf": "999.888.777-14",
  "telefone": "(11) 90000-0000",
  "email": "lucas@exemplo.com",
  "senha": "segredo1",
  "dataNascimento": "2000-05-10",
  "convenio": "Unimed",
  "carteirinha": { "numero": "123456", "validade": "2027-12-31", "plano": "Enfermaria" }
}
```

`convenio` é opcional (padrão `Particular`). Para quem não é particular, a carteirinha completa é obrigatória.

Resposta **201**: `{ "token", "usuario" }`

| Código | Mensagem |
|---|---|
| 400 | A senha precisa ter pelo menos 6 caracteres |
| 409 | Já existe uma conta com este e-mail |
| 400 | Dados inválidos (`detalhes`: "CPF inválido. Confira os números.", "Informe o número da carteirinha do convênio", etc.) |
| 409 | Já existe um cadastro com este cpf (ou email) |

Se a criação do usuário falhar, a ficha do paciente é apagada para não sobrar cadastro pela metade.

### `POST /api/auth/recuperar-senha`

Corpo: `{ "email": "...", "cpf": "..." }`. O `cpf` só é exigido quando a conta é de **paciente**.

Resposta **200**:
- com e-mail configurado: `{ "mensagem": "Enviamos um código para <email>." }`;
- sem e-mail configurado: `{ "mensagem": "E-mail confirmado. Como o envio de e-mail não está configurado, o código aparece aqui.", "codigoTeste": "123456" }` (o código também aparece no console da API).

| Código | Mensagem |
|---|---|
| 400 | Digite um e-mail válido |
| 404 | Não encontramos nenhuma conta com este e-mail |
| 403 | Este acesso está desativado. Fale com a clínica. |
| 400 | Digite um CPF válido |
| 400 | O CPF não confere com o cadastro deste e-mail |

### `POST /api/auth/redefinir-senha`

Corpo: `{ "email": "...", "codigo": "123456", "novaSenha": "..." }`

Resposta **200**: `{ "mensagem": "Senha redefinida com sucesso" }`

| Código | Mensagem |
|---|---|
| 400 | Informe o e-mail e o código recebido |
| 400 | A nova senha precisa ter pelo menos 6 caracteres |
| 400 | Código inválido ou expirado. Peça um novo código. (não há código válido) |
| 400 | Código inválido ou expirado (código errado; após 5 erros o código é descartado) |

### `GET /api/auth/me`

Resposta **200**: o usuário logado (sem senha).

### `PUT /api/auth/me`

Corpo: `{ "nome"?: "...", "telefone"?: "..." }`. E-mail e perfil não mudam por aqui. O nome e o telefone também são copiados para a ficha ligada (paciente ou profissional). Resposta **200**: o usuário.

### `PATCH /api/auth/senha`

Corpo: `{ "senhaAtual": "...", "novaSenha": "..." }`. Resposta **200**: `{ "mensagem": "Senha alterada com sucesso" }`.

| Código | Mensagem |
|---|---|
| 400 | A nova senha precisa ter pelo menos 6 caracteres |
| 401 | Senha atual incorreta |

---

## Usuários da equipe (`/usuarios`)

Arquivo: `usuarioRoutes.js`. **Todas as rotas: Admin.** Cuida só de `recepcionista` e `administrador`; pacientes e médicos têm rotas próprias.

| Método | Caminho | O que faz |
|---|---|---|
| GET | `/api/usuarios` | Lista a equipe interna, por nome |
| POST | `/api/usuarios` | Cria um membro da equipe |
| PUT | `/api/usuarios/:id` | Edita |
| PATCH | `/api/usuarios/:id/status` | Alterna entre `Ativo` e `Inativo` |

**POST** corpo: `{ "nome", "email", "telefone"?, "tipo"?, "status"?, "senha"? }`. `tipo` padrão `recepcionista`. Sem `senha`, usa `SENHA_PADRAO` (padrão `123456`). Resposta **201**.

**PUT** corpo: `{ "nome"?, "email"?, "telefone"?, "tipo"?, "status"? }`. Resposta **200**.

| Código | Mensagem |
|---|---|
| 400 | Perfil inválido. Use recepcionista ou administrador |
| 400 | Você não pode desativar o próprio acesso |
| 404 | Usuário não encontrado (inclusive se o id for de paciente ou médico) |
| 409 | Já existe um cadastro com este email |

---

## Pacientes (`/pacientes`)

Arquivo: `pacienteRoutes.js`. Todas exigem login.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/pacientes` | Logado | Lista pacientes |
| GET | `/api/pacientes/:id` | Logado | Um paciente |
| POST | `/api/pacientes` | Equipe | Cadastra paciente (e o login dele) |
| PUT | `/api/pacientes/:id` | Equipe, Pac. | Edita |
| PATCH | `/api/pacientes/:id/status` | Equipe | Alterna `Ativo` / `Inativo` |
| DELETE | `/api/pacientes/:id` | Equipe | Exclui de vez |

### `GET /api/pacientes`

- **Paciente:** recebe uma lista só com a própria ficha.
- **Demais perfis:** todos os pacientes, por nome. Filtros na query:
  - `status=Ativo|Inativo`
  - `busca=texto` (procura em nome, CPF e e-mail, sem diferenciar maiúsculas)

### `GET /api/pacientes/:id`

Paciente só pode abrir a própria ficha (**403** "Você só pode acessar o próprio cadastro"). **404** "Paciente não encontrado".

### `POST /api/pacientes`

Corpo: `{ "nome", "cpf", "email", "telefone"?, "dataNascimento"?, "convenio"?, "carteirinha"?, "status"? }`.

Também cria o **login do paciente** com a senha `SENHA_PADRAO`, se ainda não existir usuário com esse e-mail. Resposta **201**: a ficha.

### `PUT /api/pacientes/:id`

Mesmos campos. Só a equipe pode mudar `status`. O paciente edita a própria ficha (inclusive convênio e carteirinha). O login do paciente é atualizado junto (nome, e-mail, telefone, status). Resposta **200**.

### `PATCH /api/pacientes/:id/status`

Alterna o status. Paciente inativo não consegue entrar e não pode agendar; o histórico fica preservado.

### `DELETE /api/pacientes/:id`

Exclui **sem exceção**: ficha, login(s), todas as consultas (inclusive pagas), notificações ligadas a ele ou às consultas dele e entradas da fila. Depois disso, o mesmo CPF e e-mail podem ser cadastrados de novo. Resposta **204** (sem corpo).

---

## Profissionais (`/profissionais`)

Arquivo: `profissionalRoutes.js`. Todas exigem login.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/profissionais` | Logado | Lista médicos |
| GET | `/api/profissionais/:id` | Logado | Um médico |
| POST | `/api/profissionais` | Equipe | Cadastra médico (e o login dele) |
| PUT | `/api/profissionais/:id` | Equipe, Prof. | Edita |
| PATCH | `/api/profissionais/:id/status` | Equipe | Alterna ativo / inativo |
| DELETE | `/api/profissionais/:id` | Admin | Exclui de vez |
| PUT | `/api/profissionais/:id/disponibilidade/:dia` | Equipe | Define o expediente de um dia da semana |

### `GET /api/profissionais`

Filtros: `especialidade=Cardiologia`, `ativo=true|false`. Ordenado por nome.

### `POST /api/profissionais`

Corpo: `{ "nome", "especialidade", "crm", "email", "telefone"?, "cor"?, "ativo"? }`. Também cria o login do médico (perfil `profissional`) com `SENHA_PADRAO`, se o e-mail ainda não tiver usuário. Resposta **201**.

### `PUT /api/profissionais/:id`

- **Equipe:** pode mudar `nome`, `especialidade`, `crm`, `telefone`, `email`, `cor`, `ativo`.
- **Profissional:** só o **próprio** cadastro e só `nome`, `telefone`, `email` (**403** "Você só pode editar o próprio perfil").

O login do médico é atualizado junto. Resposta **200**.

### `PATCH /api/profissionais/:id/status`

Alterna `ativo`. O login acompanha (`Ativo`/`Inativo`). Médico inativo fica sem horários livres.

### `DELETE /api/profissionais/:id`

Exclui **sem exceção**: médico, login, bloqueios, todas as consultas dele (inclusive pagas), notificações ligadas e listas de espera dos horários dele. Resposta **204**.

### `PUT /api/profissionais/:id/disponibilidade/:dia`

`:dia` vai de `0` (domingo) a `6` (sábado). Corpo: `{ "ativo"?: true, "inicio"?: "08:00", "fim"?: "12:00" }`. Os campos não enviados mantêm o valor atual. Resposta **200**: o médico.

| Código | Mensagem |
|---|---|
| 400 | Dia da semana inválido (0 a 6) |
| 400 | O fim do expediente deve ser depois do início |
| 404 | Profissional não encontrado |

---

## Bloqueios (`/bloqueios`)

Arquivo: `bloqueioRoutes.js`. Todas exigem login.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/bloqueios` | Logado | Lista bloqueios |
| POST | `/api/bloqueios` | Equipe | Cria bloqueio |
| DELETE | `/api/bloqueios/:id` | Equipe | Remove bloqueio |

**GET** filtros: `profissional=<id>`, `data=AAAA-MM-DD` (bloqueios que incluem esse dia).

**POST** corpo:

```json
{ "profissional": "<id>", "dataInicio": "2026-11-20", "dataFim": "2026-11-21", "horaInicio": "08:00", "horaFim": "12:00", "motivo": "Congresso" }
```

`dataFim` vazio vira igual a `dataInicio`. Cria a notificação "Agenda bloqueada" para a equipe e para o médico. Resposta **201**.

| Código | Mensagem |
|---|---|
| 404 | Profissional não encontrado |
| 400 | Dados inválidos ("A data final deve ser depois da inicial", "A hora final deve ser depois da inicial") |
| 404 | Bloqueio não encontrado (no DELETE) |

**DELETE** resposta **200**: `{ "mensagem": "Bloqueio removido" }`. Consultas já marcadas no período não são afetadas pelo bloqueio.

---

## Consultas (`/consultas`)

Arquivo: `consultaRoutes.js`. Todas exigem login. Regras completas em [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta).

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/consultas` | Logado | Lista consultas |
| GET | `/api/consultas/horarios` | Logado | Horários livres de um médico num dia |
| GET | `/api/consultas/ocupados` | Logado | Horários já tomados (sem dados de paciente) |
| GET | `/api/consultas/elegibilidade` | Logado | O paciente pode agendar essa especialidade? |
| POST | `/api/consultas` | Equipe, Pac. | Agenda |
| POST | `/api/consultas/lembretes` | Equipe | Pedido de confirmação em lote |
| GET | `/api/consultas/:id` | Logado | Uma consulta |
| PATCH | `/api/consultas/:id/status` | Logado (conforme o status) | Muda o status |
| PATCH | `/api/consultas/:id/remarcar` | Equipe, Pac. | Remarca |
| POST | `/api/consultas/:id/lembrete` | Equipe | Pedido de confirmação de uma consulta |

As rotas de pagamento da consulta estão em [Pagamentos](#pagamentos).

**Quem vê o quê:** o paciente só enxerga as próprias consultas e o profissional só as dele (em listagem, detalhe e ações). Fora disso, a resposta é **404** "Consulta não encontrada".

### `GET /api/consultas`

Filtros (todos opcionais): `data`, `dataInicio`, `dataFim`, `profissional`, `paciente`, `status`, `especialidade`. Ordena por data e hora. Antes de responder, encerra as consultas vencidas (ver [Rotinas Automáticas](Rotinas-Automaticas)).

### `GET /api/consultas/horarios?profissional=<id>&data=AAAA-MM-DD&ignorar=<idConsulta>`

Resposta **200**: `{ "data": "2026-11-20", "horarios": ["08:00", "08:30", "..."] }`.

`ignorar` (opcional) desconsidera uma consulta, útil na remarcação. Sem `profissional` ou `data`: **400** "Informe profissional e data". Médico inativo, dia sem expediente ou data passada: lista vazia.

### `GET /api/consultas/ocupados?inicio=AAAA-MM-DD&fim=AAAA-MM-DD`

Padrão: de hoje até daqui a 90 dias. Devolve horários tomados por consultas não canceladas e por ofertas da fila ainda válidas (exceto as oferecidas ao próprio paciente logado):

```json
[
  { "id": "<idConsulta>", "profissional": "<id>", "data": "2026-11-20", "hora": "09:00", "fila": 2 },
  { "id": "reserva-<idFila>", "profissional": "<id>", "data": "2026-11-20", "hora": "10:00", "fila": 1, "reservado": true }
]
```

`fila` é quantas pessoas estão na lista de espera daquele horário. Não traz nenhum dado do paciente.

### `GET /api/consultas/elegibilidade?paciente=<id>&especialidade=<nome>&data=AAAA-MM-DD`

Para o perfil paciente, `paciente` é sempre ele mesmo. `data` é opcional (padrão hoje). Resposta **200**: `{ "ok": true|false, "motivo": "..." }`. Sem paciente ou especialidade: **400** "Informe paciente e especialidade". Os motivos possíveis estão em [Regras de Negócio](Regras-de-Negocio#rn03--elegibilidade-para-agendar).

### `POST /api/consultas`

Corpo: `{ "profissional": "<id>", "data": "2026-11-20", "hora": "09:00", "observacoes"?: "...", "paciente"?: "<id>" }`.

- **Paciente:** agenda para si (o campo `paciente` é ignorado); `canal` = `Paciente`.
- **Equipe:** informa o `paciente`; `canal` = `Recepção`.

A consulta nasce `Agendada` com `respostaConfirmacao` `Sem resposta`. Cria a notificação "Informações da consulta" e envia o e-mail "Consulta marcada". Resposta **201**: a consulta.

| Código | Mensagem |
|---|---|
| 400 | Informe paciente, profissional, data e horário |
| 400 | Não é possível agendar em uma data que já passou |
| 404 | Profissional não encontrado |
| 422 | Motivo da elegibilidade (ex.: "O convênio VidaMais não cobre Cardiologia.") |
| 409 | Horário indisponível para este profissional |

### `GET /api/consultas/:id`

Resposta **200**: a consulta. **404** se não existir ou não for do perfil.

### `PATCH /api/consultas/:id/status`

Corpo: `{ "status": "Confirmada", "observacao"?: "texto para o histórico" }`.

| Perfil | Status que pode aplicar |
|---|---|
| Paciente | `Confirmada`, `Cancelada` |
| Profissional | `Realizada`, `Não compareceu` |
| Equipe | `Realizada`, `Não compareceu`, `Cancelada` |

Ninguém aplica `Agendada` ou `Remarcada` por aqui (a remarcação tem rota própria).

| Código | Mensagem |
|---|---|
| 400 | Status inválido. Use: Agendada, Confirmada, Remarcada, Realizada, Cancelada, Não compareceu |
| 403 | Você não tem permissão para aplicar este status |
| 404 | Consulta não encontrada |
| 409 | A consulta já está como "X" |
| 409 | A confirmação fica disponível quando a recepção enviar o pedido de confirmação |
| 409 | A consulta foi cancelada e não pode mais ser alterada |
| 409 | A consulta já foi encerrada como "X" |
| 409 | A consulta foi encerrada: já passou 1 hora do horário marcado |
| 409 | O resultado só pode ser registrado a partir do horário da consulta |
| 409 | O horário da consulta já começou: registre se ela foi realizada ou se o paciente não compareceu |
| 409 | Esta consulta já foi paga e não pode deixar de ser realizada |

Efeitos: `Confirmada` notifica e envia "Presença confirmada"; `Realizada` de particular cria a cobrança; `Não compareceu` envia o convite para reagendar; `Cancelada` notifica a equipe, oferece a vaga à lista de espera e envia "Consulta cancelada".

### `PATCH /api/consultas/:id/remarcar`

Corpo: `{ "data": "2026-11-25", "hora": "14:00" }`. Mantém o mesmo médico. A consulta passa a `Remarcada`, a confirmação volta a `Sem resposta` e o pedido de confirmação e o aviso do dia são zerados. O horário antigo é oferecido à lista de espera dele. Resposta **200**.

| Código | Mensagem |
|---|---|
| 400 | Informe a nova data e o novo horário |
| 400 | Não é possível remarcar para uma data que já passou |
| 409 | Não é possível remarcar uma consulta "X" (status fechado) |
| 409 | Só é possível remarcar antes do horário da consulta |
| 422 | Motivo da elegibilidade |
| 409 | Horário indisponível para este profissional |

### `POST /api/consultas/:id/lembrete`

Envia ao paciente o **pedido de confirmação** (portal e e-mail) e grava `lembreteEnviadoEm`. Resposta **200**: a consulta.

| Código | Mensagem |
|---|---|
| 409 | O lembrete desta consulta já foi enviado. Só é permitido um lembrete por consulta. |
| 409 | A consulta já está confirmada |
| 409 | O lembrete de confirmação só pode ser enviado antes do horário da consulta |

### `POST /api/consultas/lembretes`

Envia o pedido de confirmação para todas as consultas `Agendada` ou `Remarcada`, sem resposta, de hoje em diante, ainda sem pedido e que ainda não começaram. Resposta **200**: `{ "enviados": 3, "consultas": [ ... ] }`. Se enviou algum, cria a notificação "Pedidos de confirmação enviados" para a recepção.

---

## Pagamentos

Regras completas em [Pagamentos](Pagamentos).

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| POST | `/api/consultas/:id/pagamento` | Equipe, Pac. | Registra pagamento manual (balcão ou simulado) |
| POST | `/api/consultas/:id/pagamento/checkout` | Equipe, Pac. | Abre a sessão do Stripe |
| POST | `/api/consultas/:id/pagamento/verificar` | Equipe, Pac. | Confere a sessão no Stripe |
| POST | `/api/consultas/:id/pagamento/lembrete` | Equipe | Lembra o paciente de pagar |
| GET | `/api/pagamentos/config` | Público | Diz se o pagamento on-line está ativo |
| POST | `/api/pagamentos/webhook` | Público (Stripe, com assinatura) | Recebe eventos do Stripe |

### `POST /api/consultas/:id/pagamento`

Corpo: `{ "metodo": "Pix" }`. Métodos aceitos: `Pix`, `Cartão de crédito`, `Cartão de débito`, `Dinheiro`. Grava `gateway: "Recepção"` e um comprovante `PAG-<codigo>-...`. Resposta **200**: a consulta.

| Código | Mensagem |
|---|---|
| 400 | Escolha a forma de pagamento: Pix, Cartão de crédito, Cartão de débito, Dinheiro |
| 409 | Use o pagamento on-line da consulta (paciente, com Stripe configurado) |
| 409 | Esta consulta já está paga |
| 409 | Não há pagamento liberado para esta consulta. Ele é liberado para pacientes particulares depois que a consulta é realizada. |

### `POST /api/consultas/:id/pagamento/checkout`

Sem corpo. Resposta **200**: `{ "clientSecret": "cs_..._secret_...", "chavePublica": "pk_...", "teste": true }`.

| Código | Mensagem |
|---|---|
| 503 | O pagamento on-line ainda não está configurado nesta clínica |
| 409 | Esta consulta já está paga |
| 409 | Não há pagamento liberado para esta consulta... |
| 409 | Seu pagamento já foi enviado e está aguardando confirmação (Pix ou boleto). Assim que cair, você recebe um aviso. |
| 502 | Stripe: `<erro do Stripe>` |

### `POST /api/consultas/:id/pagamento/verificar`

Sem corpo. Busca a sessão no Stripe e atualiza o pagamento. Resposta **200**: a consulta. **409** "Esta consulta não tem cobrança"; **502** em erro do Stripe.

### `POST /api/consultas/:id/pagamento/lembrete`

Sem corpo. Notifica e envia e-mail de lembrete. Resposta **200**: a consulta. **409** "O lembrete de pagamento já foi enviado. Envie de novo a partir de `<data e hora>`." (intervalo de 24 h), além dos erros de cobrança inexistente ou já paga.

### `GET /api/pagamentos/config`

Resposta **200**: `{ "gateway": "Stripe", "teste": true }` ou `{ "gateway": null, "teste": false }`.

### `POST /api/pagamentos/webhook`

Chamado pelo Stripe, com o cabeçalho `Stripe-Signature`. Lê o corpo **cru** (registrado antes do `express.json()` no `app.js`).

| Resposta | Quando |
|---|---|
| 503 | Stripe ou `STRIPE_WEBHOOK_SECRET` não configurados |
| 400 | `Assinatura inválida: ...` |
| 200 `{ "recebido": true }` | Evento tratado ou ignorado |
| 500 | Falha ao processar (o Stripe tenta de novo depois) |

Eventos tratados: `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `checkout.session.expired`.

---

## Lista de espera (`/fila-espera`)

Arquivo: `filaEsperaRoutes.js`. **Todas: Equipe e Pac.** Regras em [Lista de Espera](Lista-de-Espera).

| Método | Caminho | O que faz |
|---|---|---|
| GET | `/api/fila-espera` | Lista entradas (equipe: todas; paciente: as dele) |
| POST | `/api/fila-espera` | Entra na lista de um horário ocupado |
| POST | `/api/fila-espera/:id/aceitar` | Fica com o horário oferecido |
| DELETE | `/api/fila-espera/:id` | Sai da lista ou recusa a oferta |

### `GET /api/fila-espera`

Filtro: `status=Aguardando|Oferecido`. Cada item vem com `posicao` (1 = próximo a receber a vaga; `null` nas entradas antigas sem horário).

### `POST /api/fila-espera`

```json
{
  "profissional": "<id do médico do horário desejado>",
  "data": "2026-11-20",
  "hora": "09:00",
  "alternativa": { "profissional": "<id>", "data": "2026-11-21", "hora": "10:00" },
  "consultaAlternativa": "<id de uma consulta já marcada>",
  "paciente": "<id>  (só a equipe envia)"
}
```

Use `alternativa` (marca uma consulta nova) **ou** `consultaAlternativa` (usa uma consulta aberta do paciente). Resposta **201**: a entrada com `posicao` e `consultaAlternativaCriada` (a consulta nova, ou `null`).

| Código | Mensagem |
|---|---|
| 400 | Informe o paciente, o médico, a data e o horário desejado |
| 409 | Esse horário já passou |
| 404 | Profissional não encontrado |
| 409 | Esse horário está livre: é só agendar direto |
| 409 | Você já tem consulta nesse horário |
| 422 | Motivo da elegibilidade |
| 409 | Você já está na lista de espera desse horário |
| 409 | A lista de espera desse horário está completa (5 pacientes). Escolha outro horário. |
| 404 | Consulta alternativa não encontrada |
| 422 | Escolha também um horário livre como alternativa (paciente sem alternativa) |

Erros do agendamento da alternativa (horário indisponível etc.) também podem aparecer.

### `POST /api/fila-espera/:id/aceitar`

Resposta **200**: a consulta no horário desejado.

| Código | Mensagem |
|---|---|
| 404 | Entrada da lista de espera não encontrada (inclusive se for de outro paciente) |
| 409 | Ainda não chegou a sua vez nesse horário |
| 409 | O prazo para ficar com esse horário terminou |
| 409 | Esse horário não está mais disponível |

### `DELETE /api/fila-espera/:id`

Resposta **200**: `{ "mensagem": "Saiu da lista de espera" }`. Se a entrada tinha uma oferta, a vaga passa para o próximo.

---

## Notificações (`/notificacoes`)

Arquivo: `notificacaoRoutes.js`. Todas exigem login. Detalhes em [E-mails e Notificações](E-mails-e-Notificacoes).

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/notificacoes` | Logado | Avisos do usuário (até 50, mais novos primeiro) |
| POST | `/api/notificacoes` | Equipe, Prof. | Cria aviso ou documento |
| PATCH | `/api/notificacoes/lidas` | Logado | Marca todas como lidas |
| PATCH | `/api/notificacoes/:id/lida` | Logado | Marca uma como lida |

**GET** filtro: `naoLidas=true`. Cada item vem com `lida: true|false` (o campo `lidaPor` não é enviado).

**POST** corpo:

```json
{ "titulo": "Atestado médico", "texto": "Atesto para os devidos fins...", "publico": ["paciente"], "paciente": "<id>", "acao": "documento" }
```

| Código | Mensagem |
|---|---|
| 400 | Informe o público com os perfis: paciente, recepcionista, profissional, administrador |
| 404 | Paciente não encontrado |
| 403 | Você só pode enviar documentos para os seus pacientes (médico sem consulta com esse paciente) |
| 400 | Aviso para um paciente deve ter só o público paciente |
| 400 | Escolha o paciente que vai receber o aviso (médico tentando avisar todos os pacientes) |
| 400 | Informe título e texto |

Resposta **201**: a notificação. `acao: "documento"` só é aceita quando há paciente escolhido.

**PATCH `/lidas`** resposta: `{ "atualizadas": 5 }`. **PATCH `/:id/lida`** resposta: a notificação; **404** "Notificação não encontrada" se o usuário não puder vê-la.

---

## Especialidades (`/especialidades`)

Arquivo: `especialidadeRoutes.js`.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/especialidades` | Público | Lista todas (ativas e inativas), por nome |
| POST | `/api/especialidades` | Admin | Cria: `{ "nome" }` |
| PUT | `/api/especialidades/:id` | Admin | Edita: `{ "nome"?, "ativo"? }` |
| PATCH | `/api/especialidades/:id/status` | Admin | Alterna ativa / inativa |

Renomear atualiza os médicos, as coberturas dos convênios e a fila de espera que usavam o nome antigo (as consultas antigas mantêm o nome antigo). Erros: **404** "Especialidade não encontrada"; **409** "Já existe um cadastro com este nome".

---

## Convênios (`/convenios`)

Arquivo: `convenioRoutes.js`.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/convenios` | Público | Lista todos, por nome (a tela de cadastro usa) |
| POST | `/api/convenios` | Admin | Cria: `{ "nome", "coberturas"?: [...], "ativo"? }` |
| PUT | `/api/convenios/:id` | Admin | Edita os mesmos campos |
| PATCH | `/api/convenios/:id/status` | Admin | Alterna ativo / inativo |

`coberturas` vazia significa que o convênio cobre todas as especialidades. Erros: **404** "Convênio não encontrado"; **409** "Já existe um cadastro com este nome".

---

## Configurações (`/configuracoes`)

Arquivo: `configuracaoRoutes.js`.

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/configuracoes` | Logado | Dados da clínica |
| PUT | `/api/configuracoes` | Equipe | Atualiza |

**PUT** campos aceitos: `nome`, `cnpj`, `telefone`, `email`, `antecedenciaLembreteHoras` (mínimo 1), `valorConsulta` (mínimo 0).

```bash
curl -X PUT http://localhost:3000/api/configuracoes \
  -H "Authorization: Bearer SEU_TOKEN" -H "Content-Type: application/json" \
  -d '{"valorConsulta":180,"antecedenciaLembreteHoras":24}'
```

---

## Relatórios (`/relatorios`)

| Método | Caminho | Quem | O que faz |
|---|---|---|---|
| GET | `/api/relatorios/resumo` | Equipe | Indicadores do painel |

Resposta **200**:

| Campo | Significado |
|---|---|
| `total` | Total de consultas no banco |
| `hoje` | Consultas com data de hoje (qualquer status) |
| `realizadas`, `faltas`, `canceladas` | Contagens por status |
| `presenca` | `realizadas / (realizadas + faltas)` em %, arredondado |
| `pendentesConfirmacao` | Consultas de hoje em diante, `Agendada`/`Remarcada`, sem resposta |
| `pacientesAtivos` | Pacientes com status `Ativo` |
| `porDia` | Últimos 7 dias (6 dias atrás até hoje): `{ data, total }` |
| `ocupacao` | Por médico ativo, nos próximos 7 dias: `{ profissional, especialidade, agendadas, capacidade, ocupacao }` (capacidade = horários de 30 min do expediente; `ocupacao` em %) |
