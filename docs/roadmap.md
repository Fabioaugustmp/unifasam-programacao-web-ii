# Roadmap do FlowDesk

Este documento lista o que já existe, o que falta e em que ordem fazer. Ele é o mapa para o trabalho das próximas aulas.

## Situação atual

| Frente | Estado |
|---|---|
| Frontend: listar e criar tarefas | Pronto (branch `integração-backend-frontend`) |
| Frontend: concluir, editar, excluir, mover entre colunas | Não feito. O botão "Concluir Tarefa" ainda só escreve no console |
| Backend: CRUD de tarefas em `/api/tasks` | Pronto no código |
| Banco: MySQL com tabela `tasks` | Código pronto; **testes contra o MySQL real ainda não foram feitos** |
| Autenticação | Não existe |
| Usuários | Não existem. O responsável de uma tarefa é só um texto livre (`assignee`) |
| Testes automatizados | Não existem no repositório |

## Frentes pendentes

### A. Integração do frontend com o backend

O frontend já lista e cria tarefas. Faltam as ações que mudam uma tarefa existente:

- Concluir uma tarefa com `PATCH /api/tasks/:id` (mudando `status` para `Concluído`).
- Mover uma tarefa entre as colunas, o que também é um `PATCH` em `status`.
- Excluir uma tarefa com `DELETE /api/tasks/:id`.
- Mostrar carregamento e erro por ação, e não só na carga inicial.
- Atualizar a lista na tela depois de cada operação bem-sucedida.

Documento de referência: [camadas/01-frontend.md](camadas/01-frontend.md).

### B. Banco de dados

- Executar `schema.sql` e `seed.sql` em um MySQL 8 real e rodar a bateria de testes de persistência (criar, reiniciar o servidor, consultar).
- Criar o usuário `flowdesk_user` com permissões mínimas, como descrito no README do backend.
- Definir como alterar o banco depois de já existirem dados. Hoje não há pasta de migrations: a próxima mudança de tabela precisa de uma forma de ser aplicada sem apagar os dados.

Documento de referência: [camadas/05-banco-de-dados.md](camadas/05-banco-de-dados.md).

### C. Gerenciamento de usuários

- Criar a tabela `users`.
- Criar as rotas de usuários (listar, consultar, editar e excluir).
- Trocar o `assignee` de texto livre por uma referência a um usuário cadastrado.

Documento de referência: [camadas/07-usuarios.md](camadas/07-usuarios.md).

### D. Autenticação

- Cadastro e login com senha protegida por hash.
- Um token enviado em cada requisição protegida.
- Rotas que exigem login, e regras de quem pode fazer o quê.

Documento de referência: [camadas/06-autenticacao.md](camadas/06-autenticacao.md).

### E. Transversal: qualidade

- Testes automatizados da API (validação, erros, CRUD e autenticação).
- Testes de componentes React para as ações principais.
- Atualizar o Swagger (`backend/src/docs/openapi.js`) a cada rota nova ou alterada.

### F. Preparação para containers

O objetivo final é rodar frontend, backend e MySQL em containers. Isso não exige escrever Dockerfile agora, mas exige que o código já esteja pronto para isso. Itens a verificar e preparar:

- **Configuração só por variáveis de ambiente.** Nenhum endereço fixo no código. Hoje o backend já lê `DB_*`, `PORT` e `FRONTEND_URL`. O frontend ainda tem `http://localhost:3000/api` como padrão, e o endereço deve vir de `VITE_API_URL` no momento do build.
- **Desligamento limpo.** O servidor deve fechar o pool do MySQL ao receber `SIGTERM`, que é o sinal que o Docker envia ao parar um container.
- **Logs no stdout.** O processo escreve no terminal; o container coleta essa saída. Não gravar arquivos de log dentro da imagem.
- **Processo sem privilégios.** A imagem deve rodar com um usuário comum, não como root.
- **Banco inicializado pelo próprio container.** O MySQL oficial executa automaticamente os arquivos `.sql` montados em `/docker-entrypoint-initdb.d`, mas só quando o volume de dados está vazio. Por isso `schema.sql` (e, uma vez, `seed.sql`) podem ser usados ali sem o servidor executar nada sozinho.
- **Frontend como arquivos estáticos.** O `vite build` gera uma pasta `dist/`, que um servidor HTTP simples entrega. Não é preciso rodar o Vite dentro do container de produção.
- **Arquivos fora da imagem.** `.env`, `node_modules` e `dist` ficam fora do contexto de build, por meio de um `.dockerignore`.

Ordem recomendada dentro desta frente:

1. Ajustar o código acima (desligamento limpo, `VITE_API_URL` documentado, `.dockerignore` previsto).
2. Escrever os Dockerfiles do backend e do frontend, com build em dois estágios no frontend.
3. Criar um `docker-compose.yml` com três serviços: `db` (MySQL 8), `backend` e `frontend`, com a rede e as variáveis de ambiente.
4. Verificar que, com `docker compose up`, a mesma bateria de testes passa sem nenhuma alteração no código.

Dependência: a frente F pode começar depois do passo 1 (o MySQL real testado). Ela não precisa esperar a autenticação, mas, se a autenticação já existir, o compose precisará do segredo do JWT como variável de ambiente.

## Ordem sugerida

```
1. Testar o MySQL real (B)
        │
        ▼
2. Integração das ações de tarefa no frontend (A)
        │
        ▼
3. Tabela users e CRUD de usuários (C)
        │
        ▼
4. Autenticação com login (D)
        │
        ▼
5. Tarefas ligadas a usuários e regras de permissão (C + D)
        │
        ▼
6. Testes automatizados e documentação final (E)
```

Os passos 2 e 3 podem ser feitos em paralelo por pessoas diferentes, porque mexem em lugares diferentes do código. O passo 5 depende dos dois anteriores.

**Por que essa ordem:** a autenticação precisa de uma tabela de usuários para existir. E as permissões do passo 5 só fazem sentido depois que existe um usuário logado.

## Decisões que precisam de confirmação do professor

Estas escolhas afetam o código e a didática. Por isso não foram tomadas sozinhas.

1. **Responsável por tarefa:** trocar o texto livre por uma chave estrangeira para `users` (recomendado) ou manter o texto?
2. **Forma de autenticação:** token JWT enviado no cabeçalho `Authorization` (recomendado, mais simples de explicar) ou sessão em cookie `httpOnly`?
3. **Regras de permissão:** quem pode excluir tarefas? A proposta é o autor da tarefa e administradores.
4. **Migrations:** a disciplina pediu para não usar migrations na etapa do MySQL. Com dados já existentes, elas passam a ser necessárias. Aceitar scripts SQL numerados em `backend/database/migrations/`?
5. **Papéis:** só dois papéis (`admin` e `membro`) ou um modelo de times e projetos?
6. **Docker:** o prompt da aula do MySQL pedia para não usar Docker naquela etapa. Agora o objetivo é containerizar. Preparamos o código na frente F e escrevemos os Dockerfiles em seguida, ou só a preparação por enquanto?

## Fora do escopo por enquanto

Deploy em nuvem, múltiplos projetos, comentários, anexos, notificações e tempo real. Eles aparecem em aulas posteriores.
