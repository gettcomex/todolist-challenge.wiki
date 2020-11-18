## Desafio

- Para todas as etapas do desafio deve ser criado uma branch conforme especificado na etapa, e ao fim da etapa deve ser feito um `Pull Request` no seu próprio repositório da branch criada para a branch `develop`. Neste momento, será feito a etapa de `code review`, onde alguém irá avaliar o seu código e as funcionalidades esperadas. Se houver alguma inconsistência, o código voltará para ser reajustado. Depois de finalizar a etapa de `code review`, deve ser feito o merge dessa branch na `develop` e a branch criada **NÃO DEVE SER EXCLUÍDA** do projeto. Lembrar que a cada etapa, você deve ir para a branch `develop`, atualizar ela localmente (caso foi feito um PR, somente o repositório remoto foi atualizado) e criar a nova branch conforme especificado na etapa.

- Como base para o projeto, você pode ver as funcionalidades do [React - TodoMVC](http://todomvc.com/examples/react), que atendem a maioria dos casos descritos logo abaixo.

## Instruções de entrega do desafio
1. Primeiro, faça um fork deste projeto para sua conta no Github (crie uma se você não possuir).
1. Em seguida, implemente o projeto tal qual descrito abaixo, em seu próprio fork.
1. Por fim, empurre todas as suas alterações para o seu fork no Github e envie um pull request para este repositório original.

## Instruções alternativas de entrega do desafio (caso você não queira que sua submissão seja pública)
1. Faça um clone deste repositório.
1. Em seguida, implemente o projeto tal qual descrito abaixo, em seu clone local.

### Etapa 1 - feature/only-server-side
- [ ] Criar a branch `feature/only-server-side` a partir da `develop`
  - [ ] Atender os requisitos funcionais descritos mais abaixo
  - [ ] A API deve ser criada usando o padrão `REST`
  - [ ] Aplicar testes automatizados (BDD)
    - [ ] Usar o [RSpec](http://rspec.info/)
    - [ ] Usar o [FactoryBot](https://github.com/thoughtbot/factory_bot_rails)

### Etapa 2 - feature/only-client-side
- [ ] Iniciar o desenvolvimento na branch `master`
  - [ ] Criar a estrutura básica do desafio conforme o tutorial no [README](https://github.com/gettcomex/todolist-challenge)
- [ ] Criar a branch `develop` a partir da `master`
  - A partir de agora nenhum `commit` deve ser feito diretamente na `master`, nós seguimos um modelo de desenvolvimento baseado no [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html), então por convenção a branch `master` sempre deve possuir um código estável, enquanto a branch `develop` possui funcionalidades que estão em testes, branchs como `feature/*` e `bugfix/*` são criadas para iniciar o desenvolvimento de uma nova funcionalidade ou a correção de um bug.
  - Faça ao menos uns `2 commits` por dia, sempre que atender um requisito e seu código estiver funcional, tente fazer um `commit`
- [ ] Criar a branch `feature/only-client-side` a partir da `develop`
  - [ ] Atender os requisitos funcionais descritos mais abaixo
    - O principal dessa etapa é atender os requisitos funcionais, tenha como foco entregar um código legível.
      - Tente abstrair trechos da tela em components
      - Para estruturar o projeto, você pode seguir algum dos modelos abaixo:
        - [Grouping by features or routes](https://reactjs.org/docs/faq-structure.html#grouping-by-features-or-routes)
        - [Grouping by file type](https://reactjs.org/docs/faq-structure.html#grouping-by-file-type)
        - [Mapping by route/ui hierarchy](https://gist.github.com/ryanflorence/daafb1e3cb8ad740b346)
        - Ou qualquer outro que você achar adequado
      - Para a UI, você não precisa implementar todo o CSS manualmente, você pode usar um [UI Framework](https://github.com/brillout/awesome-react-components#ui-frameworks):
        - [Reactstrap](https://github.com/reactstrap/reactstrap)
        - [Material-UI](https://github.com/mui-org/material-ui)
        - [Ant Design](https://github.com/ant-design/ant-design)
        - Ou qualquer outro que você achar adequado
  - [ ] Nos requisitos que dizem para enviar para o `servidor`, neste momento deve salvar as `tarefas` somente em memória
    - Não tem problema perder as informações se a página sofrer `refresh`

### Etapa 3 - feature/integration-server-client
- [ ] Criar a branch `feature/integration-server-client` a partir da `develop`
  - [ ] Trocar o uso de `tarefas` somente em memória do `client` para interagir com o `server`
    - [ ] Deve usar o [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

### Etapa 4 - feature/server-side-to-graphql
- [ ] Criar a branch `feature/server-side-to-graphql` a partir da `develop`
  - [ ] Mover as operações de `REST API` para uma rota `/api`
  - [ ] Ajustar no `client-side` para usar essas rotas de `/api`
  - [ ] Atender os requisitos funcionais do `server-side` usando `GraphQL`
    - Não deve ser feito a parte do `client-side` em `GraphQL` ainda, nesse momento use somente o `GraphiQL` para testar as funcionalidades
    - [ ] Usar o [graphql-ruby](https://github.com/rmosolgo/graphql-ruby)
    - [ ] Efetuar testes automatizados para o `GraphQL`

### Etapa 5 - feature/client-side-to-graphql
- [ ] Criar a branch `feature/client-side-to-graphql` a partir da `develop`
  - [ ] Trocar o uso do endpoint de `/api` do `server` para usar o `/graphql`
    - [ ] Deve continuar usando o [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

### Etapa 6 - feature/integration-libraries
- [ ] Criar a branch `feature/integration-libraries` a partir da `develop`
  - [ ] Adicionar a biblioteca [react-apollo](https://github.com/apollographql/react-apollo) ao projeto
    - [ ] Usar no lugar dos casos de Fetch API
  - [ ] Adicionar a biblioteca [styled-components](https://github.com/styled-components/styled-components) ao projeto
    - [ ] Usar no lugar dos casos de propriedade `style` dos components do `React`
    - [ ] Usar no lugar dos casos de arquivos `.css`

### Etapa 7 - feature/extra-features
- [ ] Criar a branch `feature/extra-features` a partir da `develop`
  - [ ] Adicionar um mecanismo de pesquisa por texto na tela
    - [ ] A pesquisa deve ser feita pelo campo nome da tarefa
    - [ ] A funcionalidade de filtros deve continuar funcionalidade com os registros na tela
    - [ ] Aplicar a técnica de `debounce` para não bater no servidor a cada tecla digitada
  - [ ] Adicionar o mecanismo de carregamento infinito a listagem
    - [ ] Deve exibir somente 5 tarefas por vez na listagem, no fim da listagem deve aparecer a opção `Carregar mais`
      - [ ] Ao clicar em `Carregar mais`, deve trazer mais 5 tarefas para a listagem
      - [ ] Deve implementar uma `cursor based pagination`
  - [ ] Implementar o mecanismo de cache do `react-apollo` as pesquisas
    - [ ] Não deve efetuar duas requisições para o mesmo texto de pesquisa
    - [ ] Quando alterar alguma informação do `back-end` (criar, alterar ou excluir tarefa), deve invalidar todos os `caches`

## Requisitos funcionais (Client):
- [ ] Possuir um campo do tipo texto no centro da tela
  - [ ] Permitir o usuário digitar no campo
  - [ ] Quando estiver com foco no campo e clicar na tecla ENTER, deve:
    - [ ] Enviar cadastrar a `tarefa` para o servidor
    - [ ] Adicionar a tarefa na listagem
    - [ ] Limpar o campo
- [ ] Possuir uma listagem abaixo do campo de texto
  - [ ] Deve listar as `tarefas` ordenadas por `Data de criação`
  - [ ] Deve possuir três opções de filtro na listagem:
    - [ ] Todos `(opção padrão, mostra todas as tarefas)`
    - [ ] Em andamento
    - [ ] Concluídas
  - [ ] Do lado de cada campo da listagem, deve exibir um `X` para excluir o registro
    - [ ] Ao clicar no `X`, deve exibir uma mensagem de confirmação
      - [ ] Caso confirmar, deve:
        - Efetuar a exclusão no servidor
        - Remover o item da listagem
  - [ ] Ao clicar duas vezes em algum item da listagem, deve trocar o campo por um elemento `input`
    - [ ] Se o usuário alterar o valor e teclar ENTER, deve:
      - [ ] Atualizar a `tarefa` no servidor
      - [ ] Trocar o `input` para o modo de visualização com a informação atualizada
    - [ ] Se o usuário teclar ESC, deve:
      - [ ] Trocar o `input` para o modo de visualização, voltando a informação para o estado anterior

## Requisitos funcionais (Server):
- [ ] Permitir cadastrar uma `tarefa (todo)`
- [ ] Permitir marcar uma `tarefa` como `completa`
- [ ] Permitir desmarcar uma `tarefa` como `completa`, voltando para o status de `andamento`
- [ ] Permitir excluir uma `tarefa`

## Requisitos não-funcionais
- [ ] Usar o `Docker` com `docker-compose` para levantar o serviço
  - [ ] O `docker-compose` deve ser responsável por levantar tanto o serviço de `front-end`, o serviço de `back-end` e o serviço de `database` (você pode escolher o banco de dados que quiser usar)