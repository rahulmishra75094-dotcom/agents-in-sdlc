---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo as atualizações mais simples em um aplicativo normalmente exigem alterações em vários arquivos e execução de operações como testes. Como pessoa desenvolvedora, seu fluxo normalmente envolve localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou de fora, fazer outra atualização — e assim por diante.

É aqui que entra o modo agente do Copilot.

O modo agente do Copilot foi criado para agir de forma mais autônoma no IDE. Ele se comporta como uma pessoa desenvolvedora: começa explorando a estrutura existente do projeto, realiza as atualizações necessárias, executa tarefas como testes e corrige automaticamente os erros encontrados. Vamos explorar como usar o modo agente para introduzir uma nova funcionalidade no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o agente de nuvem foram criados para experiências diferentes. O modo agente executa tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem foi criado como uma pessoa parceira de programação assíncrona, atuando como membro da equipe e interagindo por meio de issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente do Copilot pode explorar seu projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- o modo agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo agente antes da mesclagem na base de código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtram por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá o restante do trabalho de camada de dados, interface e testes com o modo agente do Copilot.

## Execute o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender a funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. Ele permite listar jogos e exibir detalhes sobre eles. É um único aplicativo Astro que transforma suas páginas em HTML estático durante o build. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há API de backend separada nem framework de interface no cliente. Helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e qualquer interatividade é adicionada com um `<script>` Astro pequeno e limitado, usando APIs DOM padrão.

### Inicie o site

Para facilitar a execução do site, foi fornecida uma tarefa `npm run dev` que inicia o servidor único de desenvolvimento do Astro. Você pode executá-la no GitHub Codespace seguindo estas etapas:

1. Volte ao Codespace. Você deverá estar de volta a `main` depois do exercício anterior.
2. Abra uma nova janela de terminal no Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma nova branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o seguinte comando para iniciar o site:

   ```bash
   npm run dev
   ```

   Depois que o servidor de desenvolvimento do Astro estiver pronto, você verá um banner indicando a URL, semelhante a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir que você abra uma janela do navegador em `http://localhost:4321`, feche-a selecionando **x**.

5. Abra o site mantendo pressionadas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione o endereço do servidor Astro `http://localhost:4321` no terminal.

> [!NOTE]
> Ao usar um Codespace, selecionar um link de localhost no terminal redirecionará automaticamente para `https://<nome-do-codespace>-4321.app.github.dev/`. Esse é um túnel privado para o Codespace que hospeda seu servidor web!

### Explore o site

Com o site em execução, você pode explorar sua funcionalidade. Os principais recursos são:

- **Home Page**: exibe uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Game Details Page**: ao selecionar um jogo, você é levado a uma página de detalhes com mais informações, incluindo título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, volte ao Codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. A seleção de modo e modelo varia conforme o exercício — cada etapa indica isso quando necessário.

A implementação inicial do site é funcional, mas queremos aprimorá-la adicionando novos recursos. Vamos começar revisando o backlog. Quando você configurou o projeto a partir do modelo, um backlog de issues foi criado automaticamente — peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no seletor de agentes da visualização de Chat. O agente **Agent** planeja e implementa alterações em vários arquivos de forma autônoma, executa comandos de terminal e chama ferramentas.

   ![Captura de tela mostrando o seletor de agentes na visualização de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Ao criar o workshop, usamos Claude Sonnet 4.5 e por isso o incluímos nas instruções. Esperamos que as sugestões de código sejam relativamente consistentes para garantir uma boa experiência. Porém, como os LLMs são probabilísticos, as sugestões podem diferir do conteúdo mostrado no workshop. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog de issues enviando o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista gerada.

Observe como o Copilot também priorizou os itens com base nos que considera mais úteis para a pessoa usuária.

## Revise os arquivos de instruções

Antes de iniciar o agente para gerar o código, é um bom momento para revisar o arquivo de instruções que fornecerá contexto ao Copilot. Você aproveitará o arquivo de [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém contexto sobre como adicionar funcionalidades ao site.

1. No Codespace, acesse `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades, incluindo:
   - visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para arquivos de instruções específicos de diferentes tipos de arquivo, incluindo:
     - Astro;
     - Tailwind CSS;
     - Drizzle.

> [!TIP]
> Os arquivos de instruções permitem fazer referência a outros arquivos de instruções e a arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções. Isso permite reutilização, divide instruções complexas em partes menores e fornece exemplos e modelos.

## Implemente a funcionalidade de filtragem

Para concluir a filtragem, pelo menos três atualizações separadas precisarão ser feitas no aplicativo:

- adicionar ou aprimorar a lógica de filtragem restante na camada de dados (`src/lib/`);
- adicionar ou atualizar testes para o comportamento de filtragem;
- atualizar a página de listagem de jogos para adicionar a interface de filtragem.

Além disso, os testes precisam ser executados e passar antes da mesclagem na base de código. O modo agente do Copilot pode realizar essas tarefas! Vamos adicionar a funcionalidade.

1. Continue na conversa atual ou inicie uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando um exemplo de seleção do arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado no seletor de agentes da visualização de Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização de Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado como modelo.
5. Peça ao Copilot que implemente a funcionalidade com base na issue relacionada do backlog, usando este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot começar explorando o projeto e localizando os arquivos associados à funcionalidade. Ele encontrará os helpers da camada de dados e a interface, além dos testes. Depois, começará a modificar arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot executará várias tarefas, como explorar o projeto, modificar arquivos e executar testes. Isso pode levar alguns minutos, dependendo da complexidade da tarefa e da base de código. Durante o processo, você poderá ver os botões **Keep** e **Undo** no editor. Quando o Copilot terminar, você terá uma opção **Keep** ou **Undo** para todas as alterações e não precisará selecioná-las enquanto o trabalho estiver em andamento.

7. Conforme solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel Copilot Chat perguntando se o usuário deseja executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Podem ocorrer pausas e até falhas em alguns testes durante o processo. Isso é normal! O Copilot alterna entre geração de código e testes até concluir a tarefa sem detectar erros.

   ![Captura de tela mostrando uma sessão completa do Copilot Chat com o modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Lembre-se: sempre é importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Volte ao navegador com o site em execução e explore a nova funcionalidade!
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, exploramos como usar o modo agente do GitHub Copilot para adicionar novos recursos ao site da Tailspin Toys. Aprendemos que:

- o modo agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados;
- o modo agente pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- é necessário revisar alterações e testes gerados pelo modo agente antes da mesclagem na base de código.

Agora vamos [testar o recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Usando as habilidades aprendidas neste exercício, peça ao Copilot que atualize o site para implementar paginação. Algumas considerações:

- siga as práticas recomendadas existentes, inclusive os arquivos de instruções;
- decida como a paginação será implementada e se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo;
- ao criar o prompt, forneça ao Copilot a orientação necessária para obter a implementação desejada;
- talvez seja necessário iterar com o GitHub Copilot, solicitar alterações e fornecer contexto. Esse é o fluxo normal ao trabalhar com o Copilot!

## Recursos

- [Modos ask, edit e agente do Copilot: quando usar cada um][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
