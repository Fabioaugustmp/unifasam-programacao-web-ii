# Camada 7: Gerenciamento de usuários

> **Status:** esta camada ainda não existe. Hoje o responsável por uma tarefa é só um texto livre. Este documento descreve o que deve ser construído, com propostas de decisão marcadas.

## O que esta camada faz

Cadastra, consulta, altera e remove as **pessoas que usam o FlowDesk**. Ela é a base para a autenticação (camada 6), que precisa de usuários para existir, e para as tarefas terem um responsável de verdade.

## Por que isso importa

Hoje, `assignee` é um texto livre: qualquer coisa pode ser digitada, inclusive "Marina" e "marina" como se fossem pessoas diferentes. Com usuários cadastrados:

- o responsável passa a ser uma pessoa real, sem duplicatas;
- renomear alguém não quebra as tarefas dessa pessoa;
- as permissões da camada 6 sabem de quem é cada tarefa.

## Modelo proposto da tabela `users`

| Coluna | Tipo | Regra |
|---|---|---|
| `id` | INT | Chave primária, automática |
| `name` | VARCHAR(100) | Obrigatório |
| `email` | VARCHAR(255) | Obrigatório, **único** |
| `password_hash` | VARCHAR(255) | Obrigatório. Nunca o texto da senha |
| `role` | ENUM('admin', 'membro') | Padrão `membro` |
| `created_at` | TIMESTAMP | Automático |
| `updated_at` | TIMESTAMP | Automático |

Mudança prevista na tabela `tasks`:

- trocar `assignee VARCHAR(100)` por `assignee_id INT NULL`, com chave estrangeira para `users(id)` e `ON DELETE SET NULL` (se a pessoa for removida, a tarefa fica sem responsável, em vez de sumir).

## Endpoints propostos

| Método | Rota | Descrição | Quem pode |
|---|---|---|---|
| GET | `/api/users` | Lista usuários | Administrador |
| GET | `/api/users/:id` | Consulta um usuário | Administrador ou o próprio usuário |
| PATCH | `/api/users/:id` | Altera nome ou papel | Administrador ou o próprio usuário (papel, só administrador) |
| DELETE | `/api/users/:id` | Remove um usuário | Administrador |

O cadastro de novos usuários acontece por `POST /api/auth/register` (camada 6). Não existe `POST /api/users` separado, para evitar duas formas de criar a mesma coisa.

## Camadas envolvidas

Mesmo padrão das tarefas, para reforçar o aprendizado:

1. **Schema Zod:** valida nome, e-mail (formato) e papel.
2. **Controller:** lê o id e chama o service.
3. **Service:** aplica as regras, por exemplo "não é possível remover o último administrador" e "e-mail já cadastrado".
4. **Repository (`user.repository.js`):** as consultas à tabela `users`.
5. **Banco:** a nova tabela, num arquivo de migration.

## Regras de negócio propostas

- E-mail é único. Tentar cadastrar um e-mail existente responde 409.
- Não é possível remover o último administrador: isso deixaria o sistema sem ninguém com poder de gestão.
- A resposta nunca inclui `password_hash`.
- Alterar o próprio papel para `membro` não é permitido ao próprio administrador, se for o último.

## Decisões que precisam de confirmação do professor

1. **Papéis:** só `admin` e `membro`, ou um modelo com times?
2. **Remoção:** excluir de fato, ou marcar como inativo? Marcar como inativo preserva o histórico das tarefas, e é o que a maioria dos sistemas faz. A proposta é ter a coluna `active` e não apagar.
3. **Primeiro administrador:** como ele é criado? Proposta: um script SQL ou um comando de linha, já que o cadastro público cria apenas `membro`.

## Ordem de implementação

1. Criar a tabela `users` como migration, sem mexer ainda nas tarefas.
2. Criar `user.repository.js` e testar com o banco.
3. Criar o service e o controller de usuários, com as rotas de consulta.
4. Trocar `assignee` por `assignee_id` em `tasks`, em uma migration separada, migrando os nomes existentes.
5. Adicionar o campo de responsável no frontend, com uma lista de usuários.

## Erros comuns

- **Retornar o hash da senha** em qualquer resposta, inclusive em listagens.
- **Apagar a tabela para recriar com a coluna nova.** Perde todos os dados. Use migration.
- **Deixar o e-mail sem índice único.** Duas contas com o mesmo e-mail é uma falha de integridade.
- **Validar o e-mail só no frontend.** O backend precisa validar também.

## Ligação com as outras camadas

- Os dados ficam na camada **5 (banco)**.
- As consultas ficam na camada **4 (repository)**.
- As regras ficam na camada **3 (service)**.
- As rotas e a validação ficam na camada **2**.
- A camada **6 (autenticação)** depende desta para existir.
