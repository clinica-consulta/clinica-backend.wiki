# Rotinas Automáticas

Algumas coisas acontecem sem ninguém chamar a API. Elas rodam **de minuto em minuto** enquanto o servidor está no ar.

## Onde é iniciado

`src/server.js`, depois de conectar no banco:

```js
await conectarBanco();
iniciarEncerramentoAutomatico();
app.listen(PORT, ...);
```

`iniciarEncerramentoAutomatico()` está em `src/services/cicloConsultaService.js`. Ela roda tudo **uma vez na hora** e depois a cada **60 segundos** (`setInterval`):

```mermaid
flowchart LR
    T((a cada 1 min)) --> A[encerrarVencidas]
    A --> B[enviarAvisosDoDia]
    B --> C[rotinaDaFila]
    C --> T
```

As três rodam em sequência. Se uma falhar, o erro aparece no console ("Falha nas rotinas automáticas das consultas: ...") e a próxima volta tenta de novo.

Os testes não sobem o `server.js`, então essas rotinas não rodam sozinhas durante o `npm test`: os testes chamam as funções diretamente.

## 1. Encerramento das consultas vencidas

`encerrarVencidas()`

- Procura consultas abertas (`Agendada`, `Confirmada`, `Remarcada`) cujo horário passou há **mais de 1 hora**.
- `Confirmada` vira `Realizada` (e gera a cobrança do particular, com aviso).
- `Agendada` e `Remarcada` viram `Não compareceu` (com aviso "Sentimos sua falta" e e-mail para reagendar).
- Registra no histórico e avisa a recepção ("Consultas encerradas").
- A atualização só acontece se o status ainda for o mesmo de antes. Assim, mesmo rodando ao mesmo tempo em dois lugares, cada consulta é encerrada uma única vez.

Também é chamada **antes de cada `GET /api/consultas`**, para a lista já vir atualizada.

Detalhes no [Ciclo de Vida da Consulta](Ciclo-de-Vida-da-Consulta#encerramento-automático).

## 2. Aviso do dia

`enviarAvisosDoDia()`

- Lê `antecedenciaLembreteHoras` (padrão 24).
- Para consultas abertas ainda sem aviso, de hoje até alguns dias à frente, verifica se o relógio já entrou no prazo e se a consulta ainda não começou.
- Marca `avisoDoDiaEm` (uma vez só) e envia a notificação e o e-mail, exceto se a consulta foi criada já dentro do prazo.

Detalhes em [E-mails e Notificações](E-mails-e-Notificacoes#aviso-do-dia).

## 3. Rotina da lista de espera

`rotinaDaFila()` (em `src/services/filaEsperaService.js`)

1. Ofertas vencidas: apaga a entrada, avisa o paciente e oferece ao próximo.
2. Entradas de horários que já passaram: apaga.
3. Horários com lista ativa: tenta oferecer a vaga, se o horário estiver livre.

Detalhes em [Lista de Espera](Lista-de-Espera#expiração-e-rotina-automática).

## Fuso horário

Todas as comparações usam a data e a hora no fuso `TZ_CLINICA` (padrão `America/Sao_Paulo`), não o fuso do servidor. Isso importa no Render, cujo relógio está em UTC.

## E quando a API está dormindo?

No plano grátis do Render, a API desliga depois de um tempo sem acesso. Enquanto ela está desligada, **nada roda**. Quando ela acorda:

- o encerramento pega todas as consultas vencidas de uma vez;
- as ofertas vencidas da fila passam para o próximo;
- o aviso do dia só sai para consultas que **ainda não começaram** (se o prazo inteiro passou com a API desligada, o aviso daquela consulta não é enviado).

Veja [Implantação](Implantacao).
