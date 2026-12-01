# Camada 3: Services (regras de negócio)

## O que esta camada faz

É onde estão as **regras do negócio**: o que pode ou não acontecer com uma tarefa, e o que fazer quando algo não existe. Ela decide, a partir de dados já validados, o que deve ser feito.

O service **não conhece HTTP** (não sabe o que é um status 404 nem um cabeçalho) e **não conhece SQL** (não sabe o que é uma tabela). Essa separação permite testar as regras sem subir servidor nem banco.

## Onde está no projeto

| Arquivo | Papel |
|---|---|
| [`backend/src/services/task.service.js`](../../backend/src/services/task.service.js) | Regras das tarefas |
| [`backend/src/errors/app-error.js`](../../backend/src/errors/app-error.js) | Erro que o service lança quando uma regra falha |

## Como funciona

Exemplo: `getTaskById(id)`.

```js
export async function getTaskById(id) {
  const task = await taskRepository.findById(id);
  if (!task) throw taskNotFoundError(id);
  return task;
}
```

1. Pede ao repository a tarefa com aquele `id`.
2. Se ela não existir, lança um `AppError` com status 404. Quem decide a resposta HTTP é o `error-handler`, não o service.
3. Se existir, devolve a tarefa.

O controller nunca escreve "404" manualmente: ele deixa o service lançar o erro, e o `error-handler` transforma em resposta.

## Regras de negócio existentes

| Regra | Onde |
|---|---|
| Consultar, alterar ou excluir uma tarefa inexistente gera erro 404 | `getTaskById`, `updateTask`, `deleteTask` |
| O `updatedAt` é atualizado pelo banco, não pelo service | `updateTask` e `createTask` |
| Criar uma tarefa só exige os dados validados pelo controller | `createTask` |

Repare que as regras de **formato** (título não vazio, status permitido) estão na camada 2, com Zod. As regras de **negócio** (o que pode acontecer) estão aqui. A diferença: formato é "o dado é válido?"; negócio é "a operação é permitida?".

## Conceitos que você precisa dominar

- **Regra de negócio:** uma decisão sobre o domínio, como "não existe alteração em tarefa que não existe".
- **Camadas independentes:** o service recebe e devolve objetos simples. Não recebe `req` nem `res`.
- **Erro previsto:** `AppError` representa uma situação esperada (tarefa não encontrada), diferente de um bug.

## Estado atual

O service é fino: quase tudo delega ao repository. Isso é esperado nesta etapa. A regra mais forte está no próprio fluxo: nenhuma operação sobre uma tarefa inexistente passa.

## O que falta nesta camada

Quando entrarem autenticação e permissões, as regras novas vivem aqui. Exemplos:

- Só o autor da tarefa ou um administrador pode excluí-la.
- Um membro só pode mover tarefas de que é responsável.
- Um usuário inativo não pode criar tarefas.

Essas verificações não pertencem às rotas nem ao repository: pertencem ao service, porque são regras do negócio.

## Como adicionar uma regra (passo a passo)

Exemplo: "uma tarefa concluída não pode voltar para 'A fazer'".

1. Escreva a regra como uma função no service, antes da alteração:

   ```js
   function assertCanChangeStatus(currentTask, newStatus) {
     if (currentTask.status === 'Concluído' && newStatus === 'A fazer') {
       throw new AppError(409, 'INVALID_STATUS_CHANGE', 'Tarefa concluída não pode voltar para A fazer');
     }
   }
   ```

2. Chame a função em `updateTask`, depois de buscar a tarefa atual.
3. Documente o código `409` no Swagger.

## Erros comuns

- **Colocar regra no controller ou na rota.** Assim a mesma regra precisa ser repetida em cada entrada da API.
- **Colocar SQL no service.** Ele deve chamar o repository, e só isso.
- **Usar `res.status(...)` no service.** O service não conhece a resposta HTTP.
- **Duplicar a regra no frontend e no backend como se fosse a única.** O frontend pode avisar o usuário, mas a verdade fica no backend, porque o frontend pode ser contornado.

## Ligação com as outras camadas

- Recebe dados validados da camada **2 (controllers)**.
- Pede dados e gravações à camada **4 (repositories)**.
- Lança erros que a camada 2 transforma em respostas HTTP.
