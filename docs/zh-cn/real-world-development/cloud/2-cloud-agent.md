---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务问题，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云代理可以自主执行更新代码、添加功能等任务。任务完成后，代理会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给代理，加快开发流程，让开发人员专注于更重要的工作。

本课将使用 Copilot 云代理探索以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初受雇开发网站的承包商没有留下合适的文档——事实上，代码完全缺少文档。团队希望首先为应用程序中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏（即同一类别中的其他游戏），让用户可以继续浏览。团队目前不需要完善的实现，只需要能用于用户体验验收测试的版本。虽然这项工作目前受阻，但还有其他优先级更高的 issue。

这两项任务都可能被推迟，因此很适合交给 Copilot 云代理。它可以异步处理任务，让开发人员继续处理其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。与人类开发人员协作类似，可以通过多种方式启动任务，其中一种方式是[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。你可以在 Copilot 会话执行期间或完成后查看详情。解决方案准备好供审查时，Copilot 会在拉取请求中提及你。

## 明确界定指令范围的重要性

GitHub Copilot 没有魔法——不能跳过思考过程。看似简单的操作往往也包含复杂细节，因此[为 Copilot 云代理界定任务范围时要谨慎][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段处理、持续学习、尝试并根据结果调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此仓库中的自定义指令

前面的练习介绍了自定义指令及其如何指导 Copilot。如果已经完成自定义指令练习，你就了解了 `.github/copilot-instructions.md` 的作用；如果还没有，现在可以快速查看一下。将工作分配给 Copilot 云代理前，先只读查看此仓库中已有的指令文件，稍后便能观察它们的影响。

在仓库的 GitHub 网页界面中打开以下文件；如果已有运行中的 Codespace，也可以在那里查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它会将这些指令限定在 `**/*.test.ts` 文件中。

下一节将 `Code lacks documentation` issue 分配给云代理时，注意查看它创建的拉取请求中是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自上述指令文件。稍后的练习中审查 PR 时还会再次提及。

## 为 Copilot 云代理设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，确保环境状态正常。将任务分配给 Copilot 时也一样，因为它会以类似软件工程师（SWE）的方式执行工作。

云代理使用 [GitHub Actions][github-actions] 提供工作环境。你可以创建专用设置工作流来自定义环境，该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，并会在代理开始工作前运行。这能确保它可以使用所需的开发工具和依赖项。实验已提前配置好该工作流，以确保流程顺利并提供学习机会。它会为单体 Astro 应用提供 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在仓库的 Actions 选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅设置步骤所需的最低权限。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果需要在设置步骤中克隆仓库（例如安装依赖项），则需要 `contents: read` 权限。如果设置步骤中不克隆仓库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现在是 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件看起来与其他 GitHub 工作流相同，但有几个关键点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会先执行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从仓库的 **Actions** 选项卡手动运行工作流，这样可以在等待 Copilot 运行前测试工作流是否成功。

## 添加文档

每个人都知道文档的重要性，但大多数项目的文档要么已经过时，要么完全缺失。这类技术债务常常无人处理，会拖慢开发效率、增加代码库维护难度，也让新开发人员更难加入团队。幸运的是，Copilot 擅长创建文档，因此这是分配给 Copilot 云代理的理想任务。它会在后台生成所需文档。后续练习中将回来审查它的工作。

1. 在新的浏览器选项卡中访问 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），其标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建了待办事项列表。

> [!NOTE]
> Copilot 生成 PR 待办事项列表可能需要几分钟。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看列表及它将要执行的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及编写代码。

此过程可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让我们能专注于其他工作。接下来会利用这一点：先将另一个任务分配给 Copilot 云代理，再把注意力转向为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云代理的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组任务。为设计团队添加相关游戏部分也许用不了太久，但这段时间仍可用于其他工作。现在将它分配给 Copilot 云代理！

1. 返回 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

很快，你会在 issue 的第一条评论旁看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！云代理的工作方式类似软件工程师，因此无需一直监控它；等任务完成后再审查即可。现在转而了解如何创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。使用云代理可以将 issue 分配给 Copilot，让它异步处理。你可以用 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

本课探索了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

云代理正在后台处理任务，现在可以转而创建和使用自定义代理。[Copilot 云代理也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用自定义指令；前面的模块已经介绍过这些内容。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
