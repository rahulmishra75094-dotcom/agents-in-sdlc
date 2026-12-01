---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — ou nenhuma — não enfrentam dívidas técnicas. Elas podem incluir problemas de segurança não resolvidos, código legado que exige atualização ou solicitações de recursos que permanecem no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas repetitivas, acelerar o desenvolvimento e liberar as pessoas desenvolvedoras para se concentrar em assuntos de maior alcance.

Neste exercício, você explorará o agente de nuvem do Copilot para:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam executadas com segurança;
- compreender a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys possui dívidas técnicas que gostaria de resolver. Os contratantes inicialmente contratados para criar a primeira versão do site deixaram a documentação em um estado inadequado — e, na verdade, ela é praticamente inexistente. Como primeiro passo, gostariam de ver comentários de documentação TSDoc adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Gostariam que a página de detalhes de cada jogo mostrasse títulos relacionados — outros jogos da mesma categoria — para que as pessoas possam continuar navegando. Ainda não precisam de uma implementação refinada; querem apenas algo utilizável para testes de aceitação da experiência do usuário. Isso é atualmente um bloqueio, mas há outras issues com prioridade maior.

Ambas são tarefas que podem ser facilmente adiadas e são boas candidatas para atribuição ao agente de nuvem do Copilot. O agente poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras tarefas e depois revise o trabalho do Copilot e confirme que tudo está correto.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de forma semelhante à de uma pessoa desenvolvedora. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela está em andamento ou depois da conclusão. Quando estiver pronto para revisar a solução proposta, ele o mencionará no pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — você não pode pular o raciocínio. Mesmo operações aparentemente simples têm complexidade ao serem detalhadas, então [tenha cuidado ao delimitar tarefas para o agente de nuvem do Copilot][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação com IA: trabalhe por etapas, aprenda, experimente e adapte-se no caminho. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e mostraram como elas orientam o Copilot. Se você já realizou um exercício prático de instruções personalizadas, viu o `.github/copilot-instructions.md` em ação; caso não tenha, este é um bom momento para dar uma olhada rápida. Antes de atribuir trabalho ao agente de nuvem, examine somente leitura os arquivos de instruções já incluídos neste repositório para observar seus efeitos posteriormente.

Abra os seguintes arquivos na interface web do GitHub do repositório ou em um Codespace já em execução:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que limita estas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao agente de nuvem na próxima seção, observe os comentários TSDoc, convenções TypeScript e cabeçalhos de comentário no pull request resultante — todos vêm desses arquivos de instruções. Falaremos disso novamente ao revisar PRs em um exercício posterior.

## Configure o ambiente de desenvolvimento do agente de nuvem

Criar código, independentemente de quem esteja envolvido, normalmente exige um ambiente específico e scripts de configuração que garantem que tudo esteja pronto. O mesmo vale ao atribuir tarefas ao Copilot, que executa o trabalho de forma semelhante à de uma pessoa engenheira de software.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [workflow especial de configuração][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`, que será executado antes o agente começar a trabalhar. Isso permite que ele tenha acesso às ferramentas e dependências necessárias. Esse fluxo já foi pré-configurado para o laboratório, a fim de simplificar o percurso de aprendizagem. Ele garante que o Copilot tenha acesso ao Node.js, às dependências do projeto, aos binários do navegador para testes de ponta a ponta e ao banco SQLite migrado e populado para o aplicativo Astro único:

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

O conteúdo parece um arquivo comum do GitHub Actions, mas possui alguns pontos importantes:

- contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes o Copilot começar a trabalhar no pull request;
- o gatilho `workflow_dispatch` permite executar o workflow manualmente pela aba **Actions** do repositório. Isso é útil para testar se o workflow é executado corretamente, em vez de aguardar o Copilot executá-lo.

## Adicione documentação

Embora todos compreendam a importância da documentação, a maioria dos projetos tem informações desatualizadas ou não possui nenhuma. Esse é o tipo de dívida técnica que muitas vezes fica sem solução, reduzindo a produtividade e dificultando a manutenção da base de código ou a integração de novas pessoas à equipe. Felizmente, o Copilot se destaca na criação de documentação, e esta é uma issue perfeita para atribuir ao agente de nuvem do Copilot. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você voltará para revisar o trabalho.

1. Acesse seu repositório no github.com em uma nova aba do navegador.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo da nova issue.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

   ![Detalhes da atribuição do Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a aba **Pull Requests**.
11. Abra o novo pull request gerado, cujo título será algo semelhante a `[WIP]: Code lacks documentation`. Se nenhum PR aparecer na lista, aguarde alguns minutos e atualize a janela do navegador.
12. Depois de alguns minutos, você deverá ver que o Copilot criou uma lista de tarefas.

> [!NOTE]
> A lista de tarefas do Copilot pode levar alguns minutos para aparecer no PR. O Copilot está criando o ambiente (executando o workflow destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão executadas.
14. Role pela linha do tempo do pull request até ver uma atualização indicando que o Copilot começou a trabalhar na issue.
15. Selecione o botão **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Observe que você pode percorrer a sessão ao vivo e acompanhar como o Copilot resolve o problema, explora o código e compreende o estado, faz pausas para pensar e decidir o plano adequado e cria código.

Isso levará alguns minutos. Um dos principais objetivos do agente de nuvem do Copilot é executar tarefas de forma assíncrona, liberando-nos para nos concentrar em outras atividades. Vamos aproveitar esse recurso atribuindo outra tarefa ao agente de nuvem e, depois, focar na criação de código para adicionar recursos ao aplicativo.

## Adicione uma seção de jogos relacionados à página de detalhes

Como destacamos, uma das grandes vantagens do agente de nuvem é a divisão do trabalho: você pode se concentrar em um conjunto de tarefas enquanto ele foca em outro. Embora adicionar uma seção de jogos relacionados para a equipe de design talvez não demore muito, esse tempo pode ser usado em outras atividades. Vamos atribuir a tarefa ao agente de nuvem!

1. Volte ao seu repositório no github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo da nova issue.
4. Selecione **Blank issue** para usar o modelo vazio.
5. Defina o **Title** como: `Show related games on the game details page`
6. Defina a **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você verá o conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando!

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando diligentemente na segunda solicitação! O agente de nuvem funciona de maneira semelhante a uma pessoa engenheira de software, portanto você não precisa acompanhá-lo continuamente; basta revisar o trabalho quando ele estiver concluído. Agora podemos criar e usar agentes personalizados.

## Resumo e próximos passos

Este exercício apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona e delegar dívidas técnicas, novos recursos ou migração entre frameworks.

Você explorou estes conceitos:

- personalização do ambiente de geração de código;
- operações seguras;
- importância de issues bem delimitadas;
- atribuição de issues ao Copilot.

Com o agente de nuvem trabalhando em segundo plano, agora podemos criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas, que exploramos nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuindo issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do workflow de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próximo exercício: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
