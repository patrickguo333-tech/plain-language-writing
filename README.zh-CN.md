# Plain Language Writing

[English](README.md) · 简体中文

先回答读者最关心的问题。结论有条件，就把条件和结论放在一起。保留准确的数字和术语，别替人作承诺。

**Beta 0.3.0** · 支持中文和英文。改写时沿用原文语言。需要翻译或两个版本时，直接指定语言和顺序。

## 上一条没看懂

装好后在同一会话中试试下列用法。Codex 用 `$plain-language-writing`，Claude Code 和 Hermes 用 `/plain-language-writing`。

| 你想要什么 | 可以这样说 |
| --- | --- |
| 上一条是英文，想看更简单的英文 | `$plain-language-writing 说人话` |
| 上一条是中文，想看更简单的中文 | `/plain-language-writing In plain language, please.` |
| 同一份内容要两个版本 | `/plain-language-writing 先用中文写给客户，再给英文版。` |

还没安装也可以直接试这句话。

> 把刚才那段讲得简单点。沿用上一条回复的语言，保留事实和限制条件。只发改写后的内容。

**原稿**　凡于工作日中午前送达的申请，均将在收件当日进行审核。

**改后**　工作日中午前收到的申请，我们当天审核。

“当天审核”能不能改成“当天办完”？原文没有给出办完的时间，所以不能这么写。

如果两种语言都要，可以补一句“先给中文版，再给英文版。两版的条件要一致。”

## 根据材料写一段新话

**原稿**　缺货订单前置识别已完成试点，后续计划推进规模化落地。

**如果你只知道这些**　提前识别缺货订单的试点已结束，接下来计划扩大使用范围。

**如果你还有试点记录**　两条线试跑了 4 小时，6 张缺货单在拣货前就被发现了。过去，要到打包时才会发现。正式仓还没启用这项检查，后续计划扩大试用范围。

最后一版里的数字必须来自记录。没有记录就不能补上去。

代写时再核对一件事。回信里有没有你没答应过的安排？如果一句保证只在某些条件下成立，第一句就要写出条件。

## 拿自己的问题试一试

先用原来的方式问一次，再开新会话，点名调用这个 Skill，给它同一份材料。比较两版，看看读完第一句能否做判断，有没有自造的词，有没有少掉限制条件。

> 给门店主管写两句话。两家店试了自动退款。48 笔里 45 笔在 5 分钟内到账，另 3 笔还在核对。原流程的到账时间没统计。现在能说退款更快了吗？

一份合适的答复是“目前还不能说退款更快，原流程没有统计到账时间。两家店试了 48 笔自动退款，45 笔在 5 分钟内到账，另 3 笔还在核对。”

再试一次，把读者换成工程师，要求保留接口名 `refund_status`。检查接口名有没有被改写，3 笔待核对有没有被误写成 3 笔失败。

**转发前请检查首尾两句。** 有的模型仍会先作保证，后补限制条件，还可能在结尾替你安排下一步。

## 安装

**从 0.2.0 升级**　新版调用名是 `plain-language-writing`。如果你装过 `shuo-ren-hua`，先备份旧目录，移出技能目录。旧版提醒只移除你自己添加的那一项。安装新版后，按需重新生成提醒。安装脚本不会替你停用旧版。

从 GitHub 的 **Code → Download ZIP** 下载并解压。在含有 `setup_skill.py` 的目录里打开终端。选你用的工具，执行对应的一行。脚本使用 Python 3.9 或更高版本的标准库。去掉 `--install` 可以先看目标路径。

| 工具 | 安装命令 | 在新会话中试用 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `python3 setup_skill.py codex --install` | `$plain-language-writing` 后接任务 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `python3 setup_skill.py claude --install` | `/plain-language-writing` 后接任务 |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | `python3 setup_skill.py hermes --install` | `/plain-language-writing` 后接任务 |

也可以手动复制整个 [plain-language-writing](skills/plain-language-writing/) 文件夹到对应的技能目录。默认分别是 `~/.agents/skills/`、`~/.claude/skills/`、`~/.hermes/skills/`。Windows 可将 `python3` 换成 `py -3`。多配置用户请核对预览路径。安装遇到同名目录会停止。

只想在 Claude Code 里试一次，可以从仓库根目录运行 `claude --plugin-dir .`，再用 `/plain-language-writing:plain-language-writing` 调用，无需复制文件。

## 想让每次提问都带上提醒

安装后可以点名调用，也可以由工具按描述选用。自动选择有遗漏的可能。想在每次提问时都提醒模型，可以另行启用本地脚本。它只取 [SKILL.md](skills/plain-language-writing/SKILL.md) 里以 `> ` 开头的第一行作为提醒。要改提醒，只需改本机已安装的这一行。

在 macOS 或 Linux 上运行下表的命令，查看为本机生成的配置。**命令只打印，不会替你改设置。** 先检查输出中的解释器和脚本路径，再把新增条目合入相应事件的数组。已有同名事件时追加一项，保留原来的条目。不要重复添加同一个脚本。

| 预览命令 | 默认配置文件 | 事件 |
| --- | --- | --- |
| `python3 setup_skill.py codex --hooks` | `~/.codex/hooks.json` | [UserPromptSubmit](https://learn.chatgpt.com/docs/hooks#userpromptsubmit) |
| `python3 setup_skill.py claude --hooks` | `~/.claude/settings.json` | [UserPromptSubmit](https://code.claude.com/docs/en/hooks#userpromptsubmit) |
| `python3 setup_skill.py hermes --hooks` | `~/.hermes/config.yaml` | [pre_llm_call](https://hermes-agent.nousresearch.com/docs/user-guide/features/hooks) |

新开会话，按宿主提示审阅脚本并决定是否信任。Hermes 可用 `hermes hooks list` 查看授权状态。把任务从 Hermes 交给 Claude Code 时，两个进程各读自己的设置。委派时只描述任务，不要复制整段提醒。Claude Code 的 [--bare 模式](https://code.claude.com/docs/en/cli-reference) 会跳过自动发现的个人配置。

脚本会在本机接收工具传入的事件数据。它不联网，不保存对话，不改项目文件。工具自身怎样处理会话取决于各自的设置。自动提醒只影响模型收到的指令，无法保证每次回答都符合要求。

**卸载或升级**　先删除自己添加的提醒条目，备份并移出对应技能目录中的 `plain-language-writing` 文件夹。升级时再安装新版。不要删除整个技能目录或清空其他设置。

## 参考资料

重说上一条的做法借鉴了 [pstack 的 `/bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md)。本 Skill 补上了“沿用上一条回复的语言”，避免把改写变成翻译。保留准确术语的例子也参考了 [pstack 的技术写作指南](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)。

[PrefEval，ICLR 2025](https://arxiv.org/abs/2502.09597) 研究了模型在多轮对话里遵循用户偏好的表现。回答前再提醒一次，在多项实验中有帮助。这里用同样的思路提醒模型，效果请用自己的任务比较。用词和术语的选择也参考了 [Google 技术写作指南](https://developers.google.com/tech-writing/one/words)。

[MIT 许可](LICENSE)
