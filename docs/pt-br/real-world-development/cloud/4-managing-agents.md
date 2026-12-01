---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente de nuvem do Copilot que assumisse três tarefas distintas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente de nuvem tenha sido criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, inclusive a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todas as tarefas com pull requests (PRs) em aberto. Pode explorar as operações realizadas e até orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria um bom momento para adicionar também um modo claro. Como o trabalho já envolvia atualizar o estilo do site e adicionar controles, parecia lógico incluir essa funcionalidade. Você deseja orientar o trabalho do agente para que ele adicione o modo claro além do alto contraste.

## Revise as tarefas do agente de nuvem do Copilot

Vamos verificar o estado atual de todas as tarefas atribuídas ao agente de nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - atualização da documentação da base de código;
   - geração de APIs para modificar jogos;
   - adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot, que podem incluir:
   - obtenção do código do repositório;
   - criação do ambiente do Copilot;
   - configuração de servidores MCP;
   - execução das etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas podem variar conforme o estado do trabalho do Copilot e a abordagem utilizada.

4. Observe também o painel de pull requests (PRs) à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Oriente o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato varia conforme o nome usado pelo Copilot e o estado atual do trabalho.

   ![Sessão de acessibilidade no Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que a configuração foi concluída e o trabalho começou. Isso fica claro quando aparecem mensagens semelhantes às mostradas abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa do agente de nuvem na página de agentes com a caixa de diálogo de orientação destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe o Copilot reconhecer o prompt e incluí-lo no fluxo.

## Deixe o Copilot trabalhar

Como antes, o Copilot trabalhará na tarefa atualizada! Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará vários minutos — uma boa oportunidade para fazer uma pausa e refletir sobre tudo o que você aprendeu e explorou até aqui.

## Resumo e próximos passos

Este exercício apresentou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Nesse Mission Control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- explorou o Mission Control e a página de agentes para monitorar tarefas do agente de nuvem;
- redirecionou uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, agora podemos passar a [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Exercício anterior: Agentes personalizados][previous-lesson] | [Próximo exercício: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
