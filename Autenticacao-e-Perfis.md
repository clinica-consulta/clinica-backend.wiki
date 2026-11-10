# Autenticação e Perfis

## Como o login funciona

A API usa **JSON Web Token (JWT)**. Não há sessão guardada no servidor.

1. O cliente envia e-mail e senha para `POST /api/auth/login`.
2. A API confere a senha com **bcrypt** (a senha nunca é guardada em texto puro).
3. A API devolve um `token` assinado com `JWT_SECRET`. Dentro dele vão o `id` do usuário e o `tipo` (perfil).
4. O cliente manda o token em toda chamada protegida:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

5. O token vale pelo tempo de `JWT_EXPIRES_IN` (padrão **8 horas**). Depois disso, é preciso entrar de novo.

A cada requisição, o middleware `autenticar` (`src/middlewares/auth.js`) também busca o usuário no banco. Assim, se o acesso for desativado, o token deixa de funcionar na hora (**403** "Seu acesso está desativado").

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"paciente@demo.com","senha":"123456"}'
```

```json
{
  "token": "eyJ...",
  "usuario": {
    "id": "6650...",
    "nome": "Marina Costa",
    "email": "paciente@demo.com",
    "tipo": "paciente",
    "status": "Ativo",
    "telefone": "(11) 99842-1034",
    "paciente": "6650...",
    "profissional": null
  }
}
```

O e-mail é sempre comparado em minúsculas e sem espaços nas pontas.

## Cadastro público do paciente

`POST /api/auth/cadastro` é a única forma de alguém criar a própria conta. Ela sempre cria um **paciente**:

1. Confere a senha (mínimo 6 caracteres).
2. Recusa se já houver **usuário** com o e-mail (**409** "Já existe uma conta com este e-mail").
3. Cria a ficha `Paciente`: valida o CPF (dígitos verificadores), grava no formato `000.000.000-00`, exige e-mail válido e, se o convênio não for Particular, a carteirinha completa (número, validade e plano).
4. Cria o `Usuario` com perfil `paciente`, ligado à ficha. Se isso falhar, a ficha é apagada.
5. Devolve o token, como no login (**201**).

Recepcionistas, profissionais e administradores **não** se cadastram sozinhos: a equipe cria esses acessos (veja abaixo).

## Senha padrão

Quem é cadastrado pela equipe recebe a senha `SENHA_PADRAO` (padrão `123456`):

- paciente criado em `POST /api/pacientes`;
- médico criado em `POST /api/profissionais`;
- membro da equipe criado em `POST /api/usuarios` sem o campo `senha`.

Cada pessoa troca a própria senha depois, em `PATCH /api/auth/senha` (pede a senha atual).

## Redefinição de senha por código

Para quem esqueceu a senha. São dois passos.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant A as API
    participant E as E-mail
    U->>A: POST /auth/recuperar-senha { email, cpf* }
    A->>A: confere conta, status e (paciente) CPF
    A->>A: gera código de 6 dígitos, guarda o hash, validade 15 min
    alt e-mail configurado
        A->>E: "Código para redefinir sua senha"
        A-->>U: "Enviamos um código para ..."
    else sem e-mail configurado
        A-->>U: mensagem + codigoTeste (e no console da API)
    end
    U->>A: POST /auth/redefinir-senha { email, codigo, novaSenha }
    A->>A: confere hash e validade (máx. 5 erros)
    A-->>U: "Senha redefinida com sucesso"
```

\* O CPF só é pedido quando a conta é de **paciente**. A equipe não tem CPF no sistema.

Detalhes de segurança (`src/controllers/authController.js`):

- O código tem 6 dígitos, gerado com `crypto.randomInt`.
- No banco fica só o **hash SHA-256** do código (`tokenRedefinicao`), nunca o código.
- Validade: **15 minutos** (`tokenRedefinicaoExpira`).
- Cada pedido novo gera um código novo e zera as tentativas.
- Depois de **5 códigos errados**, o código é descartado e é preciso pedir outro.
- Ao redefinir, o código é apagado (uso único).
- Conta inativa não pode pedir código (**403** "Este acesso está desativado. Fale com a clínica.").

## Perfis

Existem quatro perfis (`Usuario.tipo`):

| Perfil | Quem é | Como é criado |
|---|---|---|
| `paciente` | Pessoa atendida | Cadastro público, recepção (`POST /pacientes`) ou seed |
| `recepcionista` | Atendimento da clínica | Administrador (`POST /usuarios`) ou setup |
| `profissional` | Médico | Equipe (`POST /profissionais`) ou setup |
| `administrador` | Gestão da clínica | Setup ou outro administrador (`POST /usuarios` com `tipo: "administrador"`) |

No código, "equipe" (`EQUIPE`) significa `recepcionista` + `administrador`.

Paciente e profissional têm uma **ficha** além do login (`Usuario.paciente` ou `Usuario.profissional`). As duas ficam sincronizadas: editar a ficha atualiza nome, e-mail, telefone e status do login; editar o próprio perfil em `PUT /auth/me` atualiza nome e telefone da ficha.

O status `Pendente` existe no modelo, mas não bloqueia o login. Só `Inativo` bloqueia.

## O que cada perfil pode fazer

✔ = pode · **próprio** = só nos próprios registros · — = não pode

### Conta

| Ação | Paciente | Recepção | Profissional | Administrador |
|---|---|---|---|---|
| Ver e editar o próprio perfil (nome, telefone), trocar senha | ✔ | ✔ | ✔ | ✔ |
| Gerenciar a equipe interna (`/usuarios`) | — | — | — | ✔ |

### Cadastros

| Ação | Paciente | Recepção | Profissional | Administrador |
|---|---|---|---|---|
| Listar e ver pacientes | **próprio** | ✔ | ✔ | ✔ |
| Cadastrar paciente | — | ✔ | — | ✔ |
| Editar paciente | **próprio** (sem mudar status) | ✔ | — | ✔ |
| Ativar/desativar e excluir paciente | — | ✔ | — | ✔ |
| Listar e ver médicos | ✔ | ✔ | ✔ | ✔ |
| Cadastrar médico, ativar/desativar, mudar expediente | — | ✔ | — | ✔ |
| Editar médico | — | ✔ | **próprio** (nome, telefone, e-mail) | ✔ |
| Excluir médico | — | — | — | ✔ |
| Criar, editar e desativar especialidades e convênios | — | — | — | ✔ |
| Ver especialidades e convênios | ✔ (público) | ✔ | ✔ | ✔ |
| Ver configurações da clínica | ✔ | ✔ | ✔ | ✔ |
| Alterar configurações da clínica | — | ✔ | — | ✔ |

### Agenda e consultas

| Ação | Paciente | Recepção | Profissional | Administrador |
|---|---|---|---|---|
| Ver consultas | **próprio** | ✔ | **próprio** | ✔ |
| Ver horários livres, ocupados e elegibilidade | ✔ | ✔ | ✔ | ✔ |
| Ver bloqueios | ✔ | ✔ | ✔ | ✔ |
| Criar e remover bloqueios | — | ✔ | — | ✔ |
| Agendar | para si | para qualquer paciente | — | para qualquer paciente |
| Enviar pedido de confirmação (individual ou em lote) | — | ✔ | — | ✔ |
| Confirmar presença | **próprio** (após o pedido) | — | — | — |
| Cancelar (antes do horário) | **próprio** | ✔ | — | ✔ |
| Remarcar (antes do horário) | **próprio** | ✔ | — | ✔ |
| Registrar "Realizada" / "Não compareceu" | — | a qualquer momento, e corrigir | **próprio**, do horário até 1 h depois | a qualquer momento, e corrigir |

### Pagamentos, fila e avisos

| Ação | Paciente | Recepção | Profissional | Administrador |
|---|---|---|---|---|
| Pagar on-line (Stripe) / verificar | **próprio** | ✔ | — | ✔ |
| Registrar pagamento manual | só sem Stripe (simulado) | ✔ (balcão) | — | ✔ (balcão) |
| Lembrar pagamento pendente | — | ✔ | — | ✔ |
| Lista de espera: ver, entrar, aceitar, sair | **próprio** | ✔ (qualquer paciente) | — | ✔ (qualquer paciente) |
| Ver e marcar notificações como lidas | ✔ | ✔ | ✔ | ✔ |
| Enviar aviso | — | ✔ (qualquer público) | à equipe, ou atestado/receita a um paciente que atendeu ou vai atender | ✔ (qualquer público) |
| Ver relatórios (`/relatorios/resumo`) | — | ✔ | — | ✔ |

Quando um paciente ou profissional tenta abrir um registro que não é dele, a API responde **404** (consulta, fila) ou **403** (ficha de paciente, edição de médico). A ideia é não revelar dados de outras pessoas.
