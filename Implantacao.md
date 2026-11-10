# Implantação

A API publicada roda no **Render**, com banco no **MongoDB Atlas**. A interface web fica na **Vercel**.

| Componente | Serviço | Endereço |
|---|---|---|
| API | Render (plano grátis) | https://clinica-senai-api.onrender.com |
| Banco | MongoDB Atlas | (privado) |
| Interface web | Vercel | https://gestao-consultas.vercel.app |
| Pagamentos | Stripe | |
| E-mail | Brevo | |

## `render.yaml`

O repositório já descreve o serviço no arquivo `render.yaml` (Blueprint do Render):

| Item | Valor |
|---|---|
| Tipo | `web`, nome `clinica-senai-api` |
| Runtime | `node` (com `NODE_VERSION=22`) |
| Plano | `free`, região `virginia` |
| Build | `npm install` |
| Início | `npm run setup && npm start` |
| Verificação de saúde | `GET /` |

### Variáveis no `render.yaml`

| Variável | Como é preenchida |
|---|---|
| `NODE_VERSION` | `22` (fixo) |
| `JWT_SECRET` | gerada pelo Render (`generateValue: true`) |
| `JWT_EXPIRES_IN` | `8h` (fixo) |
| `SENHA_PADRAO` | `123456` (fixo) |
| `MONGODB_URI` | **no painel** (`sync: false`) |
| `ADMIN_SENHA` | **no painel** |
| `CORS_ORIGIN` | **no painel** |
| `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET` | **no painel** |
| `FRONTEND_URL` | **no painel** |

As variáveis de e-mail **não** estão no `render.yaml`. Para enviar e-mails pelo Render, adicione no painel `BREVO_API_KEY` e `EMAIL_REMETENTE` (e, se quiser, `EMAIL_NOME`). O plano grátis do Render bloqueia SMTP, por isso o Brevo (que envia por HTTPS).

## Passo a passo

1. **MongoDB Atlas**
   - Crie um cluster (o gratuito serve) e um usuário do banco.
   - Em **Network Access**, libere o acesso do Render (o mais simples é `0.0.0.0/0`).
   - Copie a string de conexão e coloque o nome do banco no fim, por exemplo:
     `mongodb+srv://usuario:senha@cluster0.exemplo.mongodb.net/clinica-senai`
2. **Render**
   - **New → Blueprint** e escolha o repositório `clinica-consulta/clinica-backend`.
   - Preencha no painel: `MONGODB_URI`, `ADMIN_SENHA`, `CORS_ORIGIN`, `FRONTEND_URL` e, se for usar, as chaves do Stripe.
   - Adicione `BREVO_API_KEY` e `EMAIL_REMETENTE` para os e-mails.
3. **Stripe** (opcional): cadastre o webhook `https://<sua-api>.onrender.com/api/pagamentos/webhook`. Veja [Pagamentos](Pagamentos#como-configurar-e-testar-modo-de-teste).
4. **Interface web:** aponte o site para a URL da API (veja o repositório `clinica-frontend`).

## O setup a cada início

O comando de início é `npm run setup && npm start`. Por isso:

- **Primeiro deploy:** o setup cria a clínica, os convênios, as especialidades e os acessos iniciais. A senha do administrador `marco@senai.org.br` vem de `ADMIN_SENHA`, porque no Render não há terminal para digitar.
- **Próximos deploys e reinícios:** o setup vê que já existe administrador e **não mexe** em acessos nem configurações. Só aplica, uma única vez, as atualizações de dados novas de `src/seed/catalogo.js`.
- O `.env` **não** é criado no Render (o setup só cria quando `MONGODB_URI` não está no ambiente).
- Se o setup falhar (por exemplo, banco inacessível ou falta de `ADMIN_SENHA` num banco novo), ele termina com erro e o `npm start` **não roda**.

## Plano grátis: a API dorme

No plano grátis, o Render desliga o serviço depois de um tempo sem acessos. A próxima requisição o liga de novo, e a primeira resposta demora (o serviço precisa subir, rodar o setup e conectar no banco).

Consequências:

- o site pode parecer travado no primeiro acesso do dia; basta esperar e tentar de novo;
- enquanto a API está desligada, as [Rotinas Automáticas](Rotinas-Automaticas) não rodam; elas recuperam o atraso quando a API acorda (encerramento e fila), mas um aviso do dia cujo prazo inteiro passou com a API desligada não é enviado;
- o webhook do Stripe também acorda a API; se ela demorar, o Stripe tenta de novo.

## CORS e `FRONTEND_URL`

- `CORS_ORIGIN` lista os sites que podem chamar a API, separados por vírgula, **sem barra no fim**. Ex.: `https://gestao-consultas.vercel.app,http://localhost:5173`.
- Vazio: libera qualquer origem (bom só para desenvolvimento).
- `FRONTEND_URL` é o endereço do site usado nos e-mails (logo e botões) e no retorno do Stripe. Vazio: usa o **primeiro** endereço de `CORS_ORIGIN`. Barras no fim são removidas.

Se o primeiro endereço do `CORS_ORIGIN` for o `localhost`, defina `FRONTEND_URL` com o endereço público. Senão, os links dos e-mails vão apontar para o `localhost`.

## Como conferir o deploy

1. **A API responde:**
   ```bash
   curl https://clinica-senai-api.onrender.com/
   # {"mensagem":"API Gestão de Consultas funcionando!","documentacao":"/api"}
   ```
2. **O banco está certo e o login funciona:**
   ```bash
   curl -X POST https://clinica-senai-api.onrender.com/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"marco@senai.org.br","senha":"<ADMIN_SENHA>"}'
   ```
3. **Listas públicas:** `GET /api/especialidades` e `GET /api/convenios` devem trazer dados.
4. **Stripe:** `GET /api/pagamentos/config` deve responder `{"gateway":"Stripe","teste":true}` (em modo de teste).
5. **Logs do Render:** procure por "MongoDB conectado com sucesso! (banco: ...)", pela mensagem do setup ("Banco ... já configurado..." ou "Pronto! Banco ...") e por "Servidor rodando em ...".
6. **Site:** abra https://gestao-consultas.vercel.app e faça login. Se aparecer erro de CORS no console do navegador, confira o `CORS_ORIGIN`.

## Versões

Cada versão é marcada com uma tag `vX.Y.Z` na branch `main` e publicada em [Releases](https://github.com/clinica-consulta/clinica-backend/releases). Veja o [Histórico de Versões](Historico-de-Versoes).
