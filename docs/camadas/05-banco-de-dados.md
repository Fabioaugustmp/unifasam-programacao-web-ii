# Camada 5: Banco de dados (MySQL 8)

## O que esta camada faz

É onde os dados ficam **gravados de forma permanente**. Quando o servidor reinicia, as tarefas continuam lá. O banco garante a estrutura (quais colunas existem, quais tipos aceitam), a integridade (campos obrigatórios, valores permitidos) e a geração de identificadores.

## Onde está no projeto

| Arquivo | Papel |
|---|---|
| [`backend/database/schema.sql`](../../backend/database/schema.sql) | Cria o banco `flowdesk` e a tabela `tasks` |
| [`backend/database/seed.sql`](../../backend/database/seed.sql) | Insere 9 tarefas de exemplo. Executar uma vez |
| [`backend/src/config/database.js`](../../backend/src/config/database.js) | Cria o pool de conexões e a verificação de conexão |
| [`backend/src/server.js`](../../backend/src/server.js) | Testa o banco antes de abrir a porta |
| [`backend/.env.example`](../../backend/.env.example) | Modelo das variáveis `DB_*` |

## A tabela `tasks`

| Coluna | Tipo | Regra |
|---|---|---|
| `id` | INT | Chave primária, gerada automaticamente |
| `title` | VARCHAR(150) | Obrigatório |
| `description` | TEXT | Opcional |
| `assignee` | VARCHAR(100) | Opcional. Texto livre por enquanto |
| `priority` | ENUM | `Alta`, `Média` ou `Baixa` |
| `status` | ENUM | `A fazer`, `Em andamento`, `Em revisão` ou `Concluído` |
| `created_at` | TIMESTAMP | Preenchido na criação |
| `updated_at` | TIMESTAMP | Atualizado automaticamente a cada alteração |

O `ENUM` é uma garantia extra: mesmo que a validação do backend falhasse, o banco recusaria um status inválido.

## Conceitos que você precisa dominar

- **Chave primária:** identifica cada linha de forma única.
- **Tipo de dado:** define o que cabe na coluna e como ela é ordenada e comparada.
- **Collation (`utf8mb4_unicode_ci`):** define como textos são comparados. Ela faz `Revisão` e `revisao` serem tratados como iguais na busca.
- **Pool de conexões:** em vez de abrir uma conexão por requisição, o backend mantém algumas abertas e reutiliza. O limite de 10 conexões está em `database.js`.
- **Usuário com privilégio mínimo:** a aplicação usa `flowdesk_user`, que só pode `SELECT`, `INSERT`, `UPDATE` e `DELETE` no banco `flowdesk`. Nunca use `root` na aplicação.

## Como a aplicação usa o banco

1. Ao iniciar, `server.js` executa `SELECT 1`. Se falhar, o processo mostra o motivo e encerra com código 1.
2. Cada consulta pega uma conexão do pool, executa e devolve a conexão.
3. Se o banco parar durante uma requisição, o `error-handler` responde 503, sem mostrar detalhes internos.

## Estado atual e o que falta

| Item | Situação |
|---|---|
| Estrutura da tabela `tasks` | Pronta |
| Scripts `schema.sql` e `seed.sql` | Prontos |
| Teste de persistência contra MySQL real | **Pendente**: o MySQL ainda não está instalado na máquina de desenvolvimento |
| Tabela `users` | Falta (camada 7) |
| Migrations (alterações de tabela com dados existentes) | Falta. Não há pasta nem convenção |
| Índices além da chave primária | Não necessários hoje. Podem entrar se a lista ficar grande |

## Como alterar o banco depois de existirem dados

Não apague a tabela para mudar a estrutura: você perderia os dados. Em vez disso, crie um arquivo numerado de migration, por exemplo `backend/database/migrations/002-create-users.sql`, com as alterações, e aplique uma única vez. A decisão de adotar esse padrão está no [roadmap](../roadmap.md).

## Erros comuns

- **Rodar `seed.sql` duas vezes.** As tarefas ficam duplicadas, porque os IDs são gerados automaticamente.
- **Usar `root` no `.env`.** Além do risco, a documentação foi escrita para o usuário dedicado.
- **Editar o banco pelo Workbench e esquecer o script.** A mudança some quando alguém criar o banco de novo. Toda mudança precisa ir para um arquivo SQL versionado.
- **Esquecer o `.env`.** Ele não é versionado. Quem clonar o repositório precisa criar o próprio.

## Relação com containers

Quando a aplicação rodar em container, o MySQL oficial executa automaticamente os arquivos `.sql` colocados em `/docker-entrypoint-initdb.d`, apenas na primeira vez que o volume de dados é criado. Por isso os scripts desta pasta foram escritos para serem reexecutáveis com segurança, exceto o `seed.sql`.

## Ligação com as outras camadas

- Recebe consultas da camada **4 (repositories)**.
- Fica sob a responsabilidade do `flowdesk_user`, criado conforme o README do backend.
