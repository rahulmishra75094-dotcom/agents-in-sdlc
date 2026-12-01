---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云代理承担了三项不同任务，用于改进用户体验和添加功能。虽然云代理能够异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个控制台中，可以查看所有创建了未关闭拉取请求（PR）的代理任务，了解代理执行的操作，甚至可以引导正在进行的会话。

本课将学习如何：

- 使用代理页面监控云代理任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给代理以创建高对比度模式后，团队意识到也可以同时添加浅色模式。由于已经在更新网站样式并添加切换功能，因此加入此功能也很合理。现在引导代理继续工作，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云代理任务

查看当前分配给 Copilot 云代理的所有任务的状态。

1. 访问 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该会看到已分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 为修改游戏生成 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作。这些操作可能包括：
   - 从仓库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 当前的工作状态和采用的方法而变化。

4. 同时留意右侧出现的 PR 面板。你可以在此查看 PR 及已更改的文件，以便进一步监控。

## 引导云代理

现在已经了解当前正在执行的任务，接下来要求 Copilot 在处理高对比度模式时也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而变化。

    ![代理控制台中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到状态显示已完成设置并开始工作。看到类似下方的消息时，就说明已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中的云代理任务截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！它会在完成你发送消息时正在执行的步骤后，将新请求纳入工作流程。

和之前一样，这需要几分钟。等待时可以暂停一下，回顾至今所学和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，这是监控和引导 GitHub Copilot 云代理任务的中心位置。通过这个控制台，你可以跟踪所有正在进行和已完成的任务、审查代理正在执行的工作，也可以重定向进行中的任务来调整范围或提供额外指导。

本课探索了以下概念：

- 使用代理控制台和代理页面监控云代理任务。
- 重定向正在运行的会话，请求添加其他功能。

Copilot 正在完成功能开发，接下来可以[迭代优化 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代优化 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
