# writing-skills

中文写作相关的 Agent Skills 合集。每个 skill 都是 `skills/<名称>/` 下的一个目录，包含 `SKILL.md` 和可选的参考资料，可以在 Claude Code、Codex、pi 以及其他支持 [Agent Skills](https://agentskills.io) 规范的 agent 里使用。

## Skills 列表

| Skill | 用途 |
|---|---|
| [chinese-human-writing](skills/chinese-human-writing/SKILL.md) | 去掉中文稿件里的 AI 痕迹、职场黑话、英文直译腔和“二次 AI 口诀味”，改回像真人当面说话的平实表达 |

## 安装与升级

Claude Code 和 Codex 推荐用插件方式安装，pi 推荐用包方式安装。以下命令都在终端里执行。

### Claude Code（推荐）

安装：

```bash
claude plugin marketplace add feiskyer/writing-skills
claude plugin install writing-skills@writing-skills
```

升级：

```bash
claude plugin marketplace update writing-skills
claude plugin update writing-skills@writing-skills
```

安装或升级后重启 Claude Code。详见 [Claude Code 插件文档](https://code.claude.com/docs/en/discover-plugins)。

### Codex（推荐）

安装：

```bash
codex plugin marketplace add feiskyer/writing-skills
codex plugin add writing-skills@writing-skills
```

升级：

```bash
codex plugin marketplace upgrade writing-skills
codex plugin add writing-skills@writing-skills
```

升级命令会刷新 marketplace 并安装当前版本，完成后新开一个 Codex 会话即可生效。需要使用支持 `codex plugin` 子命令的较新 Codex CLI。

Codex 读取根目录的 `plugin.json` 和 `.agents/plugins/marketplace.json`，Claude Code 读取 `.claude-plugin/`，两者共用同一个 `skills/` 目录。详见 [OpenAI 插件打包文档](https://developers.openai.com/plugins/build/plugins)。

### pi

安装（写入 `~/.pi/agent/settings.json`，对所有项目生效）：

```bash
pi install git:github.com/feiskyer/writing-skills
```

只想在当前项目里用，加 `-l`（写入 `.pi/settings.json`）：

```bash
pi install -l git:github.com/feiskyer/writing-skills
```

升级：

```bash
pi update --extensions
```

卸载：

```bash
pi remove git:github.com/feiskyer/writing-skills
```

pi 会自动发现包里的 `skills/` 目录。启动后模型会按任务自动选用 skill，也可以用 `/skill:chinese-human-writing` 手动调用。

### 其他 Agent（通用方法）

**方法一：用 `skills` CLI 安装**（支持 Cursor、Gemini CLI、OpenCode、GitHub Copilot 等多种 agent）：

```bash
npx skills add feiskyer/writing-skills
```

**方法二：手动复制目录**。把需要的 skill 目录复制到对应 agent 的 skills 目录即可：

```bash
git clone https://github.com/feiskyer/writing-skills.git
# 通用位置（pi、Codex 等支持 Agent Skills 规范的 agent 会读取）
mkdir -p ~/.agents/skills
cp -R writing-skills/skills/chinese-human-writing ~/.agents/skills/
# Claude Code 的用户级目录
mkdir -p ~/.claude/skills
cp -R writing-skills/skills/chinese-human-writing ~/.claude/skills/
```

也可以放到项目里的 `.agents/skills/` 或 `.claude/skills/`，只对该项目生效。

**方法三：不支持 skills 的 agent**。直接把 `SKILL.md` 的正文当作系统提示词或对话开头的指令粘贴进去，需要时再附上 `references/` 里的文件。

## 使用示例

### chinese-human-writing

```md
"帮我把这篇周报去一下 AI 味：~/Desktop/weekly.md"
"这篇小红书笔记读着像 AI 写的，帮我改成真人口吻"
"审校一下这段技术文章，把黑话和翻译腔改掉"
"先诊断一下这篇草稿的 AI 味，别动原文，我自己改"
```

默认输出改完的成稿，末尾用不超过 3 条说明拿掉了哪些典型 AI 痕迹；内容单薄的地方会标 `【待补】`，留给作者补真实例子，不会替作者编。说“先诊断”“只看看”“别改”时，只输出问题清单（原句、问题类型、改法），原文不动。

## 新增 Skill

1. 在 `skills/` 下新建目录，目录名与 `SKILL.md` frontmatter 里的 `name` 保持一致。
2. `SKILL.md` 开头写好 `name` 和 `description`，description 要写清楚什么场景触发。
3. 参考资料放在该 skill 的 `references/` 子目录，正文里用相对路径引用。
4. 在上面的 Skills 列表和使用示例里补一行，并同步提升 `plugin.json`、`.claude-plugin/` 和 `package.json` 里的版本号。

## 许可证

[MIT](LICENSE)
