# Camada 4: Repositories (acesso aos dados)

## O que esta camada faz

É a **única parte do código que fala com o banco de dados**. Ela recebe pedidos simples do service ("busque a tarefa 3", "grave esta tarefa") e os traduz em SQL. Também traduz o resultado de volta para o formato que a API usa.

Se amanhã trocarmos o MySQL por outro banco, só esta camada muda. Essa é a principal vantagem de separar o acesso aos dados.

## Onde está no projeto

| Arquivo | Papel |
|---|---|
| [`backend/src/repositories/task.repository.js`](../../backend/src/repositories/task.repository.js) | Todas as consultas à tabela `tasks` |
| [`backend/src/config/database.js`](../../backend/src/config/database.js) | Pool de conexões usado pelo repository |

## As funções do repository

| Função | O que faz | Retorno |
|---|---|---|
| `findAll(filters)` | Lista tarefas, aplicando filtros opcionais | Array de tarefas |
| `findById(id)` | Busca uma tarefa pelo id | Tarefa ou `null` |
| `create(taskData)` | Insere uma tarefa e devolve a versão gravada | Tarefa criada |
| `update(id, changes)` | Altera só as colunas permitidas | Tarefa atualizada ou `null` |
| `remove(id)` | Exclui uma tarefa | `true` se excluiu, `false` se não existia |

## Três ideias que todo aluno precisa entender

### 1. Consulta parametrizada

Errado (vulnerável a injeção de SQL):

```js
// NUNCA faça isso
pool.execute(`SELECT * FROM tasks WHERE title = '${title}'`);
```

Se `title` for `x'; DROP TABLE tasks; --`, o banco executa o comando perigoso.

Certo:

```js
pool.execute('SELECT * FROM tasks WHERE title = ?', [title]);
```

O `?` é um espaço reservado. O valor viaja separado da consulta, e o driver garante que ele será tratado como dado, nunca como comando. No `findAll`, cada filtro vira uma condição com `?`, e a lista de valores é montada junto.

### 2. Lista branca de colunas

A função `update` só aceita campos que estão em `UPDATABLE_COLUMNS`. Qualquer outro campo é ignorado. Isso impede que o cliente altere `id`, `created_at` ou qualquer coluna que não deveria mudar, mesmo que tente enviá-la.

### 3. Tradução de nomes

O banco usa `snake_case` (`created_at`). A API usa `camelCase` (`createdAt`). A função `toTask` faz essa conversão e também transforma as datas em texto ISO. O restante do backend nunca vê as colunas do banco.

## Como funciona `update`, passo a passo

1. Recebe `id` e um objeto com as alterações, já validado pela camada 2.
2. Percorre apenas os campos da lista branca e monta `title = ?, status = ?`.
3. Executa `UPDATE tasks SET ..., updated_at = CURRENT_TIMESTAMP WHERE id = ?`.
4. Busca a tarefa de novo com `findById`, para devolver o que está gravado de fato. Se ela não existir, devolve `null`.

## Estado atual

- Todas as operações do CRUD de tarefas existem.
- As consultas foram verificadas com o driver substituído (checagem de SQL gerado).
- **Ainda não foram executadas contra um MySQL real.** Esta é a principal pendência da camada.

## O que falta nesta camada

- Um repository de **usuários** (`user.repository.js`), com o mesmo padrão, para a camada 7.
- Consultas de **permissão**, como "a tarefa 3 pertence a este usuário?", quando a camada 6 existir.
- Testes que rodem contra um MySQL de verdade, e não só contra o SQL gerado.

## Erros comuns

- **Concatenar valores em strings SQL.** Sempre use `?` e um array de valores.
- **Devolver linhas do banco direto para o service.** Traduza antes, com uma função como `toTask`.
- **Retornar `null` quando deveria lançar erro.** O repository informa "não encontrei". Quem decide que isso é um 404 é o service.
- **Esquecer que `LIKE` tem caracteres especiais.** Por isso `%` e `_` são escapados na busca.

## Ligação com as outras camadas

- Recebe pedidos da camada **3 (services)**.
- Executa consultas no pool, que é mantido pela camada **5 (banco)**.
- Devolve objetos simples, sem nenhum detalhe do banco para cima.
