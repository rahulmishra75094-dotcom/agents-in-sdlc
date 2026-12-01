---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisão do trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, desenvolvesse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo os modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para aprimorar seu trabalho.

### Cenário

Como destacamos várias vezes, os fundamentos do design de software e do DevOps não mudam com a chegada da IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de liberar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem do Copilot executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para manter tudo protegido. Elas incluem:

- o Copilot tem acesso somente leitura ao repositório e acesso de escrita **somente** à branch que ele usará para o código;
- o agente de nuvem é executado no GitHub Actions, em um ambiente separado e temporário;
- todos os fluxos de trabalho do GitHub Actions exigem aprovação de uma pessoa antes da execução;
- o [acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.

## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo agente de nuvem do GitHub Copilot — a adição de documentação ao código. Você realizará esta tarefa usando a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, talvez você veja um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se desejar, você pode [personalizar ou desativar o firewall do agente de nuvem do Copilot][agent-firewall].

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request cujo título seja semelhante a **Add missing documentation** ou a algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos; aproveite para fazer uma pausa ou refletir sobre tudo o que aprendeu até aqui.

4. Quando o pull request estiver pronto, selecione a aba **Files changed** e revise as alterações.

   ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código recém-atualizado, que inclui os comentários de documentação TSDoc recém-criados e outras documentações. As alterações exatas podem variar.

   Durante a revisão, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados revisados no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o fim.
7. Você deverá ver um indicador informando que alguns fluxos de trabalho estão aguardando aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos de trabalho entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto do aplicativo Astro único passarão. Isso pode levar alguns minutos.

## Solicite alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não precisa ser uma via de mão única. Você também pode mencionar o Copilot em comentários, como faria com outros membros da equipe, no PR ou em comentários em linhas específicas do código. O Copilot verá esses comentários e iniciará outra sessão para tratá-los. Como os resultados não são determinísticos, não podemos fornecer um texto prescritivo do que solicitar. Algumas ideias de atualização são:

- adicione cabeçalhos de comentário ao início de cada arquivo de código, com uma breve descrição do que ele faz;
- adicione comentários de documentação TSDoc a arquivos TypeScript e Astro;
- crie um README com a descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer pessoa usuária. Use uma das ideias acima ou outra sugestão relacionada à documentação que você queira ver na base de código.
2. Selecione **View Session** para observar o Copilot executar o trabalho. Veja como ele inicia uma nova sessão para fazer as atualizações.
3. Você pode selecionar **Back to pull request** para voltar ao pull request.

   ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, um novo commit aparecerá no pull request.
5. Selecione a aba **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver tudo certo, converta o PR de rascunho para pronto e mescle-o na branch principal.

![Converter o PR para pronto](../../../_images/ex7-ready-for-review.png)

## Revise o recurso de jogos relacionados

Vamos voltar ao PR gerado pelo Copilot para resolver a issue sobre exibir jogos relacionados na página de detalhes do jogo.

1. Volte ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Show related games on the game details page** ou a algo mais específico.
4. Selecione a aba **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o fim.
6. Você deverá ver um indicador informando que alguns fluxos de trabalho estão aguardando aprovação.
7. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Os fluxos de trabalho entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto do aplicativo Astro único passarão. Isso pode levar alguns minutos.
9. **Opcional:** você pode alternar para essa branch no Codespace e testar manualmente o recurso de jogos relacionados. Acesse o Codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo **copilot/fix-8**):

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou o recurso de jogos relacionados! Como antes, você pode trabalhar iterativamente com o agente de nuvem do Copilot para solicitar atualizações. Por exemplo, você pode pedir que ele ajuste o número de jogos relacionados exibidos ou confirme que cabeçalhos de comentário e comentários TSDoc foram adicionados — lembre-se de que essa tarefa foi atribuída **antes** das atualizações nas instruções personalizadas. Como antes, faça essas solicitações adicionando um novo comentário na aba **Conversation**, que o Copilot verá e transformará em uma nova sessão.

## Revise os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deve incluir tanto o modo de alto contraste atribuído no Exercício 3 quanto o modo claro solicitado no Mission Control no Exercício 4.

1. Volte ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Add high contrast mode to website** ou a algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos.

4. Selecione a aba **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes de interface para alternar entre os modos;
   - uso do armazenamento local para persistir as preferências do usuário;
   - alterações de CSS ou estilo para os modos de alto contraste e claro;
   - atributos de acessibilidade (rótulos ARIA, navegação pelo teclado etc.);
   - código JavaScript/TypeScript que gerencia a troca de modo.

6. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o fim.
7. Você deverá ver um indicador informando que alguns fluxos de trabalho estão aguardando aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos de trabalho entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto do aplicativo Astro único passarão. Isso pode levar alguns minutos.
10. **Opcional:** você pode alternar para essa branch no Codespace e testar manualmente os recursos de acessibilidade. Acesse o Codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Depois, inicie o aplicativo e teste os controles dos modos de alto contraste e claro no navegador para confirmar que funcionam como esperado e persistem após o recarregamento da página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo as práticas recomendadas de acessibilidade. Se identificar problemas ou melhorias de acessibilidade, você pode mencionar **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você entrega itens reais do backlog e redireciona sua atenção. Para criar o hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- implementar paginação na página da lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Ao longo destes exercícios, você:

- **inspecionou os arquivos de instruções personalizados deste repositório** para observar seu efeito no resultado do agente de nuvem;
- **atribuiu issues ao agente de nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** de acessibilidade para adicionar os modos de alto contraste e claro;
- **usou a página de agentes do Copilot como Mission Control** para monitorar e orientar a sessão de acessibilidade enquanto ela estava em andamento;
- **reviu e iterou nos pull requests do agente de nuvem**, mencionando `@copilot` para solicitar alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Se quiser continuar explorando, os outros percursos complementam o que você praticou aqui:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração com MCP diretamente no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agente, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` de volta ao agente de nuvem.

No seu próprio repositório, experimente estas ideias:

- atribua uma issue de refatoração ou cobertura de testes ao agente de nuvem;
- crie um agente personalizado para outra área;
- configure `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuindo issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do fluxo de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]
- [Configuração do firewall do agente de nuvem do Copilot][agent-firewall]

---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
