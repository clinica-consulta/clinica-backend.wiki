# Histórico de Versões

O projeto usa **versionamento semântico** (`MAIOR.MENOR.CORREÇÃO`) e **Git Flow**: cada versão sai de uma branch `release/X.Y.Z`, entra na `main` com a tag `vX.Y.Z` e é publicada em [Releases](https://github.com/clinica-consulta/clinica-backend/releases).

Versão atual: **1.14.0**.

| Versão | Data da tag | O que trouxe |
|---|---|---|
| [1.14.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.14.0) | 09/11/2026 | Novo pagamento após Pix ou boleto não pago, aviso de cancelamento no portal do paciente e avisos da recepção visíveis ao administrador |
| [1.13.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.13.0) | 09/11/2026 | Lista de espera **por horário** (até 5, com alternativa e oferta reservada por 2 h), aviso do dia com antecedência configurável, e-mails com a logo da clínica e exclusão completa de médico e paciente (inclusive consultas pagas) |
| [1.12.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.12.0) | 06/11/2026 | Exclusão de paciente pela API (cadastro, login, consultas e notificações) |
| [1.11.1](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.11.1) | 06/11/2026 | Horários ocupados por qualquer paciente ficam visíveis para todos os perfis (`GET /consultas/ocupados`) |
| [1.11.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.11.0) | 06/11/2026 | E-mails completos da consulta e confirmação do paciente só depois do pedido da recepção |
| [1.10.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.10.0) | 06/11/2026 | Confirmação só pelo paciente, resultado registrado pela recepção a qualquer momento e carteirinha do convênio |
| [1.9.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.9.0) | 06/11/2026 | Ciclo da consulta: encerramento automático 1 hora após o horário, aviso de ausência e lembrete de pagamento |
| [1.8.1](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.8.1) | 06/11/2026 | Correção: o setup completa cada especialidade com 2 médicos mesmo depois de renomeada (usa a lista de reserva) |
| [1.8.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.8.0) | 06/11/2026 | Lembrete, confirmação e registro de consulta realizada feitos uma única vez; não repete o mesmo status |
| [1.7.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.7.0) | 05/11/2026 | Pagamento on-line da consulta particular pelo **Stripe**, dentro do site (Pix, cartão e boleto); uma integração com o Mercado Pago chegou a ser feita durante o desenvolvimento dessa versão e foi trocada pelo Stripe antes da entrega; README no formato acadêmico |
| [1.6.2](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.6.2) | 04/11/2026 | Documentação: README e modelos sem emojis, seção de gestão do projeto |
| [1.6.1](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.6.1) | 04/11/2026 | Documentação do projeto, guia de desenvolvimento e modelos de issue e pull request (Git Flow) |
| [1.6.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.6.0) | 29/10/2026 | Corpo clínico com 12 especialidades e 2 médicos cada (aplicado uma única vez); médico envia atestado ou receita pelas notificações |
| [1.5.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.5.0) | 29/10/2026 | Envio de e-mail pela API do Brevo, que funciona no Render grátis |
| [1.4.1](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.4.1) | 29/10/2026 | Correção: o setup não altera banco já configurado (não desfaz exclusões e desativações a cada reinício) |
| [1.4.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.4.0) | 29/10/2026 | Administrador pode excluir médico sem consultas (ampliado para exclusão completa na 1.13.0) |
| [1.3.1](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.3.1) | 27/10/2026 | Publicação no Render (`render.yaml`), setup sem `.env` em hospedagem e tempo limite no envio de e-mail |
| [1.3.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.3.0) | 26/10/2026 | CPF na redefinição de senha, cobrança só para particular após a consulta realizada e horários só a partir da hora atual |
| [1.2.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.2.0) | 21/10/2026 | Pagamento simulado, lembrete único, recepção cadastra médicos e redefinição de senha por código |
| [1.1.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.1.0) | 20/10/2026 | Banco da Clínica Senai com acessos iniciais (`npm run setup`) |
| [1.0.0](https://github.com/clinica-consulta/clinica-backend/releases/tag/v1.0.0) | 20/10/2026 | API completa: acesso, pacientes, médicos, agenda, consultas, fila, notificações e relatórios |

## Como uma versão é feita

| Branch | Para quê | Sai de | Volta para |
|---|---|---|---|
| `main` | Versão em produção, com tag a cada entrega | | |
| `develop` | Integração das funcionalidades prontas | `main` | |
| `feature/nome` | Funcionalidade nova | `develop` | `develop` |
| `bugfix/nome` | Correção não urgente | `develop` | `develop` |
| `release/X.Y.Z` | Preparação da versão (`chore: versão X.Y.Z`) | `develop` | `main` e `develop` |
| `hotfix/X.Y.Z` | Correção urgente em produção | `main` | `main` e `develop` |
| `docs/nome` | Documentação | `develop` | `develop` |

Os commits seguem o padrão `tipo: descrição` (`feat`, `fix`, `docs`, `test`, `chore`). As tarefas ficam no [quadro do projeto](https://github.com/orgs/clinica-consulta/projects/3).
