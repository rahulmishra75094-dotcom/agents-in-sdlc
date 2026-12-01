---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de determinada maneira — ou há informações de contexto que o Copilot deve conhecer — você deve garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você deseja, mas *como* deseja que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- adicionar um novo padrão global do repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos do VS Code e da CLI, você não executará um prompt de antes/depois aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste percurso, ao revisar os pull requests gerados pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como qualquer equipe de desenvolvimento eficiente, a Tailspin Toys tem um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- a camada de dados deve sempre ter testes unitários;
- a interface deve usar o modo escuro e ter uma aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários de documentação TSDoc;
- cada arquivo deve começar com um bloco de comentários que descreva sua finalidade.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações necessárias para executar as tarefas de acordo com as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso pode ajudar você a obter sugestões e trechos de código mais relevantes. É possível especificar convenções de programação, bibliotecas e até os tipos de comentários que preferir incluir no código. Você pode criar instruções para todo o repositório ou para tipos específicos de arquivos, fornecendo contexto no nível da tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **toda** solicitação do repositório. Ele deve conter informações do projeto relevantes para a maioria das solicitações de chat ou da CLI enviadas ao Copilot, como a pilha tecnológica, uma visão geral do que está sendo desenvolvido, práticas recomendadas e outras orientações globais.
- arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Eles podem fornecer diretrizes para linguagens específicas, como TypeScript ou Astro, ou para tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados para gerar código no Copilot Chat — não para concluir código ou sugerir próximas alterações.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos globais e `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [admite arquivos de instruções em outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma discussão completa sobre como criar arquivos de instruções está além do escopo deste workshop. Porém, os exemplos fornecidos no projeto demonstram uma abordagem representativa. Em alto nível:

- mantenha as instruções em `copilot-instructions.md` concentradas na orientação do projeto, como descrição do que está sendo desenvolvido, estrutura do projeto e padrões globais de código;
- use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo, como testes unitários, componentes Astro ou a camada de dados;
- use linguagem natural. Deixe as orientações claras e forneça exemplos de como o código deve — e não deve — parecer.

Não há uma única forma correta de criar arquivos de instruções, assim como não há uma única forma correta de usar IA. Por meio de experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você verá tarefas de diferentes tipos, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada ambiente expõe esse recurso de maneira própria — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI — e o exercício correspondente indicará isso quando relevante.
>
> Está procurando modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório com arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizados deste projeto

Dedique um momento para ler os arquivos de instruções fornecidos por este repositório: há um arquivo central `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md` para diferentes tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada de **GitHub Actions Workflows**. Elas se aplicam às interações que você tiver com o Copilot.
3. Abra a pasta `.github/instructions` e examine os arquivos. Observe instruções para arquivos Astro, camada de dados Drizzle, testes e outros.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob relativo à raiz do repositório que determina quais arquivos recebem essas instruções. Aqui, qualquer arquivo de teste TypeScript, como um que corresponda a `**/*.test.ts`, será incluído.
5. Observe as instruções específicas para criar testes unitários neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o fim. Observe os links para outros arquivos de instruções, como `unit-tests.instructions.md`, e para arquivos existentes no projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e indicar ao Copilot exemplos a seguir ao gerar código. Os caminhos são relativos ao arquivo de instruções, não à raiz do repositório.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários de documentação TSDoc e cabeçalhos de comentário no arquivo.

## Adicione um novo padrão ao repositório

O próximo passo é a única edição neste exercício: adicione uma regra global que determine que a documentação fique no código como comentários TSDoc e como cabeçalho no nível do arquivo. O agente de nuvem incorporará essa orientação ao trabalhar nas issues que você atribuir mais adiante neste percurso.

Antes de editar, configure uma branch (o agente de nuvem lerá suas instruções a partir da branch definida pela issue, mas você deve confirmar suas alterações normalmente):

1. No terminal do Codespace, crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como vimos anteriormente, `.github/copilot-instructions.md` fornece informações do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados para melhorar as sugestões de código.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve estar próxima da linha 27. Observe que ela documenta os padrões de código do projeto, mas ainda não tem uma regra de documentação no código — por isso o helper gerado não tinha comentários de documentação.
3. Adicione estas linhas Markdown logo abaixo dos padrões existentes para instruir o Copilot a adicionar cabeçalhos de comentário e comentários de documentação TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como vimos no exercício anterior, os arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientações globais ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo global é o local adequado para padrões do projeto, como a regra de comentários que você acabou de adicionar.

## Confirme, envie e mescle a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch definida pela issue. Ao atribuir uma issue ao Copilot no próximo exercício, o Copilot criará a branch a partir de `main`; portanto, suas alterações precisam chegar a `main` para serem consideradas.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e mescle-o. O agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, você pode pular a criação da branch e confirmar diretamente em `main`. A etapa da branch apenas demonstra como você faria em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global em `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests que o agente de nuvem gerar durante o restante deste percurso.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções personalizadas melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
