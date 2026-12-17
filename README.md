# Kit · Codex 中文快捷命令

**在空白输入框里输入 `/kit`，选好要做的事，再发送。** 八条命令覆盖方案讨论、代码优化、上线观察和日常检查。选中命令后还可以补一句，指定要处理的对象、范围或时长。

![在 Codex 桌面端输入 /kit 后，菜单列出八条带中文说明的快捷命令](docs/kit-menu.png)

*图为 macOS 桌面端的实际菜单。输入框里只写了 `/kit`，上方已经出现八个选项。*

> [!IMPORTANT]
> Kit 是个人维护的 [Custom Prompts（自定义提示词）](https://learn.chatgpt.com/docs/custom-prompts) 合集。OpenAI 已将这项功能标记为弃用，建议新工作流采用 [Skills](https://learn.chatgpt.com/docs/build-skills)。截图中的桌面端仍能使用，其他版本和客户端可能不支持。

## 安装

### 直接下载

1. [下载 ZIP](https://github.com/BYicon/kit/archive/refs/heads/main.zip) 并解压，打开里面的 `prompts` 目录。
2. 在 macOS 访达中按 `⌘ ⇧ G`，输入 `~/.codex/prompts/`。如果没有 `prompts` 文件夹，先在 `~/.codex/` 下新建它。
3. 把八个 `kit-*.md` 文件直接放入该目录。也可以只复制自己需要的命令。遇到同名文件，先保留本地修改。

### 使用终端

也可以在 macOS 或 Linux 终端运行以下命令。已存在的同名文件会跳过。

```sh
git clone https://github.com/BYicon/kit.git &&
dest="${CODEX_HOME:-$HOME/.codex}/prompts" &&
mkdir -p "$dest" &&
cp -n kit/prompts/kit-*.md "$dest/"
```

如果设置过 `CODEX_HOME`，请以它下面的 `prompts/` 为准。安装完成后新开对话，若菜单没有更新，完全退出并重新打开客户端。

## 第一次使用

1. 在空白输入框输入 **`/kit`**，先别发送。
2. 选择 **💡 定方案**。输入框会填入 `/prompts:kit-plan`。
3. 在命令后加一个空格，写下需求，再发送。例如下面这一行。

```text
/prompts:kit-plan 用户第一次打开商品列表要等很久，先给优化方案，不改代码。
```

你会得到一份通俗的方案和一段可复制给 AI 的任务描述。若关键信息不足，Codex 会先追问。已有上下文时也可以只选命令，例如改完代码后选「讲改动」。

## 八条命令

点击功能名可以查看它实际发送给 Codex 的完整提示词。

| 功能 | 完整命令 | 适合什么时候用 |
| --- | --- | --- |
| [💡 定方案](prompts/kit-plan.md) | `/prompts:kit-plan` | 想法还没理清，先讨论取舍，再整理成可复制的任务描述。 |
| [🧠 重想方案](prompts/kit-rethink.md) | `/prompts:kit-rethink` | 现有做法陷入瓶颈，从目标和必要条件出发，重新比较方案。 |
| [📋 讲改动](prompts/kit-explain.md) | `/prompts:kit-explain` | 想知道改了什么、为什么改、效果如何，以及哪些结果还没验证。 |
| [✂️ 砍代码](prompts/kit-cut.md) | `/prompts:kit-cut` | 找出重复逻辑和多余抽象，在保留功能的前提下挑战减少一半代码。 |
| [⚡ 提速度](prompts/kit-speed.md) | `/prompts:kit-speed` | 先测量瓶颈，再挑战提速 100 倍，保持输出质量并比较前后数据。 |
| [👀 盯上线](prompts/kit-watch.md) | `/prompts:kit-watch` | 部署后只读观察已有日志和指标，默认 5 分钟，发现异常及时报告。 |
| [🔍 查文案](prompts/kit-copy.md) | `/prompts:kit-copy` | 找出页面中难懂的文字、技术细节和内部提示，给出替换建议。 |
| [🖼️ 压图片](prompts/kit-image.md) | `/prompts:kit-image` | 优先无损压缩，保留原格式、尺寸、透明度和动画效果。 |

**控制执行范围。**「砍代码」「提速度」「压图片」可能修改文件。只想评估时，在命令后加上「只分析，不修改」。50% 和 100 倍是挑战目标，实际收益以测量结果为准。「盯上线」需要可访问的日志或监控数据，选择命令不会自动获得生产权限。截图中的 Full access 也不是安装要求。

## 为什么单独做 Kit

最早的做法是先发送一条工具箱请求，等 AI 返回菜单，再选功能。每次想解释一次改动，都得多等一轮。把八条提示词分别放进输入框的命令列表后，就可以先选「讲改动」，再补一句「只讲这次登录流程的变化」，一次发送。

Kit 单独维护，方便只下载这八个文件。它们使用自定义提示词的目录和调用方式。把文件放进 Skills 目录不会自动注册这些命令。分仓是本项目的维护选择，OpenAI 没有要求为它们单独建仓库。

## OpenAI 的规则与 Kit 的约定

| 问题 | 说明 |
| --- | --- |
| 为什么菜单里都有 `prompts:`？ | [桌面端斜杠命令文档](https://learn.chatgpt.com/docs/reference/slash-commands)给出的自定义命令格式是 `/prompts:<名称>`。例如 `kit-plan.md` 对应 `/prompts:kit-plan`。 |
| 为什么只输入 `/kit` 就能看到八项？ | Kit 给文件统一加了 `kit-` 前缀。截图中的客户端支持按名字筛选，`/kit` 是搜索词，没有注册成独立命令。其他版本可以试试 `/prompts:kit-`。 |
| 为什么克隆仓库后还要复制文件？ | [自定义提示词文档](https://learn.chatgpt.com/docs/custom-prompts)规定，Codex 只读取用户提示词目录顶层的 Markdown 文件。仅克隆仓库或复制整个子目录都不会完成安装。 |
| 和 Skill 有什么区别？ | 自定义提示词需要用户主动选择。每条命令把对应的文字交给 Codex 执行。[Skill](https://learn.chatgpt.com/docs/build-skills) 使用 `SKILL.md`，可包含脚本和参考资料，支持显式调用，也可以由模型按任务选择。 |
| 弃用意味着什么？ | OpenAI 推荐改用 Skills。已有客户端可能仍保留入口，后续版本的兼容性没有保证。如果客户端不再提供这个菜单，可以打开上表对应的文件，复制第二个 `---` 分隔线之后的正文到对话中。 |

## 更新与卸载

- **更新**　重新下载或在克隆目录执行 `git pull --ff-only`。比较新版和本地副本，再替换需要更新的文件。上面的安装命令会跳过已有文件。
- **卸载**　只移除自己安装的 `kit-*.md` 文件，保留其他提示词。新开对话或重启客户端，让菜单重新加载。
