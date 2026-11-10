# E-mails e Notificações

A API avisa as pessoas de dois jeitos:

- **Notificações no portal:** documentos na coleção `notificacoes`, lidos pelo site em `GET /api/notificacoes`.
- **E-mails:** enviados pelo Brevo ou por SMTP, só para o **paciente** (e o código de redefinição de senha para qualquer perfil).

Falhas nos dois nunca derrubam a ação principal: a consulta continua marcada, cancelada etc., e o erro vai para o console.

## Notificações no portal

### Campos

| Campo | Para que serve |
|---|---|
| `titulo`, `texto` | Conteúdo do aviso |
| `publico` | Perfis que veem (`paciente`, `recepcionista`, `profissional`, `administrador`) |
| `paciente` | Se preenchido, **só esse paciente** vê (entre os pacientes) |
| `profissional` | Se preenchido, **só esse médico** vê (entre os médicos) |
| `consulta` | Consulta ligada ao aviso |
| `acao` | O que o site deve oferecer junto do aviso (tabela abaixo) |
| `fila` | Entrada da lista de espera ligada (para `acao: "fila"`) |
| `lidaPor` | Ids de quem leu. Na resposta vira `lida: true/false` |

### Quem vê o quê

O filtro (`Notificacao.filtroPara`) é:

- o perfil do usuário precisa estar em `publico`;
- paciente: `paciente` vazio **ou** igual a ele;
- profissional: `profissional` vazio **ou** igual a ele;
- recepcionista: só o filtro do perfil;
- administrador: vê os avisos do próprio perfil **e** os da recepção (desde a v1.14.0), porque tem os mesmos poderes sobre a agenda.

`GET /api/notificacoes` traz no máximo as **50** mais recentes. `?naoLidas=true` traz só as não lidas.

### Ações

| `acao` | Quando | O que o site oferece |
|---|---|---|
| `""` | Aviso comum | Só leitura |
| `pagamento` | Cobrança disponível ou lembrete de pagamento | Pagar a consulta |
| `documento` | Atestado ou receita enviados pelo médico | Ver o documento |
| `remarcar` | O paciente faltou | Agendar outro horário |
| `fila` | O horário da lista de espera vagou | Aceitar ou recusar a vaga |

### Avisos criados pela API

| Título | Público | Quando | Ação |
|---|---|---|---|
| Informações da consulta | recepção, médico da consulta, paciente | Consulta agendada | |
| Confirme sua consulta | paciente | Pedido de confirmação | |
| Pedidos de confirmação enviados | recepção | Pedido em lote com envios | |
| Consulta confirmada | paciente, recepção, médico | Paciente confirmou | |
| Consulta remarcada | recepção, médico, paciente | Remarcação | |
| Horário liberado | recepção, administração | Cancelamento | |
| Consulta cancelada | paciente | Cancelamento feito pela clínica (recepção ou administração) | `remarcar` |
| Pagamento não concluído | paciente | Pix ou boleto venceu sem pagamento | `pagamento` |
| Sentimos sua falta | paciente | "Não compareceu" | `remarcar` |
| Consultas encerradas | recepção | Encerramento automático | |
| Sua consulta é hoje / Sua consulta está chegando | paciente | Aviso do dia | |
| Pagamento da consulta disponível | paciente | Cobrança criada | `pagamento` |
| Lembrete de pagamento | paciente | Lembrete da recepção | `pagamento` |
| Pagamento recebido | recepção, administração | Pagamento confirmado | |
| Pagamento confirmado | paciente | Pagamento confirmado (com comprovante) | |
| Agenda bloqueada | recepção, administração, médico do bloqueio | Bloqueio criado | |
| Entrada na lista de espera | recepção | Alguém entrou na fila | |
| O horário que você esperava vagou | paciente | Oferta da fila | `fila` |
| Horário da lista de espera aceito | recepção | Oferta aceita | |
| Prazo do horário da lista de espera terminou | paciente | Oferta vencida | |

### Avisos manuais e documentos

`POST /api/notificacoes` (equipe e médico):

- a **equipe** envia para qualquer público, inclusive todos os pacientes, ou para um paciente específico;
- o **médico** envia para a equipe, ou para **um paciente que ele atendeu ou vai atender** (com consulta registrada com ele);
- com `paciente` escolhido, o `publico` precisa ser exatamente `["paciente"]`;
- `acao: "documento"` só vale com paciente escolhido (é como o médico manda atestado ou receita).

```json
{ "titulo": "Receita", "texto": "Dipirona 500 mg, de 6 em 6 horas, por 3 dias.", "publico": ["paciente"], "paciente": "<id>", "acao": "documento" }
```

## E-mails

### Como o envio é escolhido

`src/services/emailService.js`:

```mermaid
flowchart TD
    A[enviarEmail] --> B{BREVO_API_KEY e<br/>EMAIL_REMETENTE?}
    B -- sim --> C[API do Brevo por HTTPS]
    B -- não --> D{SMTP_HOST, SMTP_USER<br/>e SMTP_PASS?}
    D -- sim --> E[SMTP com Nodemailer]
    D -- não --> F[não envia: retorna false]
```

| | Brevo | SMTP |
|---|---|---|
| Variáveis | `BREVO_API_KEY`, `EMAIL_REMETENTE`, `EMAIL_NOME` (opcional) | `SMTP_HOST`, `SMTP_PORT` (padrão 587), `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` (opcional) |
| Como envia | `POST https://api.brevo.com/v3/smtp/email` | Servidor SMTP (porta 465 usa conexão segura direta) |
| Quando usar | No **Render grátis**, que bloqueia SMTP | No computador (ex.: Gmail com senha de app) |
| Tempo limite | 10 s | 10 s para conectar, 15 s de socket |
| Prioridade | **Maior**: se estiver configurado, o SMTP é ignorado | |

Sem nenhum dos dois, nada é enviado. No caso da redefinição de senha, o código volta na resposta (`codigoTeste`) e aparece no console.

### Modelo visual

`src/services/emailModeloService.js` monta cada e-mail em duas versões: **HTML** (tabelas e estilos em linha, como Gmail e Outlook exigem) e **texto puro**.

O HTML tem:

1. **Cabeçalho:** a logo e o nome da clínica. A logo vem de `<site>/email/logo.png` (o arquivo está na interface web, em `public/email/logo.png`).
2. **Cartão:** título, "Olá, `<nome>`!", a mensagem principal.
3. **Destaque** (opcional): por exemplo, o código de 6 dígitos.
4. **Quadro de detalhes** (opcional): código, especialidade, profissional, data com dia da semana, horário, local; e linhas extras como o valor.
5. **Botão** (opcional): leva ao site. Padrão "Abrir o portal do paciente" em `/paciente`.
6. **Observação** em letra menor.
7. **Rodapé:** "Equipe `<clínica>`", telefone e e-mail da clínica e o aviso de e-mail automático.

O `<site>` é `FRONTEND_URL` ou, se vazio, o primeiro endereço de `CORS_ORIGIN`. **Sem nenhum dos dois, o e-mail sai sem logo e sem botão.** Nome, telefone e e-mail da clínica vêm das [configurações](Referencia-da-API#configurações-configuracoes). Todo texto é escapado contra HTML.

### Assunto

E-mails de consulta usam o assunto `<assunto> · consulta #<código>` (ex.: "Consulta marcada · consulta #1054"). Os demais usam o assunto puro.

### Todos os e-mails enviados

| Assunto | Quando | Conteúdo resumido | Botão |
|---|---|---|---|
| Código para redefinir sua senha | `POST /auth/recuperar-senha` | Código de 6 dígitos em destaque, válido por 15 min | |
| Consulta marcada | Consulta agendada (inclusive alternativa da fila) | Ainda não está confirmada; a recepção vai pedir a confirmação | Abrir o portal do paciente |
| Confirme sua consulta | Pedido de confirmação | A consulta só fica confirmada depois da resposta | Confirmar presença |
| Presença confirmada | Paciente confirmou | Esperamos você; se não puder ir, cancele pelo portal | Abrir o portal do paciente |
| Sua consulta é hoje / Sua consulta está chegando | Aviso do dia | Chegue 15 min antes, leve documento com foto; se não confirmou, confirme | Ver minha consulta |
| Consulta remarcada | Remarcação | Data anterior; a recepção vai pedir a confirmação da nova data | Abrir o portal do paciente |
| Consulta cancelada | Cancelamento | O horário foi liberado | Agendar novo horário (`/paciente/agendar`) |
| Vamos agendar um novo horário? | "Não compareceu" | Convite para escolher novo dia | Agendar novo horário (`/paciente/agendar`) |
| Pagamento da consulta disponível | Cobrança do particular criada | Valor; pague com Pix ou cartão pelo portal | Pagar consulta |
| Lembrete de pagamento | Lembrete da recepção | O pagamento ainda está pendente | Pagar consulta |
| O horário que você esperava vagou | Oferta da lista de espera | Horário reservado até `<hora>`; se aceitar, a alternativa muda | Ficar com este horário |
| Você ficou com o horário da lista de espera | Oferta aceita (com alternativa) | A consulta mudou; o horário alternativo foi liberado | Ver minha consulta |

Não há e-mail para o pagamento confirmado (só a notificação no portal) nem para a equipe.

## Aviso do dia

O "aviso do dia" é um lembrete automático antes da consulta (`enviarAvisosDoDia`, em `src/services/cicloConsultaService.js`):

- A antecedência é `antecedenciaLembreteHoras` das configurações (padrão **24 horas**, mínimo 1). Mude com `PUT /api/configuracoes`.
- Vale para consultas abertas (`Agendada`, `Confirmada`, `Remarcada`).
- É enviado quando o relógio entra no prazo (horário da consulta menos a antecedência) e antes de a consulta começar.
- **Uma vez** por data marcada (`avisoDoDiaEm`). Remarcar ou trocar pela fila zera esse campo.
- Consulta **criada já dentro do prazo** não recebe (o e-mail "Consulta marcada" acabou de chegar).
- Título "Sua consulta é hoje" quando é no mesmo dia; senão "Sua consulta está chegando".
- O aviso **não** substitui o pedido de confirmação: ele só lembra; quem pede a confirmação é a recepção.

Roda de minuto em minuto. Veja [Rotinas Automáticas](Rotinas-Automaticas).
