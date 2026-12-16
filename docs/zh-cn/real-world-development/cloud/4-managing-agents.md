---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 GitHub Copilot 云智能体处理了三项任务，以改善用户体验并添加功能。云智能体会异步且自主地工作，但监控这些任务仍然很重要。

GitHub 提供了多种工具来管理分配给云智能体的任务，包括 [GitHub.com 上的智能体页面][agents-page]。在这个 Mission Control 中，可以查看所有带有未关闭拉取请求 (PR) 的智能体任务，查看它执行的操作，也可以引导仍在进行的会话。

本课将：

- 浏览智能体页面并监控云智能体任务；
- 引导正在进行的会话，要求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，就适合同时加入这项功能。现在要引导智能体，在实现高对比度模式的同时也添加浅色模式。

## 查看 GitHub Copilot 云智能体任务

查看当前分配给 GitHub Copilot 云智能体的任务状态：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。这里应该会显示分配给 Copilot 的任务，包括：
   - 更新代码文档；
   - 生成修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码；
   - 为 Copilot 创建环境；
   - 设置 MCP 服务器；
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 留意右侧出现的 PR 面板。可以在其中查看 PR 和更改的文件，以便继续监控。

## 引导云智能体

现在已经了解当前任务，可以让 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择与高对比度模式相关的会话。具体标题会因 Copilot 采用的名称和当前状态而有所不同。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始工作。此时会出现类似下文的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，其中突出显示了引导正在运行会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 等待 Copilot 完成

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它会先完成当前步骤，再将新请求加入工作流程。

这可能需要几分钟，可以利用这段时间回顾目前学到的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这里可以跟踪所有进行中和已完成的任务、审查正在进行的工作，并重定向会话以调整范围或补充指导。

你学习了以下内容：

- 使用 Mission Control 和智能体页面监控云智能体任务；
- 重定向正在进行的会话以添加功能。

Copilot 正在完成无障碍功能。接下来将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
