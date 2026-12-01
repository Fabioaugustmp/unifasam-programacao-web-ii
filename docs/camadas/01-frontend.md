# Camada 1: Frontend (React + Vite)

## O que esta camada faz

É a tela que o usuário vê e usa. Ela mostra as tarefas em colunas, recebe cliques e digitação, e pede os dados ao backend pela rede. **Ela não sabe onde os dados ficam guardados**: para o frontend, a API é a fonte da verdade.

## Onde está no projeto

| Arquivo | Papel |
|---|---|
| [`flowdesk/src/App.jsx`](../../flowdesk/src/App.jsx) | Componente principal. Guarda a lista de tarefas, busca na API ao abrir a página e distribui as tarefas nas colunas |
| [`flowdesk/src/services/taskApi.js`](../../flowdesk/src/services/taskApi.js) | Única parte que chama `fetch`. Concentra os endereços da API e a leitura de erros |
| [`flowdesk/src/components/TaskForm.jsx`](../../flowdesk/src/components/TaskForm.jsx) | Formulário de criação de tarefa |
| [`flowdesk/src/components/TaskCard.jsx`](../../flowdesk/src/components/TaskCard.jsx) | Um cartão de tarefa: título, responsável, botão e prioridade |
| [`flowdesk/src/components/TaskColumn.jsx`](../../flowdesk/src/components/TaskColumn.jsx) | Uma coluna (título e lista de cartões) |
| [`flowdesk/src/components/PriorityBadge.jsx`](../../flowdesk/src/components/PriorityBadge.jsx) | A etiqueta colorida de prioridade |
| [`flowdesk/src/constants/task.js`](../../flowdesk/src/constants/task.js) | Lista de status e prioridades aceitos. Deve ser igual à do backend |
| [`flowdesk/src/App.css`](../../flowdesk/src/App.css) | Estilos e layout |

## Como funciona, passo a passo

Quando a página abre:

1. `App` executa o `useEffect`, que chama `listTasks()` em `taskApi.js`.
2. A resposta chega como um array de tarefas e vai para o estado `tasks`.
3. Para cada status (`A fazer`, `Em andamento`, `Em revisão`, `Concluído`), `App` filtra as tarefas daquele status e renderiza um `TaskCard` para cada uma.

Quando o usuário cria uma tarefa:

1. `TaskForm` guarda o que foi digitado no próprio estado.
2. Ao enviar, chama `onCreate`, que é a função `handleCreate` do `App`.
3. `handleCreate` chama `createTask()`, que faz `POST /api/tasks`.
4. Se a API responder com sucesso, a tarefa criada entra no estado `tasks`, e a tela se atualiza sem recarregar.

**Regra importante:** o estado do React só muda *depois* que a API confirma. Assim a tela nunca mostra algo que não foi salvo.

## Conceitos que você precisa dominar

- **Estado (`useState`):** a memória do componente. Quando ele muda, a tela é redesenhada.
- **Efeito (`useEffect`):** código que sincroniza o componente com algo externo, como a API.
- **Dados derivados:** as colunas não guardam listas próprias. Elas são calculadas a partir de `tasks` com `filter`.
- **Atualização imutável:** para mudar uma tarefa, cria-se um array novo com `map`, em vez de alterar o existente.
- **Props:** os dados que um componente pai entrega ao filho.

## Estado atual e o que falta

| Ação | Situação |
|---|---|
| Listar tarefas da API | Pronto |
| Criar tarefa | Pronto |
| Mostrar erros da API | Pronto para listagem e criação |
| **Concluir tarefa** | Falta. `handleComplete` só faz `console.log` |
| **Mover entre colunas** | Falta. Não há controle para mudar o status |
| **Excluir tarefa** | Falta. Não há botão nem função |
| **Editar tarefa** | Falta. Não há tela de edição |
| Atualizar a tela depois de editar ou excluir | Falta, porque as ações ainda não existem |

### Como implementar "concluir tarefa"

O caminho recomendado é:

1. Em `taskApi.js`, adicionar `updateTask(id, changes)`, que faz `PATCH /api/tasks/:id` com o corpo JSON. Reaproveite a função `request` que já existe.
2. Em `App.jsx`, trocar o `console.log` de `handleComplete` por uma chamada a `updateTask(taskId, { status: 'Concluído' })`.
3. Atualizar o estado com a tarefa devolvida pela API, com `map`, do mesmo jeito que `handleCreate` faz com `[...currentTasks, createdTask]`.

Esse mesmo padrão serve para mover entre colunas (trocar o `status`) e para excluir (`DELETE`, e depois remover a tarefa com `filter`).

## Erros comuns

- **Esquecer que `fetch` não lança erro em respostas 400 ou 404.** Por isso `taskApi.js` confere `response.ok`.
- **Guardar uma cópia de `tasks` para cada coluna.** Duas fontes de verdade ficam dessincronizadas. Use sempre o filtro.
- **Usar o endereço da API fixo no componente.** O endereço fica em `taskApi.js`, que lê `VITE_API_URL`.
- **Mudar a lista antes de a API responder.** Se a requisição falhar, a tela fica mentindo.
- **Esquecer a prop `completed`.** Seu valor padrão é `true`. Sem passá-la, todo cartão aparece como concluído.

## Ligação com as outras camadas

- Chama a camada **2 (rotas)** pela rede, com `fetch`.
- Os nomes dos campos (`title`, `status`, `createdAt`) precisam ser os mesmos que a API devolve. Se a API mudar um nome, o frontend quebra.
- Para containers (frente F do [roadmap](../roadmap.md)), o endereço da API vira uma variável definida no *build* do frontend.
