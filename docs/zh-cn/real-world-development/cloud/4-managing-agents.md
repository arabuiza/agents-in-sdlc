---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体分别处理了三个任务，以改进用户体验并添加功能。云智能体可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有有未关闭拉取请求 (PR) 的智能体任务，检查智能体执行的操作，也可以引导正在进行的会话。

本课程将介绍如何：

- 使用智能体页面监控云智能体任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到同时添加浅色模式也是很好的选择。由于智能体已经在更新网站样式并添加切换功能，因此顺便实现浅色模式很合理。现在需要引导智能体，确保它同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 同时查看右侧显示的拉取请求 (PR) 窗格。在此可以查看 PR 和更改的文件，以便进一步监控任务。

## 引导云智能体

你已查看当前正在执行的任务。现在要求 Copilot 在实现高对比度模式的同时，也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云智能体任务截图，突出显示在 Copilot 工作时引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其加入工作流程。

## 等待 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务。收到消息时，它可能正在执行某个步骤；完成该步骤后，便会将新要求加入工作流程。

这通常需要几分钟。等待期间，可以回顾并思考目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以通过该任务控制中心跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，也可以重定向进行中的任务以调整范围或补充指导。

你了解了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话，要求添加其他功能。

Copilot 正在完成无障碍访问功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
