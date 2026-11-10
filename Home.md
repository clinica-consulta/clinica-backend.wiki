# Gestão de Consultas · API REST

Bem-vindo à wiki da API do **Gestão de Consultas**, o Projeto Integrador do SENAI.

A API é o "cérebro" da plataforma. Ela guarda os dados no MongoDB, aplica as regras de negócio (agenda, convênio, ciclo da consulta, cobrança) e controla o que cada perfil pode fazer. A interface web (site) conversa com ela por HTTP e JSON.

Com a API, a clínica consegue:

- cadastrar pacientes, médicos, especialidades e convênios;
- calcular os horários livres de cada médico (de 30 em 30 minutos);
- agendar, confirmar, remarcar e cancelar consultas;
- registrar se a consulta foi realizada ou se o paciente faltou;
- manter uma lista de espera por horário;
- cobrar a consulta do paciente particular (Stripe ou balcão);
- avisar pacientes e equipe pelo portal e por e-mail.

## Links

| O quê | Endereço |
|---|---|
| Site (interface web) | https://gestao-consultas.vercel.app |
| API publicada | https://clinica-senai-api.onrender.com |
| Repositório da API | https://github.com/clinica-consulta/clinica-backend |
| Repositório da interface | https://github.com/clinica-consulta/clinica-frontend |
| Versões (releases) | https://github.com/clinica-consulta/clinica-backend/releases |
| Quadro do projeto | https://github.com/orgs/clinica-consulta/projects/3 |

> A API publicada fica no plano grátis do Render. Se ela estiver "dormindo", o primeiro acesso demora um pouco. Veja [Implantação](Implantacao).

## Tecnologias

Tudo o que está abaixo vem do `package.json` da versão atual (**1.13.0**).

| Item | Tecnologia |
|---|---|
| Linguagem | JavaScript (CommonJS), sem TypeScript |
| Ambiente | Node.js 20 ou mais novo (`"engines": { "node": ">=20" }`); o Render usa Node 22 |
| Framework web | Express 5 |
| Banco de dados | MongoDB com Mongoose 9 |
| Login | JSON Web Token (`jsonwebtoken`) e senhas com `bcryptjs` |
| CORS | `cors` |
| Variáveis de ambiente | `dotenv` |
| E-mail | API do Brevo (por HTTPS) ou SMTP com `nodemailer` |
| Pagamentos | Stripe (`stripe`), com Checkout embutido e webhook |
| Testes | `node:test` (executor nativo do Node) e `supertest` |
| Desenvolvimento | `nodemon` (recarrega a API ao salvar) |
| Hospedagem | Render (API) e MongoDB Atlas (banco) |

Não há documentação Swagger/OpenAPI: a referência dos endpoints está nesta wiki.

## Mapa da wiki

**Começando**
- [Instalação e Configuração](Instalacao-e-Configuracao): rodar a API no seu computador, variáveis de ambiente e setup do banco.
- [Arquitetura](Arquitetura): pastas, arquivos e o caminho de uma requisição.
- [Modelagem de Dados](Modelagem-de-Dados): coleções, campos e relacionamentos.

**Usando a API**
- [Referência da API](Referencia-da-API): todos os endpoints, com permissões, corpo, respostas e erros.
- [Autenticação e Perfis](Autenticacao-e-Perfis): login, cadastro, redefinição de senha e o que cada perfil pode fazer.

**Regras do sistema**
- [Regras de Negócio](Regras-de-Negocio): RN01 a RN18 e onde cada uma está no código.
- [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta): status, momentos e quem muda o quê.
- [Lista de Espera](Lista-de-Espera): fila por horário, oferta e aceite.
- [Pagamentos](Pagamentos): cobrança do particular, Stripe e balcão.
- [E-mails e Notificações](E-mails-e-Notificacoes): avisos do portal e e-mails enviados.
- [Rotinas Automáticas](Rotinas-Automaticas): o que roda sozinho de minuto em minuto.

**Qualidade e entrega**
- [Testes](Testes): como rodar e o que é testado.
- [Implantação](Implantacao): Render, MongoDB Atlas e CORS.
- [Solução de Problemas](Solucao-de-Problemas): erros comuns e como resolver.
- [Histórico de Versões](Historico-de-Versoes): o que cada versão trouxe.

## Equipe

| Integrante | GitHub |
|---|---|
| Marco Antônio | [@mocotoTonin](https://github.com/mocotoTonin) |
| João Alexandre | [@joaoalex4ndr3](https://github.com/joaoalex4ndr3) |
| Rafaela Silva da Paz | [@Blightpb](https://github.com/Blightpb) |
| Luis Felipe Correia | [@LuisFelipeCorreia](https://github.com/LuisFelipeCorreia) |
| Tuanny Thomazelli | [@TuannyThomazelli](https://github.com/TuannyThomazelli) |
