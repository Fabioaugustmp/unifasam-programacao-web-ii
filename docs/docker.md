# Rodando o FlowDesk com Docker

Este documento explica como subir o FlowDesk inteiro (banco, backend e frontend) em containers Docker, com um único comando.

> **Status:** os arquivos de Docker ainda não existem no repositório. Este documento descreve o caminho que eles devem seguir. Os comandos só funcionam depois que os arquivos listados em [O que precisa existir](#o-que-precisa-existir) forem criados. O plano completo está na frente F do [roadmap](roadmap.md).

## O que é Docker, em uma frase

Docker empacota uma aplicação com tudo o que ela precisa (sistema, Node.js, bibliotecas) em uma **imagem**. Um **container** é a imagem em execução. Assim, o FlowDesk roda igual na sua máquina, na de um colega e em um servidor.

## Visão geral

```
┌──────────────────────────────────────────────────────────┐
│                    docker compose                        │
│                                                          │
│  frontend :8080  ──►  backend :3000  ──►  db :3306       │
│  (nginx + React)      (Node + Express)    (MySQL 8)      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

Um arquivo, `docker-compose.yml`, descreve os três serviços. O comando `docker compose` lê esse arquivo e sobe tudo na ordem certa.

## Pré-requisitos

1. **Docker Desktop instalado e em execução.** Confira com:

   ```bash
   docker version
   ```

   Se aparecer erro de conexão com o daemon, abra o Docker Desktop e espere o ícone indicar que ele está pronto.

2. **Git**, para clonar o repositório.

Você **não** precisa instalar Node.js nem MySQL na máquina para rodar o projeto em Docker.

## Passo 1: criar o arquivo de variáveis

Na raiz do repositório, copie o modelo de variáveis dos containers (o arquivo `.env.docker.example`):

```bash
cp .env.docker.example .env
```

No PowerShell, use `Copy-Item .env.docker.example .env`.

Edite o `.env` e defina as senhas. Ele **nunca deve ser enviado ao Git**. Atenção: hoje só o `backend/.gitignore` ignora `.env`. O `.env` da raiz, usado pelo compose, precisa ser adicionado ao `.gitignore` da raiz antes de qualquer commit.

| Variável | Para que serve |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Senha do administrador do MySQL, usada só na criação do container |
| `MYSQL_DATABASE` | Nome do banco (`flowdesk`) |
| `MYSQL_USER` | Usuário da aplicação (`flowdesk_user`) |
| `MYSQL_PASSWORD` | Senha do usuário da aplicação |

O backend lê essas mesmas credenciais pelas variáveis `DB_*` definidas no `docker-compose.yml`. Você não precisa repeti-las.

## Passo 2: subir os containers

```bash
docker compose up --build -d
```

O que acontece:

1. O Docker baixa a imagem oficial do MySQL 8, se ainda não estiver na máquina.
2. Constrói a imagem do backend e a do frontend a partir dos Dockerfiles.
3. Cria a rede interna em que os containers se enxergam pelo nome do serviço (`db`, `backend`, `frontend`).
4. Inicia o banco e espera ele ficar saudável antes de iniciar o backend.

A flag `-d` deixa os containers rodando em segundo plano. Sem ela, os logs ficam presos no terminal.

## Passo 3: conferir se está tudo no ar

```bash
docker compose ps
```

Os três serviços devem aparecer com o status `running` (ou `healthy`, no banco).

Teste a API:

```bash
curl http://localhost:3000/api/health
```

Resposta esperada:

```json
{ "status": "UP", "application": "FlowDesk API" }
```

Abra o frontend no navegador: **http://localhost:8080**.

Se algo falhar, veja os logs de um serviço específico:

```bash
docker compose logs backend
```

## Passo 4: dados iniciais

O MySQL oficial executa os arquivos montados em `/docker-entrypoint-initdb.d` **somente na primeira vez**, quando o volume de dados está vazio. Por isso:

- `schema.sql` cria o banco e a tabela. Na primeira subida, ele roda sozinho.
- `seed.sql` insere as 9 tarefas de exemplo. Ele também roda na primeira subida, e **não deve ser executado de novo**, porque duplicaria as tarefas.

Para conferir os dados diretamente no banco:

```bash
docker compose exec db mysql -u flowdesk_user -p flowdesk -e "SELECT id, title, status FROM tasks;"
```

O comando pede a senha de `flowdesk_user` (a do seu `.env`).

## Comandos do dia a dia

| O que você quer | Comando |
|---|---|
| Ver os containers rodando | `docker compose ps` |
| Ver os logs de todos | `docker compose logs -f` |
| Ver os logs do backend | `docker compose logs -f backend` |
| Reiniciar só o backend | `docker compose restart backend` |
| Parar tudo, mantendo os dados | `docker compose down` |
| Reconstruir depois de mudar o código | `docker compose up --build -d` |
| **Apagar tudo, inclusive o banco** | `docker compose down -v` |

> ⚠️ `docker compose down -v` apaga o volume do MySQL. Todas as tarefas criadas são perdidas. Use só quando quiser começar do zero.

## Como atualizar depois de mudar o código

Mudou algo no backend ou no frontend? Reconstrua só o serviço alterado:

```bash
docker compose up --build -d backend
```

Ou, para o frontend:

```bash
docker compose up --build -d frontend
```

Mudou o `schema.sql`? Isso não reexecuta o script em um banco que já tem dados. Para aplicar a mudança, é preciso uma migration (veja [camadas/05-banco-de-dados.md](camadas/05-banco-de-dados.md)).

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `error during connect` ao rodar `docker` | Docker Desktop fechado | Abra o Docker Desktop e espere ficar pronto |
| Backend encerra com `ECONNREFUSED` | O banco ainda não estava pronto | Confira `docker compose ps`; o `depends_on` com `healthcheck` deve evitar isso |
| Porta 3000, 3306 ou 8080 já em uso | Outro programa usa a porta (por exemplo, um MySQL instalado na máquina) | Pare o outro programa ou troque a porta no `docker-compose.yml` |
| Frontend abre, mas a lista fica vazia | O endereço da API foi definido errado no build | Reconstrua o frontend com `docker compose up --build -d frontend` |
| `Access denied for user` | A senha no `.env` não bate com a do banco criado | Se o banco já existia, a senha antiga continua valendo: use `down -v` para recriar, ou ajuste a senha no MySQL |

## O que precisa existir

Para os comandos acima funcionarem, o repositório precisa ter estes arquivos. Eles fazem parte da frente F do roadmap:

| Arquivo | Função |
|---|---|
| `backend/Dockerfile` | Imagem do backend |
| `flowdesk/Dockerfile` | Imagem do frontend, em dois estágios: build com Node e entrega com nginx |
| `backend/.dockerignore` | Impede que `.env`, `node_modules` e logs entrem na imagem |
| `flowdesk/.dockerignore` | Impede que `node_modules` e `dist` entrem na imagem |
| `docker-compose.yml` | Define `db`, `backend` e `frontend`, a rede e as variáveis |
| `.env.docker.example` | Modelo das variáveis, sem senhas reais |

Antes disso, o código também precisa de dois ajustes: o backend deve fechar o pool do MySQL ao receber `SIGTERM`, e o endereço da API do frontend deve ser definido no build por `VITE_API_URL`.

## Segurança

- **Nunca** coloque senhas reais em um Dockerfile ou no `docker-compose.yml`. Elas entram pelo `.env`.
- **Nunca** versione o `.env`. Versione apenas o `.env.docker.example`, com valores de exemplo. Confira com `git check-ignore .env` que o arquivo está sendo ignorado.
- A aplicação usa `flowdesk_user`, e não `root`, mesmo dentro do container. O `root` do MySQL só é usado na criação inicial.
