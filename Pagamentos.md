# Pagamentos

Código: `src/services/pagamentoService.js`, `src/services/stripeService.js`, `src/routes/pagamentoRoutes.js` e as funções `pagar`, `checkout`, `verificarPagamento` e `lembrarPagamentoPendente` de `src/controllers/consultaController.js`.

## Quando existe cobrança

- Só para paciente do convênio **Particular**.
- Só **depois** que a consulta vira `Realizada` (pelo médico, pela equipe, por correção ou pelo encerramento automático).
- O valor é o `valorConsulta` das [configurações](Referencia-da-API#configurações-configuracoes) (padrão R$ 150,00), copiado para `pagamento.valor` quando a cobrança nasce.

Quando a cobrança nasce, o paciente recebe a notificação "Pagamento da consulta disponível" (`acao: "pagamento"`) e o e-mail de mesmo assunto, com o valor e o botão "Pagar consulta".

Se a equipe corrigir a consulta para `Não compareceu` com a cobrança ainda pendente, a cobrança é cancelada. Consulta paga não pode deixar de ser realizada.

## Situações do pagamento

| `pagamento.status` | Significado |
|---|---|
| `null` | Sem cobrança (convênio, ou ainda não realizada) |
| `Pendente` | Cobrança aberta |
| `Pago` | Pago (`metodo`, `codigo`, `pagoEm`, `gateway` preenchidos) |

`situacaoGateway` mostra a situação no Stripe: `open` (sessão aberta), `aguardando confirmação` (Pix ou boleto enviado, ainda não compensado), `expired` ou `paid`.

## Formas de pagar

| Forma | Quem usa | Endpoint | `gateway` |
|---|---|---|---|
| On-line pelo Stripe (Pix, cartão, boleto, carteiras) | Paciente (e equipe) | `POST /consultas/:id/pagamento/checkout` | `Stripe` |
| Balcão | Recepção / administração | `POST /consultas/:id/pagamento` | `Recepção` |
| Simulado (demonstração) | Paciente, **só sem Stripe configurado** | `POST /consultas/:id/pagamento` | `Recepção` |

Com o Stripe configurado, o paciente que tenta o pagamento manual recebe **409** "Use o pagamento on-line da consulta".

## Stripe: Checkout embutido

O formulário de pagamento é do próprio Stripe e aparece **dentro do site** (`ui_mode: "embedded_page"`). Os dados do cartão nunca passam pela API.

```mermaid
sequenceDiagram
    autonumber
    actor P as Paciente
    participant W as Site
    participant A as API
    participant S as Stripe
    A->>A: consulta Realizada (particular): pagamento Pendente
    A-->>P: portal + e-mail "Pagamento da consulta disponível"
    P->>W: clica em Pagar
    W->>A: POST /consultas/:id/pagamento/checkout
    A->>S: cria sessão (valor do servidor, metadata.consulta)
    S-->>A: sessão com client_secret
    A-->>W: { clientSecret, chavePublica, teste }
    W->>S: mostra o Checkout embutido; paciente paga
    S->>A: webhook assinado (checkout.session.*)
    A->>S: busca a sessão de novo
    A->>A: paid e valor >= cobrado: marca Pago
    A-->>P: portal "Pagamento confirmado"
    W->>A: POST /consultas/:id/pagamento/verificar (ao voltar)
    A->>S: busca a sessão
    A-->>W: consulta atualizada
```

### Abrir a sessão (`checkout`)

1. Sem Stripe configurado: **503** "O pagamento on-line ainda não está configurado nesta clínica".
2. Precisa haver cobrança `Pendente` (senão **409**).
3. Se a consulta já tem `sessaoId`:
   - sessão `complete` e paga: sincroniza e responde **409** "Esta consulta já está paga";
   - sessão `complete` e não paga (Pix/boleto esperando): **409** "Seu pagamento já foi enviado e está aguardando confirmação (Pix ou boleto)...";
   - sessão `open` com o mesmo valor: **reaproveita** a sessão.
4. Senão, cria uma sessão nova com:
   - moeda `brl`, valor em centavos;
   - item "Consulta de `<especialidade>` (#`<código>`)";
   - `customer_email` do paciente;
   - `client_reference_id` e `metadata.consulta` = id da consulta (também no Payment Intent);
   - `redirect_on_completion: "if_required"` (só sai do site se o método exigir);
   - `return_url` = `<FRONTEND_URL>/paciente?pagamento=retorno&consulta=<id>&sessao={CHECKOUT_SESSION_ID}`;
   - chave de idempotência por consulta e momento.
5. Grava `gateway: "Stripe"`, `sessaoId` e `situacaoGateway`, e devolve `{ clientSecret, chavePublica, teste }`.

As formas de pagamento oferecidas são as **ativas na conta Stripe**. Erros do Stripe viram **502** "Stripe: ...".

### Confirmar (`sincronizarComStripe`)

Usada pelo webhook e pelo `POST .../pagamento/verificar`. A API **nunca confia** no que chega de fora: sempre busca a sessão na API do Stripe.

1. Só age se o Stripe está configurado e a cobrança está `Pendente`.
2. A sessão precisa ter `metadata.consulta` igual ao id da consulta.
3. `payment_status === "paid"`:
   - se `amount_total` for **menor** que o cobrado, não confirma (registra erro no console);
   - senão, `confirmarPagamento`: `status: "Pago"`, `metodo` (ex.: "Pix", "Cartão de crédito", "Apple Pay"), `codigo` `ST-<10 últimos caracteres>`, `transacaoId`, `pagoEm`, histórico e notificações.
4. Não pago: atualiza `situacaoGateway` (`aguardando confirmação` se a sessão está `complete`, senão o status da sessão).

`confirmarPagamento` não faz nada se a consulta já estiver paga. Por isso **webhook repetido não paga duas vezes**.

Notificações do pagamento confirmado: "Pagamento recebido" (recepção e administração) e "Pagamento confirmado" com o comprovante (paciente). Não há e-mail de pagamento confirmado.

### Webhook (`POST /api/pagamentos/webhook`)

- Registrado em `src/app.js` **antes** do `express.json()`, com `express.raw`, porque a assinatura é conferida sobre o corpo cru.
- Assinatura conferida com `STRIPE_WEBHOOK_SECRET` (cabeçalho `Stripe-Signature`). Inválida: **400**.
- Eventos tratados: `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `checkout.session.expired`. Outros: **200** `{ "recebido": true }` sem fazer nada.
- A consulta é achada por `metadata.consulta` ou `client_reference_id`.
- Erro ao processar: **500** (o Stripe tenta de novo).
- Sem Stripe ou sem segredo do webhook: **503**.

Pix e boleto são **assíncronos**: a sessão fica `complete` com `payment_status: "unpaid"` até o dinheiro cair. Quem confirma é o evento `checkout.session.async_payment_succeeded`. Por isso o webhook é obrigatório para Pix e boleto.

Se o Pix ou o boleto **vence sem pagamento** (`checkout.session.async_payment_failed`, ou a intenção de pagamento volta a `requires_payment_method`/`canceled`), a API limpa a sessão guardada, marca a situação como "não concluído", registra no histórico e avisa o paciente no portal ("Pagamento não concluído", uma vez por sessão). A cobrança continua **Pendente** e o próximo `POST /pagamento/checkout` abre uma sessão nova (desde a v1.14.0).

### Saber se o Stripe está ativo

`GET /api/pagamentos/config` (público) responde `{ "gateway": "Stripe", "teste": true }` ou `{ "gateway": null, "teste": false }`. `teste` é `true` quando a chave secreta começa com `sk_test_` ou `rk_test_`.

## Pagamento no balcão

`POST /api/consultas/:id/pagamento` com `{ "metodo": "Dinheiro" }`.

- Métodos: `Pix`, `Cartão de crédito`, `Cartão de débito`, `Dinheiro`.
- Exige cobrança `Pendente`.
- Grava `gateway: "Recepção"` e o comprovante `PAG-<código>-<sufixo>`.
- Funciona também quando o Stripe está ligado (para a equipe).

## Lembrete de pagamento

`POST /api/consultas/:id/pagamento/lembrete` (equipe):

- exige cobrança `Pendente`;
- no máximo **um a cada 24 horas** por consulta (`pagamento.lembreteEm`). Antes disso: **409** "O lembrete de pagamento já foi enviado. Envie de novo a partir de `<data e hora>`.";
- notificação "Lembrete de pagamento" (`acao: "pagamento"`) e e-mail de mesmo assunto, com valor e botão "Pagar consulta".

## Variáveis do Stripe

| Variável | Uso |
|---|---|
| `STRIPE_SECRET_KEY` | Chave secreta. Junto com a publicável, liga o pagamento on-line |
| `STRIPE_PUBLISHABLE_KEY` | Chave publicável, devolvida ao site no `checkout` |
| `STRIPE_WEBHOOK_SECRET` | Segredo de assinatura do webhook (`whsec_...`) |
| `FRONTEND_URL` | Endereço do site para o `return_url` (vazio: primeiro endereço de `CORS_ORIGIN`) |

## Como configurar e testar (modo de teste)

1. Crie uma conta no Stripe com país **Brasil** (necessário para Pix e boleto) e use o painel em **modo de teste**.
2. Em **Configurações → Formas de pagamento**, ative Pix, Cartões e Boleto. Algumas contas precisam pedir acesso ao Pix.
3. Em **Desenvolvedores → Chaves de API**, copie a chave publicável (`pk_test_...`) e a secreta (`sk_test_...`) para `STRIPE_PUBLISHABLE_KEY` e `STRIPE_SECRET_KEY`.
4. Webhook:
   - **API publicada:** em **Desenvolvedores → Webhooks**, adicione `https://<sua-api>.onrender.com/api/pagamentos/webhook` com os quatro eventos acima e copie o segredo para `STRIPE_WEBHOOK_SECRET`.
   - **API local:** use o Stripe CLI para encaminhar os eventos e use o segredo que ele mostra:
     ```bash
     stripe listen --forward-to localhost:3000/api/pagamentos/webhook
     ```
5. Faça uma consulta de paciente **Particular** virar `Realizada` e pague pelo site.

### Cartões de teste do Stripe

Use qualquer data de validade futura, qualquer CVC e qualquer nome.

| Número | Resultado |
|---|---|
| `4242 4242 4242 4242` | Pagamento aprovado |
| `4000 0025 0000 3155` | Pede autenticação (3D Secure) |
| `4000 0000 0000 0002` | Recusado (genérico) |
| `4000 0000 0000 9995` | Recusado por saldo insuficiente |

No **Pix de teste**, o próprio Stripe mostra um botão para simular o pagamento. Com chaves de teste, nada é cobrado de verdade. Para cobrar de verdade, troque pelas chaves de produção (`pk_live_` e `sk_live_`) e cadastre o webhook de produção.

## Testes automáticos

O teste "cobra pelo Stripe dentro do site e confirma pelo webhook" troca o cliente do Stripe por um simulado (`stripeService.usarClienteDeTeste`), então nenhuma chamada sai para a internet. Ele cobre: sessão reaproveitada, Pix pendente, Pix compensado via webhook, webhook repetido sem duplicar e assinatura falsa recusada. Veja [Testes](Testes).
