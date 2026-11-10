# Instalação e Configuração

Esta página mostra como rodar a API no seu computador, do zero.

## 1. Pré-requisitos

| Programa | Versão | Para quê |
|---|---|---|
| Node.js | 20 ou mais novo | Rodar a API (o `package.json` exige `node >= 20`) |
| npm | o que vem com o Node | Instalar as dependências e rodar os scripts |
| MongoDB | qualquer versão atual | Banco de dados local em `mongodb://127.0.0.1:27017` (pode ser o MongoDB Community Server; o MongoDB Compass ajuda a ver os dados) |
| Git | qualquer | Clonar o repositório |

Em vez do MongoDB local, você pode usar um banco no **MongoDB Atlas**. Basta trocar a `MONGODB_URI` (veja abaixo).

## 2. Clonar e instalar

```bash
git clone https://github.com/clinica-consulta/clinica-backend.git
cd clinica-backend
npm install
```

## 3. Preparar o banco: `npm run setup`

```bash
npm run setup
```

O que esse comando faz (arquivo `src/seed/setup.js`):

1. **Cria o `.env`** na raiz, se ele ainda não existir e se `MONGODB_URI` não estiver definida no ambiente. O arquivo nasce com:
   - `PORT=3000`
   - `MONGODB_URI=mongodb://127.0.0.1:27017/clinica-senai`
   - `JWT_SECRET=` um valor aleatório de 96 caracteres
   - `JWT_EXPIRES_IN=8h`
   - `CORS_ORIGIN=` (vazio)
   - `SENHA_PADRAO=123456`
2. Conecta no banco e sincroniza os índices de todas as coleções.
3. Se o banco **ainda não tem administrador**, cria a clínica e os acessos iniciais:
   - dados da clínica: **Clínica Senai** (CNPJ, telefone e e-mail fictícios);
   - especialidades: Clínica geral, Cardiologia e Pediatria;
   - 12 convênios: Particular, Unimed, Bradesco Saúde, SulAmérica, Amil, Hapvida, NotreDame Intermédica, Porto Seguro Saúde, Prevent Senior, Golden Cross, Cassi e São Francisco Saúde (todos cobrindo todas as especialidades);
   - três acessos (tabela abaixo).
4. Aplica as **atualizações de dados** que ainda não rodaram naquele banco (`src/seed/catalogo.js`). Cada uma roda **uma única vez** e fica registrada no campo `atualizacoes` da configuração da clínica:
   - `2026-10-corpo-clinico`: cria 12 especialidades (Clínica geral, Cardiologia, Pediatria, Dermatologia, Ortopedia, Ginecologia, Oftalmologia, Neurologia, Psiquiatria, Endocrinologia, Otorrinolaringologia e Urologia) e completa cada especialidade ativa com **2 médicos ativos**;
   - `2026-11-convenios`: cadastra os convênios da lista acima que ainda faltarem.

### Acessos criados pelo setup

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | `marco@senai.org.br` | a que você digitar no terminal (mínimo 6 caracteres), ou o valor de `ADMIN_SENHA` |
| Recepção | `recepcao@senai.org.br` | `SENHA_PADRAO` (padrão `123456`) |
| Profissional | `carlos.mendes@senai.org.br` (Dr. Carlos Mendes, Clínica geral) | `SENHA_PADRAO` |
| Médicos do corpo clínico | `nome.sobrenome@senai.org.br` (ex.: `ana.martins@senai.org.br`) | `SENHA_PADRAO` |

Usuários que já existem **mantêm a senha** que têm.

### Opções do setup

| Comando | O que faz |
|---|---|
| `npm run setup` | Banco novo: cria tudo. Banco já configurado (já tem administrador): **não mexe** em acessos nem configurações; só aplica as atualizações de dados novas. |
| `npm run setup -- --forcar` | Recria o que faltar mesmo em banco já configurado. Reativa os acessos iniciais (status "Ativo"), mantendo as senhas, e **regrava os dados da clínica** (nome, CNPJ, telefone, e-mail) com os valores do setup. |
| `npm run setup -- --limpar` | **Apaga o banco inteiro** e cria tudo de novo. Use com cuidado. |

> O `--` antes da opção é necessário para o npm repassar a opção ao script.

## 4. Rodar a API

```bash
npm run dev     # com nodemon: reinicia sozinha quando você salva um arquivo
# ou
npm start       # node src/server.js, sem recarga
```

A API sobe em `http://localhost:3000` (ou na porta de `PORT`). Para conferir:

```bash
curl http://localhost:3000/
# {"mensagem":"API Gestão de Consultas funcionando!","documentacao":"/api"}
```

Ao subir, a API também liga as [Rotinas Automáticas](Rotinas-Automaticas) (encerramento de consultas, aviso do dia e lista de espera).

> **Cuidado com e-mails reais.** Se o seu `.env` tiver SMTP ou Brevo configurados, a API envia e-mails de verdade para os pacientes (inclusive pelas rotinas automáticas). Para desenvolver sem enviar nada, deixe essas variáveis vazias.

## 5. Variáveis de ambiente

Todas são lidas de `process.env`. No computador elas vêm do `.env` (carregado pelo `dotenv` em `src/server.js` e `src/seed/setup.js`). No Render, vêm do painel. Não existe `.env.example` no repositório: o próprio `npm run setup` gera o `.env` inicial. O `.env` está no `.gitignore` e **nunca** deve ir para o GitHub.

Os exemplos abaixo são **fictícios**.

### Básicas

| Variável | Para que serve | Obrigatória? | Exemplo |
|---|---|---|---|
| `MONGODB_URI` | Endereço do MongoDB, com o nome do banco no fim | **Sim** (sem ela a API não sobe) | `mongodb://127.0.0.1:27017/clinica-senai` |
| `JWT_SECRET` | Segredo que assina os tokens de login | **Sim** (sem ela login e rotas protegidas falham) | `troque-por-um-texto-longo-e-aleatorio` |
| `JWT_EXPIRES_IN` | Validade do token | Não (padrão `8h`) | `8h`, `1d` |
| `PORT` | Porta HTTP | Não (padrão `3000`) | `3000` |
| `CORS_ORIGIN` | Origens (sites) que podem chamar a API, separadas por vírgula. Vazio libera qualquer origem | Não | `http://localhost:5173,https://meu-site.vercel.app` |
| `FRONTEND_URL` | Endereço do site. Usado nos botões e na logo dos e-mails e no retorno do Stripe. Vazio: usa o primeiro endereço de `CORS_ORIGIN` | Não (mas recomendado) | `https://meu-site.vercel.app` |
| `SENHA_PADRAO` | Senha inicial de quem é cadastrado pela equipe ou pelo setup | Não (padrão `123456`) | `123456` |
| `ADMIN_SENHA` | Senha do administrador criada pelo setup. Sem ela, o setup pergunta no terminal | Não no computador; **sim** no Render (lá não há terminal) | `SenhaForte!2026` |
| `TZ_CLINICA` | Fuso horário usado em todas as datas e horas | Não (padrão `America/Sao_Paulo`) | `America/Sao_Paulo` |

### E-mail (escolha um dos dois jeitos)

Sem nenhum deles, nenhum e-mail sai e o código de redefinição de senha aparece na própria resposta da API e no terminal. Detalhes em [E-mails e Notificações](E-mails-e-Notificacoes).

| Variável | Para que serve | Obrigatória? | Exemplo |
|---|---|---|---|
| `BREVO_API_KEY` | Chave da API do Brevo (envio por HTTPS). Tem prioridade sobre o SMTP | Só para usar o Brevo | `xkeysib-exemplo` |
| `EMAIL_REMETENTE` | E-mail remetente verificado no Brevo | Só para usar o Brevo | `nao-responda@minha-clinica.com` |
| `EMAIL_NOME` | Nome do remetente no Brevo | Não (padrão `Clínica Senai`) | `Clínica Senai` |
| `SMTP_HOST` | Servidor SMTP | Só para usar SMTP | `smtp.gmail.com` |
| `SMTP_PORT` | Porta do SMTP (465 usa conexão segura direta) | Não (padrão `587`) | `587` |
| `SMTP_USER` | Usuário do SMTP | Só para usar SMTP | `minha.conta@gmail.com` |
| `SMTP_PASS` | Senha do SMTP (no Gmail, uma "senha de app") | Só para usar SMTP | `abcd efgh ijkl mnop` |
| `SMTP_FROM` | Remetente exibido | Não (padrão: `SMTP_USER`) | `Clínica <minha.conta@gmail.com>` |

### Stripe (pagamento on-line)

Sem as duas chaves, o pagamento on-line fica desligado e o paciente paga em modo simulado. Detalhes em [Pagamentos](Pagamentos).

| Variável | Para que serve | Obrigatória? | Exemplo |
|---|---|---|---|
| `STRIPE_SECRET_KEY` | Chave secreta (`sk_test_...`, `rk_test_...` ou de produção) | Para ligar o Stripe | `sk_test_exemplo` |
| `STRIPE_PUBLISHABLE_KEY` | Chave publicável, enviada ao site | Para ligar o Stripe | `pk_test_exemplo` |
| `STRIPE_WEBHOOK_SECRET` | Segredo de assinatura do webhook | Para o webhook funcionar (sem ela o webhook responde 503) | `whsec_exemplo` |

### Só para os testes

| Variável | Para que serve | Padrão |
|---|---|---|
| `MONGODB_URI_TESTE` | Banco usado pelo `npm test` | `mongodb://127.0.0.1:27017/gestao-consultas-teste` |

## 6. Dados de demonstração (opcional)

Além do setup, o repositório tem um **seed de demonstração** em `src/seed/popular.js` (dados em `src/seed/dados.js`). Ele é usado pelos [Testes](Testes) e **não tem script no `package.json`**.

> **Atenção:** a função `popularBanco()` **apaga o banco inteiro** antes de criar os dados. Nunca rode apontando para um banco com dados reais.

Se quiser carregar esses dados num banco local de estudo, dá para chamar a função direto pelo Node, a partir da raiz do projeto:

```bash
node -e "require('dotenv').config({quiet:true}); const {conectarBanco,desconectarBanco}=require('./src/config/database'); const {popularBanco}=require('./src/seed/popular'); conectarBanco().then(()=>popularBanco()).then(()=>console.log('Dados de demonstração criados')).finally(desconectarBanco)"
```

O seed cria a "Clínica Vita", 3 especialidades (Cardiologia, Clínica geral, Dermatologia), os convênios Particular, Saúde Total e VidaMais, 7 pacientes, 3 médicos, 12 consultas com datas relativas a hoje, um bloqueio, entradas antigas de fila e algumas notificações.

### Logins de demonstração

Todos usam a senha `SENHA_PADRAO` (padrão **`123456`**).

| Perfil | E-mail | Quem é |
|---|---|---|
| Paciente | `paciente@demo.com` | Marina Costa (convênio Saúde Total) |
| Recepção | `recepcao@demo.com` | Rafaela Costa |
| Profissional | `profissional@demo.com` | Dra. Ana Martins (Cardiologia) |
| Administrador | `admin@demo.com` | Marcelo Andrade |

Também existem outros pacientes (`roberto@email.com`, `camila@email.com`, `joao@email.com`, `beatriz@email.com` inativa, `sofia@email.com`, `carlos@email.com`), os médicos `paulo@clinicavita.com.br` e `livia@clinicavita.com.br` e o recepcionista `tiago@clinicavita.com.br` (status "Pendente").

## 7. Rodar os testes

```bash
npm test
```

Os testes usam um banco separado (`gestao-consultas-teste`), que é apagado no fim. Veja [Testes](Testes).

## Próximos passos

- Entender o código: [Arquitetura](Arquitetura).
- Chamar os endpoints: [Referência da API](Referencia-da-API).
- Publicar: [Implantação](Implantacao).
