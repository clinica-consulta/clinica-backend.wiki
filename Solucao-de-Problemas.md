# Solução de Problemas

Problemas comuns e o que fazer. As mensagens entre aspas são as que a API devolve.

## A API não sobe

**"MONGODB_URI não definida. Rode npm run setup para gerar o .env"**
Não há `.env` (ou a variável está vazia). Rode `npm run setup` ou crie a variável.

**"Não foi possível iniciar a API: ..." / demora 10 s e falha**
O MongoDB não respondeu. Confira se o serviço do MongoDB está rodando (`mongodb://127.0.0.1:27017`) ou se a string do Atlas está certa e o IP está liberado em **Network Access**.

**"JWT_SECRET não definido. Rode npm run setup para gerar o .env"**
Aparece no login. Defina `JWT_SECRET` (o setup gera uma no `.env`).

**"Erro no setup: Nenhuma senha informada para o administrador"**
O setup precisa da senha do administrador num banco novo e não há terminal (por exemplo, no Render). Defina `ADMIN_SENHA`.

## A API publicada não responde ou demora muito

No plano grátis do Render, a API **dorme** depois de um tempo sem acesso. O primeiro acesso a acorda e pode demorar. Espere e tente de novo. Se nunca responder, veja os logs no painel do Render (setup com erro impede o `npm start`). Veja [Implantação](Implantacao#plano-grátis-a-api-dorme).

## Erro de CORS no navegador

O site não está em `CORS_ORIGIN`.

- Coloque o endereço exato do site, com `https://` e **sem barra no fim**.
- Vários endereços vão separados por vírgula.
- Depois de mudar no Render, a variável só vale quando o serviço reinicia (salve e faça um novo deploy, se ele não reiniciar sozinho).

## Os e-mails não chegam

1. **Nenhum envio configurado:** sem Brevo e sem SMTP, a API não envia nada (o código de redefinição aparece na tela como `codigoTeste`).
2. **No Render grátis com SMTP:** o SMTP é bloqueado. Use `BREVO_API_KEY` + `EMAIL_REMETENTE`.
3. **Brevo:** o `EMAIL_REMETENTE` precisa estar **verificado** no Brevo. Erros aparecem no log como "Falha ao enviar e-mail (...): Brevo respondeu ...".
4. **Gmail por SMTP:** use uma **senha de app**, não a senha normal da conta. Porta 587 (ou 465).
5. **Caixa de spam:** confira.
6. **Brevo tem prioridade:** se as variáveis do Brevo estiverem preenchidas, o SMTP é ignorado, mesmo configurado.

Falha de e-mail nunca desfaz a ação: a consulta continua marcada, cancelada etc.

## E-mail chega sem logo ou sem botão

O endereço do site não está definido. Preencha `FRONTEND_URL` (ou `CORS_ORIGIN`). A logo vem de `<FRONTEND_URL>/email/logo.png`. Se os links apontam para `localhost`, o primeiro endereço de `CORS_ORIGIN` é o local: defina `FRONTEND_URL` com o endereço público.

## Recebi e-mails reais rodando no computador

Se o `.env` local tem Brevo ou SMTP, a API envia e-mails de verdade, inclusive pelas rotinas automáticas (encerramento, aviso do dia, fila). Para desenvolver sem enviar, deixe essas variáveis vazias.

## Cadastro: "já existe"

| Mensagem | Causa | O que fazer |
|---|---|---|
| "Já existe uma conta com este e-mail" (409) | Já há um login com esse e-mail (de qualquer perfil) | Use "Esqueci minha senha" ou outro e-mail |
| "Já existe um cadastro com este cpf" (409) | Outro paciente tem esse CPF | Procure o cadastro existente; se for um cadastro antigo a apagar, a equipe pode excluir o paciente (exclusão completa libera CPF e e-mail) |
| "Já existe um cadastro com este email" (409) | Ficha de paciente, médico ou usuário com esse e-mail | Idem |
| "Dados inválidos" + "CPF inválido. Confira os números." (400) | Dígitos verificadores errados | Confira o CPF |

## Não consigo agendar (erro 422)

A mensagem diz o motivo (veja [RN03](Regras-de-Negocio#rn03--elegibilidade-para-agendar)):

| Mensagem | O que fazer |
|---|---|
| "A carteirinha do X venceu em DD/MM/AAAA. Atualize a validade no cadastro." | Atualize `carteirinha.validade` (`PUT /api/pacientes/:id`). A validade é comparada com o **dia da consulta** |
| "Cadastre a carteirinha do X (número, validade e plano) para agendar." | Cadastro antigo sem carteirinha: preencha os três campos |
| "O convênio X não cobre Y." | O administrador ajusta as coberturas do convênio, ou o paciente agenda como particular |
| "O convênio X não é mais aceito pela clínica..." | Convênio desativado ou renomeado: atualize o convênio do paciente |
| "Especialidade indisponível no momento." | Especialidade desativada |
| "Cadastro do paciente está inativo." | A equipe reativa o paciente |

## "Horário indisponível para este profissional" (409)

O horário foi tomado, está bloqueado, está fora do expediente, já passou, ou está **reservado** para alguém da lista de espera. Consulte de novo `GET /api/consultas/horarios`.

## O paciente não consegue confirmar

"A confirmação fica disponível quando a recepção enviar o pedido de confirmação" (409). A recepção precisa enviar o pedido (`POST /api/consultas/:id/lembrete`). Depois de uma remarcação, é preciso um **novo** pedido.

## A consulta não muda mais de status

- "A consulta foi encerrada: já passou 1 hora do horário marcado": o momento de agir passou. A equipe ainda pode registrar ou corrigir o resultado.
- "O horário da consulta já começou: registre se ela foi realizada ou se o paciente não compareceu": na janela de atendimento não se cancela nem se confirma.
- "Esta consulta já foi paga e não pode deixar de ser realizada": por segurança, não há como desfazer.

Veja o [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta).

## Consultas mudaram de status sozinhas

É o encerramento automático: 1 hora após o horário, sem resultado registrado, `Confirmada` vira `Realizada` e o resto vira `Não compareceu`. A equipe pode corrigir. Veja [Rotinas Automáticas](Rotinas-Automaticas).

## Pagamento

| Situação | Causa e solução |
|---|---|
| "O pagamento on-line ainda não está configurado nesta clínica" (503) | Faltam `STRIPE_SECRET_KEY` e/ou `STRIPE_PUBLISHABLE_KEY` |
| "Não há pagamento liberado para esta consulta..." (409) | A consulta não é de particular ou ainda não foi realizada |
| "Use o pagamento on-line da consulta" (409) | Com Stripe ligado, o paciente não usa o pagamento manual |
| Pix pago, mas continua "Pendente" | O webhook não está chegando. Confira o endpoint, os eventos (inclusive `checkout.session.async_payment_succeeded`) e o `STRIPE_WEBHOOK_SECRET`. O botão de verificar (`POST .../pagamento/verificar`) também sincroniza |
| Webhook responde 400 "Assinatura inválida" | `STRIPE_WEBHOOK_SECRET` errado (o do painel e o do Stripe CLI são diferentes) |
| Webhook responde 503 | Stripe ou `STRIPE_WEBHOOK_SECRET` não configurados na API |
| "Seu pagamento já foi enviado e está aguardando confirmação..." (409) | Há um Pix ou boleto em andamento. Espere a compensação. Se o pagamento falhou de vez, a recepção pode registrar o pagamento no balcão (`POST /api/consultas/:id/pagamento`) |
| "O lembrete de pagamento já foi enviado. Envie de novo a partir de ..." (409) | Limite de um lembrete a cada 24 h |

## Lista de espera

| Mensagem | Significado |
|---|---|
| "Esse horário está livre: é só agendar direto" | Não há fila para horário livre |
| "Escolha também um horário livre como alternativa" (422) | O paciente precisa marcar uma alternativa |
| "A lista de espera desse horário está completa (5 pacientes)..." | Limite de 5 |
| "Ainda não chegou a sua vez nesse horário" | A entrada ainda está `Aguardando` |
| "O prazo para ficar com esse horário terminou" | A oferta de 2 h venceu; a vaga foi para o próximo |

## Login

| Mensagem | O que fazer |
|---|---|
| "E-mail ou senha incorretos" (401) | Confira. Quem foi cadastrado pela equipe começa com `SENHA_PADRAO` (padrão `123456`) |
| "Seu acesso está desativado" (403) | A equipe precisa reativar (paciente, médico ou usuário) |
| "Sessão expirada ou inválida. Faça login novamente" (401) | O token venceu (`JWT_EXPIRES_IN`, padrão 8 h) ou o `JWT_SECRET` mudou |
| "O CPF não confere com o cadastro deste e-mail" | Na redefinição de senha do paciente, use o CPF do cadastro |
| "Código inválido ou expirado" | O código vale 15 min e cai depois de 5 erros. Peça outro |

## Testes falhando

- MongoDB parado: o `before` falha na conexão.
- Não rode os testes em paralelo com outro processo usando o mesmo banco de teste.
- Veja [Testes](Testes).
