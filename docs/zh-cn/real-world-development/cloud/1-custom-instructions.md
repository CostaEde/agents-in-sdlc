---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解背景信息，就要确保它能获取这些上下文。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做*什么*，还了解应该*如何*完成。

本练习将介绍如何：

- 了解项目上下文、编码指南和文档规范如何通过存储库自定义说明及按路径限定的说明文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加一条适用于整个存储库的新规范。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，本练习不会比较提示的“使用前”和“使用后”效果。Copilot 云智能体会异步处理 GitHub issue，因此难以实时并排展示差异。你将在本路径后续审查云智能体生成的拉取请求时看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加说明。
- 每个文件开头都应添加注释块，说明文件的作用。

使用说明文件，可以确保 Copilot 掌握正确信息，按照这些实践执行任务。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定编码规范、库以及喜欢的代码注释类型。也可以为整个存储库或特定文件类型创建说明，提供任务级上下文。

说明文件有两种：

- `.github/copilot-instructions.md` 是单个说明文件，会随此存储库的**每个**请求发送给 Copilot。文件应记录对大多数 Copilot Chat 或 CLI 请求都适用的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md` 可针对特定任务或文件类型创建，例如为 TypeScript 或 Astro 提供指南，或说明如何创建 UI 组件或一组单元测试。

> [!NOTE]
> 在 IDE 中，说明文件只用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot 还[支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

全面介绍如何创建说明文件超出了本练习的范围。不过，示例项目展示了一种有代表性的做法：

- 将 `copilot-instructions.md` 限定为项目级指导，例如项目内容、项目结构和全局编码规范。
- 使用 `*.instructions.md` 文件为特定文件类型（单元测试、Astro 组件、数据层）或任务提供具体说明。
- 使用自然语言，保持指导清晰，并提供代码示例说明应该如何编写以及应避免哪些做法。

创建说明文件没有唯一的方法，使用 AI 也是如此。通过实践找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一套完善的说明文件。浏览当前项目的文件时，可以看到其中有针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions] 等任务的说明。
>
> Copilot 也可以帮助生成说明文件。不同工作环境提供的入口有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。本路径相关课程会在需要时介绍对应方式。
>
> 想找模板或起点？查看 [awesome-copilot][awesome-copilot]，其中包含大量说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花些时间阅读此存储库中已有的说明文件：一个核心 `copilot-instructions.md` 文件，以及一组面向不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网站中打开。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下的 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并查看其中的文件。你会发现有针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了一个相对于存储库根目录的 glob，用于限定说明适用的文件。此处匹配任何 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 查看项目中专门用于创建单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成较小、可复用的文件，并为 Copilot 提供生成代码时可参考的示例。这里的路径相对于说明文件所在位置，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码规范，但还没有要求在代码中添加文档注释。接下来的步骤会添加 TSDoc 文档注释和文件头注释规范。

## 添加新的存储库规范

接下来需要做的一项编辑是添加项目级规则，要求在代码中使用 TSDoc 文档注释，并为每个文件添加文件级注释头。云智能体之后处理分配给它的 issue 时会使用这项规范。

开始编辑前，先创建并切换到新分支（云智能体会读取 issue 目标分支中的说明，但你仍应妥善提交自己的更改）：

1. 在 Codespace 终端中运行：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前面提到过，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码规范，提高生成代码的质量。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。它记录了项目编码规范，但尚未包含代码文档要求，这也是生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在存储库级别（`.github/copilot-instructions.md`）创建全局指导，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级规范，因此适合放在存储库级说明文件中。

## 提交、推送并合并说明更新

云智能体会从 issue 的目标分支读取说明。下一课将把 issue 分配给 Copilot，而它会从 `main` 分支创建新分支。因此，必须先将说明更改合并到 `main`，云智能体才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并将其合并。之后，云智能体处理下一课分配的 issue 时就会读取这些说明。

> [!TIP]
> 如果想在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了让工作坊模拟真实项目的工作方式。

## 总结和后续步骤

你了解了 Copilot 如何读取项目说明文件，并添加了适用于整个存储库的新规范。接下来整个路径中，云智能体生成的拉取请求都会体现这项规范。

下一步将[把第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
