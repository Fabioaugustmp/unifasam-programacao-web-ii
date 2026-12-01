# Documentação do FlowDesk

Esta pasta explica o projeto para quem está começando nele. Cada documento descreve uma camada da aplicação: o que ela faz, onde está no código, como conversa com as outras camadas e o que ainda falta fazer.

## Por onde começar

1. Leia a [visão geral da arquitetura](#arquitetura-em-camadas) abaixo.
2. Leia o [roadmap](roadmap.md), que lista o que falta e em que ordem fazer.
3. Escolha a camada em que você vai trabalhar e leia o documento correspondente.

## Arquitetura em camadas

Uma ação do usuário, como "concluir uma tarefa", percorre estas camadas, nesta ordem:

```
┌──────────────────────┐   HTTP (fetch)   ┌─────────────────────────────────────────┐
│ 1. Frontend (React)  │ ───────────────► │ 2. Rotas e controllers (Express)        │
│    componentes, tela │ ◄─────────────── │    recebem a requisição e validam a     │
└──────────────────────┘   JSON           │    entrada; devolvem a resposta HTTP    │
                                          └───────────────────┬─────────────────────┘
                                                              ▼
                                          ┌─────────────────────────────────────────┐
                                          │ 3. Services                             │
                                          │    regras de negócio                    │
                                          └───────────────────┬─────────────────────┘
                                                              ▼
                                          ┌─────────────────────────────────────────┐
                                          │ 4. Repositories                         │
                                          │    únicos a escrever SQL                │
                                          └───────────────────┬─────────────────────┘
                                                              ▼
                                          ┌─────────────────────────────────────────┐
                                          │ 5. Banco de dados (MySQL 8)             │
                                          │    tabelas, dados, restrições           │
                                          └─────────────────────────────────────────┘
```

Duas frentes atravessam essas camadas:

- **Autenticação (6):** descobre quem está fazendo a requisição e se ela pode ser feita.
- **Usuários (7):** cadastra e gerencia as pessoas que usam o sistema.

## Documentos

| # | Camada | Pasta / arquivos no projeto | Documento |
|---|---|---|---|
| 1 | Frontend (React) | `flowdesk/src/` | [camadas/01-frontend.md](camadas/01-frontend.md) |
| 2 | Rotas e controllers (HTTP) | `backend/src/routes/`, `backend/src/controllers/`, `backend/src/schemas/` | [camadas/02-rotas-e-controllers.md](camadas/02-rotas-e-controllers.md) |
| 3 | Services (regras de negócio) | `backend/src/services/` | [camadas/03-services.md](camadas/03-services.md) |
| 4 | Repositories (acesso aos dados) | `backend/src/repositories/` | [camadas/04-repositories.md](camadas/04-repositories.md) |
| 5 | Banco de dados (MySQL) | `backend/database/`, `backend/src/config/database.js` | [camadas/05-banco-de-dados.md](camadas/05-banco-de-dados.md) |
| 6 | Autenticação | ainda não existe | [camadas/06-autenticacao.md](camadas/06-autenticacao.md) |
| 7 | Gerenciamento de usuários | ainda não existe | [camadas/07-usuarios.md](camadas/07-usuarios.md) |

O [roadmap](roadmap.md) também tem uma frente de preparação para containers (Docker), já que o objetivo final do projeto é que as aplicações rodem containerizadas.

Os documentos 6 e 7 descrevem o que deve ser construído. Eles trazem propostas de decisão: quando houver uma escolha que cabe ao professor, o texto deixa isso explícito.

## Regras que valem para todas as camadas

- **Cada camada conversa apenas com a vizinha.** O React não acessa o banco. A rota não faz SQL. O repository não decide regra de negócio.
- **Os nomes mudam conforme a camada.** A API usa `camelCase` (`createdAt`). O banco usa `snake_case` (`created_at`). A conversão acontece no repository.
- **Erros têm um formato único.** Toda resposta de erro segue `{ "error": { "code", "message", "details"? } }`.
- **Segredos ficam fora do código.** Senhas e chaves vão para o arquivo `.env`, que nunca é versionado.

## Como rodar o projeto hoje

Os passos completos estão em [backend/README.md](../backend/README.md). Em resumo:

```bash
cd backend && npm install && npm run dev
```

```bash
cd flowdesk && npm install && npm run dev
```

O backend precisa do MySQL em execução para iniciar. Sem ele, o servidor avisa o problema e encerra.

## Rodando com Docker

O passo a passo para subir o projeto inteiro em containers está em [docker.md](docker.md). Os arquivos de Docker ainda serão criados, conforme a frente F do [roadmap](roadmap.md).
