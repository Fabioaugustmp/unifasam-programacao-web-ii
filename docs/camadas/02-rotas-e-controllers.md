# Camada 2: Rotas, controllers e validação (HTTP)

## O que esta camada faz

É a porta de entrada do backend. Ela recebe a requisição HTTP, confere se os dados estão no formato certo, chama a camada de regras de negócio e devolve a resposta com o status HTTP correto.

Esta camada **fala HTTP**: conhece método, URL, cabeçalhos, corpo JSON e códigos de status. Ela não deveria conhecer o banco de dados nem as regras do negócio.

## Onde está no projeto

| Arquivo | Papel |
|---|---|
| [`backend/src/app.js`](../../backend/src/app.js) | Configura o Express: CORS, leitura de JSON, rotas e tratamento de erros |
| [`backend/src/routes/index.js`](../../backend/src/routes/index.js) | Rotas gerais: `/api/health`, `/api/docs` e o prefixo `/api/tasks` |
| [`backend/src/routes/task.routes.js`](../../backend/src/routes/task.routes.js) | Associa cada método e URL de tarefas a um controller |
| [`backend/src/controllers/task.controller.js`](../../backend/src/controllers/task.controller.js) | Lê a requisição, valida, chama o service e escreve a resposta |
| [`backend/src/schemas/task.schema.js`](../../backend/src/schemas/task.schema.js) | Regras de validação com Zod |
| [`backend/src/middlewares/error-handler.js`](../../backend/src/middlewares/error-handler.js) | Transforma qualquer erro em resposta JSON padronizada |
| [`backend/src/middlewares/not-found.js`](../../backend/src/middlewares/not-found.js) | Responde 404 para rotas que não existem |
| [`backend/src/errors/app-error.js`](../../backend/src/errors/app-error.js) | Classe de erro previsto, com status e código |
| [`backend/src/docs/openapi.js`](../../backend/src/docs/openapi.js) | Documentação da API, exibida em `/api/docs` |

## Como funciona uma requisição

Exemplo: `PATCH /api/tasks/3` com `{ "status": "Concluído" }`.

1. O Express encontra a rota em `task.routes.js` e chama `updateTask` do controller.
2. O controller valida o `id` da URL com `taskParamsSchema` e o corpo com `updateTaskSchema`.
3. Se a validação falhar, o Zod lança um erro. O controller **não trata**: o erro sobe até o `error-handler`, que responde 400.
4. Se a validação passar, o controller chama `taskService.updateTask(id, changes)`.
5. O controller recebe o resultado e responde com `res.json(...)`.

O Express 5 entende funções `async`: um erro lançado dentro delas chega ao `error-handler` automaticamente.

## Conceitos que você precisa dominar

- **Método HTTP:** `GET` lê, `POST` cria, `PATCH` altera parte de um recurso, `DELETE` remove.
- **Código de status:** 200 (ok), 201 (criado), 204 (sem conteúdo), 400 (dados inválidos), 404 (não existe), 500 (erro do servidor), 503 (serviço indisponível).
- **Validação na entrada:** o dado vindo do cliente nunca é confiável. Validar aqui protege as camadas de dentro.
- **Schema strict:** `z.strictObject` rejeita campos que não estão na lista. Por isso `id`, `createdAt` e `updatedAt` não podem ser enviados pelo cliente.
- **Middleware:** função que roda no meio do caminho da requisição. O `error-handler` é um middleware que só roda quando algo deu errado.

## Estado atual

Todos os endpoints de tarefas existem e estão documentados no Swagger:

| Método | Rota | Função do controller |
|---|---|---|
| GET | `/api/health` | Responde `{ status: "UP" }` (fica em `routes/index.js`) |
| GET | `/api/tasks` | `listTasks` |
| GET | `/api/tasks/:id` | `getTaskById` |
| POST | `/api/tasks` | `createTask` (responde 201) |
| PATCH | `/api/tasks/:id` | `updateTask` |
| DELETE | `/api/tasks/:id` | `deleteTask` (responde 204) |

## O que falta nesta camada

- **Autenticação:** nenhuma rota exige login ainda. Quando a camada 6 existir, ela entra aqui como um middleware aplicado às rotas protegidas.
- **Rotas de usuários e de login:** ainda não existem (camadas 6 e 7).
- **Limite de tamanho e de frequência:** uma API pública precisa limitar corpo e número de requisições. Isso entra na unidade de segurança.

## Como adicionar uma rota nova (passo a passo)

Exemplo: `GET /api/tasks/:id/history`.

1. Crie o schema de validação em `schemas/` (se houver entrada nova).
2. Crie a função no controller, com validação e chamada ao service.
3. Registre a rota em `routes/task.routes.js`.
4. Atualize `docs/openapi.js` com a nova rota.
5. Teste com `curl` ou pelo Swagger.

## Erros comuns

- **Colocar SQL ou regra de negócio no controller.** O controller deve só traduzir HTTP. Regras vão para o service.
- **Tratar erro com `try/catch` em todo controller.** Não precisa: o Express encaminha o erro para o `error-handler`.
- **Retornar o erro bruto do banco.** Isso expõe detalhes internos. Quem traduz para mensagem segura é o `error-handler`.
- **Esquecer de documentar a rota no Swagger.** A documentação deixa de ser verdadeira.

## Ligação com as outras camadas

- Recebe requisições da camada **1 (frontend)**.
- Chama a camada **3 (services)** com dados já validados.
- Devolve erros padronizados, sempre no formato `{ "error": { code, message, details? } }`.
