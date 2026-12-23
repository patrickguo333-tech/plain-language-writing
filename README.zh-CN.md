# Plain Language Writing

[English](README.md) · 简体中文

**“没听懂，换个说法。”**

在 Claude Code 或 Hermes Agent 中用 `/lost`，在 Codex 中用 `$lost`。

**Beta 0.4.0** · 只发命令，重写上一条回复。后面附上原文，就改你给的那段。中文、英文用同一套规则，先把答案讲清楚，再检查条件、数字和例外有没有漏。

| 你想要什么 | 怎么用 |
| --- | --- |
| 把刚才的中文或英文说得简单点 | `/lost` |
| 一份通知有中英两段，两段都要改 | `$lost` 后面附上原文，两种语言都保留 |
| 把一段内容写成两个版本 | `/lost 先给中文，再给英文。` |
| 英文保持英文，接口名原样保留 | `$lost 讲简单点，保留 refund_status。` |

## A/B 实测

**“我又点一次支付，会扣两次钱吗？”** 已知同一订单在 10 分钟内重复点击只扣一次。超过 10 分钟，系统先查银行结果。查不到结果就提示稍后再试。材料没说支付失败后会不会重新扣款。

**没用 `/lost`，Hermes Agent 这样回答（节选两处）**

> 您好，请放心，一般不会重复扣款。
>
> 已成功就不会再扣，未成功才会重新扣款

**用了 `/lost`，同一个模型这样回答（全文）**

> 10分钟内重复点击支付，同一订单只扣一次款。
>
> 超过10分钟再点，系统会先到银行查这笔订单的结果，查不到时会提示您稍后再试。

第一版替客服加了“未成功才会重新扣款”这条规则。第二版在第一句就说清楚了什么情况下只扣一次。

| 核对的内容 | 没用 Skill | 用了 `/lost` |
| --- | ---: | ---: |
| 第一句同时说清“同一订单”和“10 分钟内” | 1/3 | **3/3** |
| 用另一种语言提要求时，改写仍沿用原文语言 | 1/4 | **4/4** |

<details>
<summary>展开看英文改写实例和测试方法</summary>

**用中文让它改一段英文。** 我们先让 Codex 复述下面的通知，再对它说“说人话。”

> Requests received prior to noon on a business day will undergo review on the date of receipt. The time of completion remains undetermined.

**没用 Skill**，Codex 把通知翻译成了中文。

> 工作日中午 12 点前收到的申请，我们当天就开始审核。具体什么时候能审完，还说不准。

**用了 `$lost`**，它保留英文，把通知改得更好懂。

> If we receive your request before noon on a business day, we’ll review it that day. We don’t yet know when we’ll finish.

**测试方法**　我们比较了早先没加载 Skill 时和使用 Beta 0.4.0 时的回答。同一工具前后用相同的模型和题目，每组各取一次。

支付题用的是 Codex（`gpt-6.3-astra`）、Hermes Agent（`glm-5.3-flash`）和 Claude Code Desktop（`deepseek-v4-1-flash-261214`）。Codex 两次都写全了条件。语言题由 Codex 和 Hermes 各做两道，一道中文，一道英文。共 4 组，只看是否保留原文语言。

**只发命令，能改写上一条吗？** 这项单独比较新旧版本。Codex 和 Hermes 各试了中文、英文和中英双语三种回复。0.3.0 版有 4/6 次直接改写，0.4.0 版有 6/6 次。旧版的两次例外都出在 Hermes，一次照抄原文，一次又问要改哪段。

**模型自己会加保证吗？** 我们固定 `glm-5.3-flash`，用同一道支付题另外测了三组。只把题目发给模型，3/3 次开头就保证不会重复扣款。通过 Hermes 提问也是 3/3 次。通过 Hermes 加上 `/lost` 后是 0/3 次。即使没有 Hermes 的对话指令，模型也可能自己补上保证。

优化 Skill 时用过这些题。样本很小，结果只代表这批回答。给客户发承诺前，仍要核对适用条件。

</details>

## 不安装也能试试这句话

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

**升级到 0.4.0**　旧版技能文件夹可能叫 `plain-language-writing` 或 `shuo-ren-hua`。先把你安装过的旧版移出技能目录并备份。如果曾添加自动提醒，只移除对应的旧条目。装好新版后按需重新生成提醒。安装脚本不会自动替换旧目录。

从 GitHub 的 **Code → Download ZIP** 下载并解压。在含有 `setup_skill.py` 的目录里打开终端。选你用的工具，执行对应的一行。脚本使用 Python 3.9 或更高版本的标准库。去掉 `--install` 可以先看目标路径。

| 工具 | 安装命令 | 在新会话中试用 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `python3 setup_skill.py codex --install` | `$lost` 后接任务 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `python3 setup_skill.py claude --install` | `/lost` 后接任务 |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | `python3 setup_skill.py hermes --install` | `/lost` 后接任务 |

也可以手动复制整个 [lost](skills/lost/) 文件夹到对应的技能目录。默认分别是 `~/.agents/skills/`、`~/.claude/skills/`、`~/.hermes/skills/`。Windows 可将 `python3` 换成 `py -3`。多配置用户请核对预览路径。安装遇到同名目录会停止。

只想在 Claude Code 里试一次，可以从仓库根目录运行 `claude --plugin-dir .`，再用 `/lost:lost` 调用，无需复制文件。

## 想让每次提问都带上提醒

安装后可以点名调用，也可以由工具按描述选用。自动选择有遗漏的可能。想在每次提问时都提醒模型，可以另行启用本地脚本。它只取 [SKILL.md](skills/lost/SKILL.md) 里以 `> ` 开头的第一行作为提醒。要改提醒，只需改本机已安装的这一行。

在 macOS 或 Linux 上运行下表的命令，查看为本机生成的配置。**命令只打印，不会替你改设置。** 先检查输出中的解释器和脚本路径，再把新增条目合入相应事件的数组。已有同名事件时追加一项，保留原来的条目。不要重复添加同一个脚本。

| 预览命令 | 默认配置文件 | 事件 |
| --- | --- | --- |
| `python3 setup_skill.py codex --hooks` | `~/.codex/hooks.json` | [UserPromptSubmit](https://learn.chatgpt.com/docs/hooks#userpromptsubmit) |
| `python3 setup_skill.py claude --hooks` | `~/.claude/settings.json` | [UserPromptSubmit](https://code.claude.com/docs/en/hooks#userpromptsubmit) |
| `python3 setup_skill.py hermes --hooks` | `~/.hermes/config.yaml` | [pre_llm_call](https://hermes-agent.nousresearch.com/docs/user-guide/features/hooks) |

新开会话，按宿主提示审阅脚本并决定是否信任。Hermes 可用 `hermes hooks list` 查看授权状态。把任务从 Hermes 交给 Claude Code 时，两个进程各读自己的设置。委派时只描述任务，不要复制整段提醒。Claude Code 的 [--bare 模式](https://code.claude.com/docs/en/cli-reference) 会跳过自动发现的个人配置。

脚本会在本机接收工具传入的事件数据。它不联网，不保存对话，不改项目文件。工具自身怎样处理会话取决于各自的设置。自动提醒只影响模型收到的指令，无法保证每次回答都符合要求。

**卸载或升级**　先删除自己添加的提醒条目，备份并移出对应技能目录中的 `lost` 文件夹。升级时再安装新版。不要删除整个技能目录或清空其他设置。

## 参考资料

重说上一条的做法借鉴了 [pstack 的 `/bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md)。原文有中英两段时，本 Skill 会分别改写，保留两种语言。保留准确术语的例子也参考了 [pstack 的技术写作指南](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md)。

[PrefEval，ICLR 2025](https://arxiv.org/abs/2502.09597) 研究了模型在多轮对话里遵循用户偏好的表现。回答前再提醒一次，在多项实验中有帮助。这里用同样的思路提醒模型，效果请用自己的任务比较。用词和术语的选择也参考了 [Google 技术写作指南](https://developers.google.com/tech-writing/one/words)。

[MIT 许可](LICENSE)
