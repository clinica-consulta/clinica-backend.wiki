# Arquitetura

A API segue uma organização em camadas simples:

- **rotas** dizem o caminho e quem pode usar;
- **controladores** leem a requisição e montam a resposta;
- **serviços** guardam as regras reutilizáveis e as integrações (e-mail, Stripe);
- **modelos** descrevem as coleções do MongoDB.

## Visão geral

```mermaid
flowchart LR
    U[Pacientes e equipe] --> F[Interface web<br/>Vercel]
    F -- HTTPS + JSON + JWT --> A[API REST<br/>Node.js + Express<br/>Render]
    F -- Checkout embutido --> S[Stripe]
    A --> D[(MongoDB<br/>Atlas ou local)]
    A --> E[E-mail<br/>Brevo ou SMTP]
    A -- cria e consulta sessões --> S
    S -- webhook assinado --> A
```

## Pastas e arquivos

```
clinica-backend/
├── src/
│   ├── server.js
│   ├── app.js
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── seed/
│   ├── services/
│   └── utils/
├── tests/api.test.js
├── docs/desenvolvimento.md
├── render.yaml
└── package.json
```

### Entrada

| Arquivo | Responsabilidade |
|---|---|
| `src/server.js` | Carrega o `.env`, conecta no MongoDB, liga as [Rotinas Automáticas](Rotinas-Automaticas) e abre a porta (`PORT`, padrão 3000). Se a conexão falhar, encerra o processo. |
| `src/app.js` | Monta o Express: CORS (`CORS_ORIGIN`), a rota do webhook do Stripe (com corpo cru, **antes** do `express.json()`), o leitor de JSON, a rota `GET /`, as rotas sob `/api` e, no fim, os tratadores de rota inexistente e de erros. Os testes importam este arquivo direto, sem subir o servidor. |

### `config/`

| Arquivo | Responsabilidade |
|---|---|
| `database.js` | `conectarBanco(uri)` e `desconectarBanco()`. Sem `MONGODB_URI`, lança erro pedindo para rodar o setup. Tempo limite de 10 s para achar o servidor. |
| `mongoose.js` | Padrão de saída JSON de todos os modelos: troca `_id` por `id` e esconde `__v`. Liga o `strictQuery`. |

### `middlewares/`

| Arquivo | Responsabilidade |
|---|---|
| `auth.js` | `gerarToken` (JWT com `id` e `tipo`), `autenticar` (exige `Authorization: Bearer <token>` e carrega `req.usuario`), `permitir(...perfis)` (libera só para os perfis informados) e a constante `EQUIPE = ["recepcionista", "administrador"]`. |
| `erros.js` | `rotaNaoEncontrada` (404) e `tratarErros`, que transforma qualquer erro numa resposta JSON `{ "mensagem": ... }`. |

### `routes/`

Um arquivo por recurso. O `index.js` junta todos sob `/api`:

| Prefixo | Arquivo |
|---|---|
| `/api/auth` | `authRoutes.js` |
| `/api/usuarios` | `usuarioRoutes.js` |
| `/api/pacientes` | `pacienteRoutes.js` |
| `/api/profissionais` | `profissionalRoutes.js` |
| `/api/consultas` | `consultaRoutes.js` |
| `/api/bloqueios` | `bloqueioRoutes.js` |
| `/api/fila-espera` | `filaEsperaRoutes.js` |
| `/api/notificacoes` | `notificacaoRoutes.js` |
| `/api/relatorios` | `relatorioRoutes.js` |
| `/api/especialidades` | `especialidadeRoutes.js` |
| `/api/convenios` | `convenioRoutes.js` |
| `/api/configuracoes` | `configuracaoRoutes.js` |
| `/api/pagamentos` | `pagamentoRoutes.js` (inclui o tratador do webhook, registrado no `app.js`) |

A lista completa está na [Referência da API](Referencia-da-API).

### `controllers/`

| Arquivo | Responsabilidade |
|---|---|
| `authController.js` | Login, cadastro público do paciente, perfil logado, troca de senha e redefinição por código. |
| `usuarioController.js` | Equipe interna (recepcionistas e administradores). |
| `pacienteController.js` | Cadastro de pacientes. Mantém o login do paciente com os mesmos dados. Exclusão completa. |
| `profissionalController.js` | Cadastro de médicos, expediente semanal (disponibilidade) e exclusão completa. |
| `consultaController.js` | Listagem, horários livres, horários ocupados, elegibilidade, agendamento (`marcarConsulta`), mudança de status, remarcação, lembretes e pagamentos. |
| `bloqueioController.js` | Bloqueios de agenda. |
| `filaEsperaController.js` | Lista de espera (listar, entrar, aceitar oferta, sair). |
| `notificacaoController.js` | Avisos do portal, documentos do médico e marcação de leitura. |
| `especialidadeController.js` | Especialidades. Renomear atualiza médicos, convênios e fila. |
| `convenioController.js` | Convênios e coberturas. |
| `configuracaoController.js` | Dados e preferências da clínica. |
| `relatorioController.js` | Indicadores do painel. |

### `services/`

| Arquivo | Responsabilidade |
|---|---|
| `agendaService.js` | `verificarElegibilidade` (paciente, especialidade, convênio e carteirinha) e `horariosDisponiveis` (expediente menos consultas, bloqueios e reservas da fila). |
| `cicloConsultaService.js` | Momento da consulta (antes, atendimento, encerrada), encerramento automático, aviso do dia, pedido de confirmação, aviso de ausência, preparação da cobrança e o relógio das rotinas (`iniciarEncerramentoAutomatico`). |
| `filaEsperaService.js` | Regras da lista de espera: entrar, oferecer a vaga, aceitar, sair e a rotina da fila. |
| `pagamentoService.js` | Aviso de cobrança, lembrete de pagamento, confirmação do pagamento, abertura e sincronização da sessão do Stripe. |
| `stripeService.js` | Cliente do Stripe: criar e buscar sessão, descobrir o método pago, ler o webhook. Também permite trocar o cliente por um simulado nos testes. |
| `notificacaoService.js` | `notificar(...)`: cria um aviso no portal. Se falhar, só registra no console. |
| `emailService.js` | Envio de e-mail pelo Brevo (HTTPS) ou por SMTP. |
| `emailModeloService.js` | Modelo HTML do e-mail (logo, mensagem, quadro de detalhes, botão, rodapé) e versão em texto. |
| `emailConsultaService.js` | E-mails sobre uma consulta (com o quadro de detalhes) e dados da clínica para o cabeçalho. Falha de envio nunca derruba a ação. |

### `models/`

Um arquivo por coleção: `Usuario`, `Paciente`, `Profissional`, `Consulta`, `Bloqueio`, `Especialidade`, `Convenio`, `FilaEspera`, `Notificacao`, `Configuracao` e `Contador`. Detalhes em [Modelagem de Dados](Modelagem-de-Dados).

### `seed/`

| Arquivo | Responsabilidade |
|---|---|
| `setup.js` | Script do `npm run setup`: cria o `.env`, a clínica e os acessos iniciais; opções `--forcar` e `--limpar`. |
| `catalogo.js` | Atualizações de dados aplicadas uma única vez por banco (corpo clínico com 12 especialidades e 2 médicos cada; convênios comuns). |
| `dados.js` | Dados de demonstração (Clínica Vita), com datas relativas a hoje. |
| `popular.js` | `popularBanco()`: **apaga o banco** e grava os dados de demonstração. Usado pelos testes. |

### `utils/`

| Arquivo | Responsabilidade |
|---|---|
| `AppError.js` | Erro com código HTTP (`new AppError("mensagem", 409)`; padrão 400). |
| `cpf.js` | `cpfValido` (confere os dígitos verificadores) e `formatarCpf` (grava como `000.000.000-00`). |
| `datas.js` | Datas e horas no fuso da clínica (`TZ_CLINICA`): `dataISO`, `horaAtual`, `diaDaSemana`, `minutos`, `intervaloDeHorarios` (de 30 em 30 min) e `formatarDataBR`. |
| `texto.js` | `iniciais` do nome (ignora "Dr." e "Dra.") e `escolherCampos` (copia só os campos permitidos do corpo). |

## Caminho de uma requisição

Exemplo: o paciente confirma a presença com `PATCH /api/consultas/:id/status`.

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente (site)
    participant X as Express (app.js)
    participant M as autenticar / permitir
    participant K as consultaController
    participant S as Serviços
    participant D as MongoDB
    participant E as tratarErros
    C->>X: PATCH /api/consultas/:id/status + Bearer token
    X->>X: cors() e express.json()
    X->>M: rota /api/consultas
    M->>M: confere o token (JWT_SECRET)
    M->>D: busca o usuário do token
    alt sem token, token inválido ou usuário inativo
        M-->>E: AppError 401 ou 403
        E-->>C: { "mensagem": "..." }
    else tudo certo
        M->>K: req.usuario preenchido
        K->>D: busca a consulta (só as que o perfil pode ver)
        K->>S: regras (momento da consulta, notificações, e-mail)
        S->>D: grava
        K-->>C: 200 + consulta em JSON
    end
    Note over K,E: Qualquer erro lançado no controlador vai direto para tratarErros
```

### Autenticação e permissão

1. `autenticar` lê o cabeçalho `Authorization`. Se não for `Bearer <token>`, responde **401** "Faça login para continuar".
2. O token é verificado com `JWT_SECRET`. Token vencido ou adulterado: **401** "Sessão expirada ou inválida. Faça login novamente".
3. O usuário do token é buscado no banco. Não existe: **401** "Usuário não encontrado". Está inativo: **403** "Seu acesso está desativado".
4. `permitir(...)` confere o perfil. Perfil fora da lista: **403** "Você não tem permissão para esta ação".
5. Dentro do controlador, ainda há filtros por dono: o paciente só vê as próprias consultas e o profissional só as dele. Veja [Autenticação e Perfis](Autenticacao-e-Perfis).

### Tratamento de erros

O Express 5 repassa automaticamente os erros lançados em funções `async`. Por isso os controladores apenas fazem `throw new AppError(...)`, sem `try/catch`. O `tratarErros` (`src/middlewares/erros.js`) converte cada tipo de erro:

| Situação | Código | Corpo |
|---|---|---|
| `AppError` | o código do erro | `{ "mensagem": "..." }` |
| Validação do Mongoose (campo obrigatório, formato, CPF inválido...) | 400 | `{ "mensagem": "Dados inválidos", "detalhes": ["...", "..."] }` |
| Identificador inválido (`CastError`) | 400 | `{ "mensagem": "Identificador inválido: <valor>" }` |
| Valor duplicado em campo único (erro 11000) | 409 | `{ "mensagem": "Já existe um cadastro com este <campo>" }` |
| JSON malformado no corpo | 400 | `{ "mensagem": "JSON inválido no corpo da requisição" }` |
| Rota inexistente | 404 | `{ "mensagem": "Rota <MÉTODO> <caminho> não encontrada" }` |
| Qualquer outro erro | 500 | `{ "mensagem": "Erro interno do servidor" }` (o erro completo vai para o console) |

### Efeitos colaterais que não derrubam a ação

- `notificar(...)` engole o erro e só registra no console.
- `enviarEmailModelo(...)` também: se o e-mail falhar, a consulta continua marcada, cancelada etc.

## Formato das respostas

- Todo documento sai com `id` (texto) no lugar de `_id`, sem `__v`.
- O usuário nunca sai com `senha` nem com os campos do código de redefinição.
- Datas de consulta são texto `AAAA-MM-DD` e horas são texto `HH:MM`, sempre no fuso da clínica.
- Os documentos têm `createdAt` e `updatedAt` (exceto `Contador`).
