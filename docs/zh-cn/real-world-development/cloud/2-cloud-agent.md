---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都深受技术债务困扰，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主执行更新代码和添加功能等任务。智能体完成工作后，会创建一个草稿 PR，供开发者审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发者专注于更重要的工作。

本练习将探索 Copilot 云智能体的以下用法：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受聘开发网站的承包商没有妥善编写文档，事实上，你会发现项目完全缺少文档。首先，他们希望为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望每个游戏详情页都显示相关游戏，也就是属于同一类别的其他游戏。目前不需要完善的实现，只需要一个可用于用户体验验收测试的版本。这项工作目前受阻，不过还有优先级更高的议题需要先处理。

这两项任务都可能很快被降级处理，很适合分配给 Copilot 云智能体。它可以异步处理任务，让开发者先专注于其他工作，再回来审查 Copilot 的成果并确认符合预期。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发者一样在后台执行任务。就像与开发者协作一样，你可以通过多种方式分配任务，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。无论任务正在进行还是已经完成，你都可以查看 Copilot 会话。准备好审查建议的解决方案时，Copilot 会在拉取请求中提及你。

## 清晰界定指令范围的重要性

GitHub Copilot 并非魔法，不能替你思考。看似简单的操作往往也有复杂之处，因此[为 Copilot 云智能体设定任务范围时要谨慎][cloud-agent-best-practices]。应将它视为 AI 结对编程助手：分阶段工作、学习、尝试并不断调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本仓库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果你已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的实际作用；如果还没有，现在可以快速查看。将任务分配给 Copilot 云智能体前，先只读查看本仓库现有的指令文件，稍后便能观察它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md` — 查看 **Code standards** 部分，尤其留意 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md` — 留意 `applyTo` 前置元数据，它会将这些指令限定在 `**/*.test.ts` 文件。

在下一部分将 **Code lacks documentation** 议题分配给云智能体时，留意生成的拉取请求如何体现这些指令文件中的 TSDoc 文档注释、TypeScript 约定和文件注释头。稍后的 PR 审查练习中还会再次提到这些内容。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境状态正常。将任务分配给 Copilot 时也是如此，因为它的工作方式类似于软件工程师。

云智能体使用 [GitHub Actions][github-actions] 环境执行任务。你可以通过创建[专用设置工作流][setup-workflow]来自定义环境，该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，并会在智能体开始工作前运行。这样就能提供所需的开发工具和依赖项。本练习已预先配置此工作流，以确保流程顺利并提供学习机会。它会为 Copilot 安装 Node.js、项目依赖项、端到端测试所需的浏览器，以及适用于单体 Astro 应用的迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在仓库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设为这些步骤所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆仓库（例如安装依赖项），需要 contents: read 权限。如果不在设置步骤中克隆仓库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置：Node.js（整个应用现在是 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时拥有数据。
      - name: Set up the database
        run: npm run db:setup
```

此工作流文件看起来与其他 GitHub 工作流相同，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会先运行此作业。
- 留意 `workflow_dispatch` 触发器。它允许你从仓库的**操作**选项卡手动运行工作流，这样可以先验证工作流是否成功，而不必等待 Copilot 运行。

## 添加文档

大家都知道文档的重要性，但大多数项目中的文档要么已经过时，要么完全缺失。这类技术债务往往无人处理，降低工作效率，也增加维护代码库或引入新开发者的难度。Copilot 擅长生成文档，因此很适合将这项任务交给 Copilot 云智能体。它会在后台生成所需文档，稍后可以回来审查成果。

1. 在新的浏览器标签页中，转到 github.com 上的仓库。
2. 选择**议题**选项卡。
3. 选择**新建议题**，打开新议题对话框。
4. 选择**空白议题**来创建新议题。
5. 将**标题**设为 `Code lacks documentation`。
6. 将**说明**设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择**创建**以创建议题。
8. 在右侧选择**分配给 Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择**分配**。
10. 选择**拉取请求**选项卡。
11. 打开新生成的拉取请求 (PR)，其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应该会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中创建待办事项列表。它正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看待办事项列表及其计划完成的任务。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理议题的更新。
15. 选择**查看会话**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 浏览实时会话，观察 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并决定合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让我们能腾出精力处理其他工作。现在正好可以利用这一特点：再分配一个任务给 Copilot 云智能体，同时开始为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组。为设计团队添加相关游戏部分可能不需要太久，但这段时间也可以用于其他工作。现在将任务分配给 Copilot 云智能体！

1. 返回 github.com 上的仓库。
2. 选择**议题**选项卡。
3. 选择**新建议题**，打开新议题对话框。
4. 选择**空白议题**，使用空白模板。
5. 将**标题**设为 `Show related games on the game details page`。
6. 将**说明**设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择**创建**以创建议题。
8. 在右侧选择**分配给 Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择**分配**。

稍后，你应该会在议题的第一条评论旁看到一组 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot 云智能体的工作方式类似于软件工程师，因此无需一直监控它，完成后再审查即可。接下来，我们将了解如何创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给云智能体，让它异步处理。可以让 Copilot 处理技术债务、创建新功能，或协助将代码迁移到其他框架。

你了解了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

Copilot 云智能体正在后台处理任务。现在可以开始创建和使用自定义智能体。[Copilot 云智能体也支持 MCP 服务器][cloud-agent-mcp]，并且可以使用前面练习中介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
