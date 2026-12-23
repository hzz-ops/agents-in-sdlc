---
title: "练习 5：迭代完善 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 审查工作

在本练习中，你已与 GitHub Copilot 一起完成了多个改善用户体验和添加功能的任务。你让 Copilot 为代码添加文档、构建供设计团队迭代的相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。现在一起查看代码更改，并在需要时向 Copilot 提供反馈，进一步完善其工作。

### 场景

如前面多次强调的，生成式 AI 不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循正常的 DevOps 流程。接下来，在向团队其他成员开放审查之前，先审查 GitHub Copilot 对文档、相关游戏功能和无障碍功能的建议。

## GitHub Copilot 云智能体的安全性

Copilot 云智能体会异步且无人监督地执行任务，因此设置了若干安全限制，以确保操作安全：

- Copilot 对仓库只有读取权限；它只对用于编写代码的分支具有写入权限。
- 云智能体在 GitHub Actions 中运行，并在其中创建独立的临时工作环境。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求 (PR)，它为代码添加了文档。你将使用 GitHub.com 上的标准 PR 界面完成此任务。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器调用。你可以选择[自定义或禁用 Copilot 云智能体的防火墙][agent-firewall]。

1. 返回 github.com 上的仓库。
2. 选择**拉取请求**，打开拉取请求列表。
3. 打开标题类似**添加缺失的文档**或更详细名称的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以休息一下，也可以回顾目前学到的内容。

4. 拉取请求准备就绪后，选择**已更改的文件**选项卡，审查更改。

    ![“已更改的文件”选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新更新的代码，其中包括新生成的 TSDoc 文档注释和其他文档。实际更改会有所不同。

   浏览更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认没有问题后，返回**对话**选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![“批准并运行工作流”按钮](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流已加入拉取请求的检查队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作处理拉取请求并非单向过程。你可以像对待团队其他成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法规定应该如何提问。可以要求 Copilot 更新以下内容：

- 在每个代码文件顶部添加简短注释，说明文件的用途。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 发表评论，请求更改生成的文档，并像提及其他用户一样标记 **@copilot**。可以使用上面的建议，也可以提出其他希望 Copilot 为代码库添加的文档。
2. 选择**查看会话**，观察 Copilot 执行工作。留意 Copilot 如何开始新的会话来进行更新。
3. 可以选择**返回拉取请求**，回到拉取请求页面。

    ![“返回拉取请求”按钮](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应该会出现一条新提交。
5. 选择**已更改的文件**选项卡，审查更改。

可以继续迭代，直到满意为止。确认结果后，将 PR 从草稿转换为可审查状态，然后合并到主分支。

![将 PR 转为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在回到 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的仓库。
2. 选择**拉取请求**选项卡。
3. 选择标题类似**在游戏详情页显示相关游戏**或更详细名称的 PR。
4. 选择**已更改的文件**选项卡，审查生成的代码。
5. 审查更新并确认没有问题后，返回**对话**选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![“批准并运行工作流”按钮](../../../_images/shared-approve-workflows.png)

8. 你应该会看到工作流已加入拉取请求的检查队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：**也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。转到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！和之前一样，可以通过迭代向 Copilot 云智能体请求更新。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义指令）。与之前一样，只需在**对话**选项卡中发表评论，Copilot 就会收到请求并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的无障碍功能。此 PR 应包括练习 3 中分配的高对比度模式，以及练习 4 中在任务控制中心请求的浅色模式。

1. 返回 GitHub.com 上的仓库。
2. 选择**拉取请求**选项卡。
3. 选择标题类似**为网站添加高对比度模式**或更详细名称的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择**已更改的文件**选项卡，审查生成的代码。
5. 审查实现，尤其留意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 审查更新并确认没有问题后，返回**对话**选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![“批准并运行工作流”按钮](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流已加入拉取请求的检查队列。如果一切正常，单个 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。转到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认功能正常，并且页面重新加载后仍会保留设置。

留意无障碍自定义智能体如何引导 Copilot 遵循无障碍最佳实践来实现这些功能。如果发现任何无障碍问题或改进点，可以像前面处理其他 PR 一样，在评论中标记 **@copilot** 请求更新。

## 可选练习 — 继续委派

云智能体最适合处理真实的待办事项，让你能腾出精力处理其他事情。可以在自己的仓库中创建更多议题并分配给 Copilot，以养成这种工作习惯。例如：

- 在游戏详情页创建支持者意向表单。
- 为游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体练习。通过这些课程，你：

- **检查了仓库自带的自定义指令文件**，以便之后观察它们对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它设置环境、制定计划和异步执行任务。
- **创建并使用了无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为任务控制中心**，监控并引导无障碍会话。
- **审查并迭代了云智能体的拉取请求**，通过标记 `@copilot` 请求更改并批准工作流。

## 回顾与后续步骤

你已完成云智能体练习。如果想继续探索，其他练习也能补充本次实践：

- 🖥️ **[VS Code 练习](../../vscode/)** — 在 IDE 中直接探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 练习](../../cli/)** — 使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接，在终端中交付两项经过审查的更改。

还可以在自己的仓库中尝试以下后续练习：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
