# Testes

Os testes são de **integração**: sobem a aplicação Express inteira (`src/app.js`) e fazem requisições HTTP de verdade com o **Supertest**, sobre um banco MongoDB real. O executor é o **`node:test`**, nativo do Node (sem Jest nem Mocha).

Arquivo único: `tests/api.test.js`.

## Como rodar

Precisa do MongoDB rodando (o mesmo do desenvolvimento serve).

```bash
npm test
```

O script é `node --test --test-concurrency=1`: os arquivos rodam um de cada vez, porque compartilham o mesmo banco.

## Banco de teste separado

- Padrão: `mongodb://127.0.0.1:27017/gestao-consultas-teste`.
- Para trocar, defina `MONGODB_URI_TESTE`.
- No início (`before`), o banco é **apagado e recriado** com os dados de demonstração (`popularBanco()` de `src/seed/popular.js`).
- No fim (`after`), o banco de teste é **apagado**.

Seu banco de desenvolvimento (`clinica-senai`) não é tocado.

## O que é simulado

- **E-mail:** os testes não carregam o `.env`, então não há Brevo nem SMTP configurado e nenhum e-mail é enviado. Por isso o código de redefinição volta em `codigoTeste`.
- **Stripe:** o teste de pagamento troca o cliente do Stripe por um falso (`stripeService.usarClienteDeTeste`). Nenhuma chamada sai para a internet. As assinaturas do webhook são geradas com o utilitário do próprio SDK do Stripe.
- **Variáveis:** `JWT_SECRET` (se não existir) e `SENHA_PADRAO=123456` são definidas pelo próprio teste.
- **Rotinas automáticas:** o `server.js` não é usado, então o relógio de 1 minuto não roda; os testes chamam as funções (`enviarAvisosDoDia`, encerramento via `GET /consultas`) quando precisam.

Antes de tudo, os testes entram com os quatro logins de demonstração (`recepcao@demo.com`, `paciente@demo.com`, `profissional@demo.com`, `admin@demo.com`, senha `123456`).

Para não esbarrar nos dados de demonstração, os agendamentos usam a **próxima segunda-feira daqui a pelo menos 7 dias**. Para testar o momento de atendimento, a consulta é movida para "agora" direto no banco.

## Grupos de testes

### autenticação

| Teste | O que verifica |
|---|---|
| recusa senha errada | Login com senha errada dá 401 |
| bloqueia rotas sem token | Rota protegida sem token dá 401 |
| retorna o usuário logado sem a senha | `GET /auth/me` não traz `senha` |
| cadastra um novo paciente e já entra | `POST /auth/cadastro` devolve token |
| recusa CPF inválido no cadastro | CPF com dígitos errados dá 400 |
| redefine a senha com o código enviado ao e-mail | E-mail inexistente (404), CPF errado (400), código (`codigoTeste`), código errado (400), código certo e login com a nova senha |
| não deixa cadastrar o mesmo e-mail duas vezes | 409 |

### permissões por perfil

| Teste | O que verifica |
|---|---|
| paciente vê só as próprias consultas | Todas as consultas listadas são dele |
| paciente vê só a própria fila de espera e não cria especialidade | Fila só dele; `POST /especialidades` dá 403 |
| recepção não gerencia usuários internos | `GET /usuarios` dá 403 para a recepção |

### agendamento

| Teste | O que verifica |
|---|---|
| lista horários livres de 30 em 30 minutos | Expediente 08:00 a 17:00 gera de 08:00 a 16:30 (17:00 fica fora) |
| paciente agenda para si e o horário sai da lista | Canal `Paciente`, status `Agendada`, especialidade do médico; horário some dos livres |
| recusa horário já ocupado | 409 |
| bloqueia convênio sem cobertura | 422 "... não cobre Cardiologia" |
| paciente só confirma depois do pedido da recepção | Confirmação sem pedido dá 409 |
| paciente confirma e recebe o aviso | Confirmação e notificação |
| só o paciente confirma, e uma única vez | Recepção tentando confirmar dá 403; segunda confirmação dá 409 |
| paciente não pode marcar como realizada | 403 |
| recepção remarca e o histórico registra | Status `Remarcada` e histórico |
| bloqueio de agenda remove os horários do período | Bloqueio 14:00 a 16:00 tira 14:30 e mantém 16:00 |
| cancelamento libera o horário | Horário volta aos livres |
| cobra só paciente particular, depois que a consulta é realizada | Sem cobrança ao agendar; médico antes do horário dá 409; Realizada gera `Pendente`; Realizada de novo dá 409; pagamento no balcão; segundo pagamento dá 409; convênio sem cobrança |
| cobra pelo Stripe dentro do site e confirma pelo webhook | Sessão reaproveitada, Pix pendente, Pix compensado via webhook, método "Pix", webhook repetido sem duplicar, assinatura falsa (400) |
| não oferece horários que já passaram | Data passada sem horários |
| só permite um lembrete por consulta | Segundo pedido dá 409 |
| envia lembretes pendentes uma única vez | Lote não repete envios |

### ciclo da consulta

| Teste | O que verifica |
|---|---|
| no horário de atendimento só registra o resultado | Confirmar (403), remarcar (409) e pedir confirmação (409) bloqueados; "Não compareceu" aceito com aviso `remarcar` |
| encerra sozinha 1 hora após o horário e trava a consulta | Confirmada vira Realizada com cobrança; sem resposta vira Não compareceu; cancelar e o médico alterar dão 409; lembrete de pagamento (um a cada 24 h; paciente não pode; sem cobrança dá 409); correção pela recepção cancela e recria a cobrança; consulta paga não deixa de ser realizada |
| a recepção registra o resultado antes do horário | Equipe registra "Não compareceu" antes da hora |
| pedido de confirmação avisa o paciente | Status continua `Agendada`; notificação "Confirme sua consulta" |

### horários ocupados

| Teste | O que verifica |
|---|---|
| o paciente vê os horários tomados por outros pacientes, sem dados deles | Só `id`, `profissional`, `data`, `hora`, `fila`; sem login dá 401 |

### exclusão de paciente

| Teste | O que verifica |
|---|---|
| exclui cadastro, login e consultas, e libera o CPF e o e-mail | Paciente não exclui (403); equipe exclui (204); login some; recadastro funciona |
| exclui paciente mesmo com consulta paga | 204 e nenhuma consulta dele sobra |

### lista de espera por horário

| Teste | O que verifica |
|---|---|
| entra na fila de um horário ocupado, com horário alternativo, até 5 pessoas | Sem alternativa dá 422; 5 entradas com posição 1 a 5 e alternativa criada; a 6ª dá 409; `ocupados` mostra `fila: 5` |
| quando o horário vaga, o primeiro recebe a oferta e o horário fica reservado para ele | Cancelamento gera oferta e notificação `fila`; o horário some dos livres de outro paciente e o agendamento dele dá 409 |
| recusar passa a vaga para o próximo; aceitar troca a consulta alternativa | Recusa passa a oferta ao 2º; outro paciente aceitar dá 404; o aceite move a própria consulta alternativa e tira da lista |
| quem não está na vez não pode aceitar | Entrada `Aguardando` tentando aceitar dá 409 |

### aviso do dia da consulta

| Teste | O que verifica |
|---|---|
| avisa uma vez quando falta a antecedência configurada, e não avisa consulta criada dentro do prazo | Com antecedência de 48 h: um único aviso para a consulta antiga; nenhum para a recém-criada |

### convênio e carteirinha

| Teste | O que verifica |
|---|---|
| exige a carteirinha completa para quem tem convênio | Sem carteirinha dá 400 com detalhe sobre a carteirinha; particular é aceito |
| carteirinha vencida bloqueia o agendamento | Elegibilidade `ok: false` ("venceu"); após atualizar a validade, `ok: true` |

### cadastros da administração

| Teste | O que verifica |
|---|---|
| cria profissional com acesso e senha padrão | Login do médico com `123456` |
| recepção também cadastra médicos | Recepção pode `POST /profissionais` |
| administrador exclui médico sem consultas e o acesso dele some | Recepção dá 403; administrador dá 204; login dá 401 |
| exclui médico com consultas, junto com as consultas | Recepção dá 403; administrador exclui e a consulta some |
| desativar paciente bloqueia o login dele | Login dá 403 |
| renomear especialidade atualiza os profissionais | Nome novo nos médicos |
| atualiza as configurações da clínica | `PUT /configuracoes` |

### perfil do usuário logado

| Teste | O que verifica |
|---|---|
| atualiza o próprio nome e troca a senha | `PUT /auth/me`; senha atual errada dá 401; troca e login com a nova |

### atualizações de dados do setup

| Teste | O que verifica |
|---|---|
| completa 2 médicos por especialidade uma única vez | As 2 atualizações rodam; convênios e 12 especialidades existem; cada especialidade ativa tem 2+ médicos; login de um médico do catálogo; médico excluído não volta numa segunda execução |

### documentos do médico

| Teste | O que verifica |
|---|---|
| envia atestado só para o paciente escolhido | Documento chega ao paciente com `acao: "documento"`; aviso do médico para todos os pacientes dá 400 |

## Dicas

- Se os testes falham logo no início com erro de conexão, o MongoDB não está rodando ou `MONGODB_URI_TESTE` está errada.
- Os testes dependem da ordem dentro do arquivo (alguns usam dados criados antes, como a consulta paga).
- Não aponte `MONGODB_URI_TESTE` para um banco com dados reais: ele é apagado.
