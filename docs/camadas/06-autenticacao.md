# Camada 6: Autenticação

> **Status:** esta camada ainda não existe no projeto. Este documento descreve o que deve ser construído e traz propostas de decisão, marcadas como tal.

## O que esta camada faz

Responde a duas perguntas, em ordem:

1. **Autenticação:** quem é você? (verificar identidade, normalmente com e-mail e senha)
2. **Autorização:** o que você pode fazer? (permissões sobre cada ação)

A autenticação acontece uma vez, no login. Depois, cada requisição prova a identidade com um **token**, para que o servidor não precise pedir a senha de novo.

## Conceitos que você precisa dominar

- **Hash de senha:** a senha nunca é gravada como texto. O banco guarda um resumo irreversível (hash). No login, a senha digitada é processada da mesma forma e comparada com o resumo.
- **Sal (salt):** um valor aleatório somado à senha antes do hash. Duas pessoas com a mesma senha recebem resumos diferentes. Bibliotecas como `bcryptjs` fazem isso automaticamente.
- **Token JWT:** um texto assinado pelo servidor que diz quem é o usuário e até quando o token vale. Qualquer alteração no conteúdo invalida a assinatura.
- **Cabeçalho `Authorization: Bearer <token>`:** forma padrão de enviar o token em cada requisição.
- **401 x 403:** 401 significa "não sei quem você é" (sem token ou token inválido). 403 significa "sei quem você é, mas não pode fazer isso".

## Proposta de implementação

### Decisão 1: JWT ou sessão em cookie? (decisão do professor)

| | JWT no cabeçalho (recomendado) | Sessão em cookie `httpOnly` |
|---|---|---|
| Fácil de explicar | Sim | Um pouco mais |
| Funciona com o `fetch` do frontend | Sim, com o cabeçalho | Sim, com `credentials: 'include'` e CORS configurado |
| Logout | Mais trabalhoso: o token vale até expirar | Simples: apaga a sessão no servidor |
| Proteção contra roubo por JavaScript | Depende de onde o frontend guarda o token | Melhor: o JavaScript não lê o cookie |

Recomendação: JWT, por ser o mais direto para a turma. O frontend deve guardar o token **em memória** (variável do React), não no `localStorage`, para reduzir o risco de roubo por script. Desse jeito, ao recarregar a página o usuário faz login de novo, o que é aceitável nesta etapa.

### Endpoints propostos

| Método | Rota | Descrição | Exige login |
|---|---|---|---|
| POST | `/api/auth/register` | Cadastra um usuário | Não |
| POST | `/api/auth/login` | Recebe e-mail e senha, devolve o token | Não |
| GET | `/api/auth/me` | Devolve os dados de quem está logado | Sim |

### Fluxo de login

1. O frontend envia `{ email, password }` para `/api/auth/login`.
2. O service busca o usuário pelo e-mail (repository da camada 4).
3. O service compara a senha com o hash. Se não bater, responde 401 com a mesma mensagem usada para e-mail inexistente: **"E-mail ou senha inválidos"**. Assim ninguém descobre quais e-mails existem.
4. Se bater, o service gera um JWT com o `id` e o papel do usuário, válido por algumas horas.
5. O frontend guarda o token em memória e o envia em todas as requisições seguintes.

### Middleware de autenticação

Um middleware na camada 2 lê o cabeçalho `Authorization`, valida o token e coloca os dados do usuário em `req.user`. Se o token faltar ou for inválido, responde 401. Ele é aplicado às rotas protegidas:

```js
router.use(requireAuth); // todas as rotas abaixo exigem login
```

## Permissões (proposta, a confirmar)

| Ação | Quem pode |
|---|---|
| Ver tarefas | Qualquer usuário logado |
| Criar tarefa | Qualquer usuário logado |
| Alterar tarefa | Qualquer usuário logado (proposta) |
| Excluir tarefa | Autor da tarefa ou administrador |
| Gerenciar usuários | Administrador |

As regras de permissão ficam na camada 3 (services), não nas rotas.

## Itens de segurança que não podem ser esquecidos

- **Segredo do JWT** em variável de ambiente (`JWT_SECRET`), nunca no código. Em container, entra pelo `docker-compose`.
- **Senha nunca devolvida pela API.** O repository de usuários não deve retornar o hash.
- **Mensagens de erro genéricas** no login.
- **Expiração curta do token.** Um token roubado vale pouco tempo.

Esses itens se aprofundam na unidade de Segurança em JSON.

## Pacotes sugeridos

- `bcryptjs`: hash de senha em JavaScript puro, sem compilação nativa, o que facilita a instalação em containers.
- `jsonwebtoken`: criação e validação do JWT.

## Erros comuns

- **Guardar a senha em texto.** Nunca. Mesmo em testes.
- **Comparar senhas com `===` no hash.** O `bcrypt.compare` existe para isso.
- **Colocar o segredo do JWT no código ou no repositório.**
- **Confiar no `id` vindo do corpo da requisição.** Quem é você vem do token, não de um campo que o cliente pode alterar.

## Ligação com as outras camadas

- Usa a camada **7 (usuários)** para buscar e cadastrar pessoas.
- É aplicada na camada **2 (rotas)**, como middleware.
- As regras de permissão ficam na camada **3 (services)**.
