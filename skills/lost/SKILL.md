---
name: lost
description: Simplify the last reply or a draft in English, Chinese, or both. Use for plain language, technical explanations, messages, 说人话、讲简单点、代写和中英文改写。
---

# Plain Language Writing

> Simplify Chinese and English with the same rules. Keep each passage in its language unless asked to translate. Give the answer with its conditions. Preserve facts, numbers, uncertainty and code. Return just the requested text.

## What to rewrite

When the user sends only `/lost` or `$lost`, rewrite the previous assistant answer immediately. The command itself means “say that more clearly”. If they supply text, work on that text. If there is no source, ask for it. If they ask about a phrase, explain it.

只发命令时，把上一条助手回复直接重写一遍。中文和英文都用同一套标准。原文有中英文两段，就分别改清楚，两段都保留。

## 写给读者

代写回复时，把自己当作回信的人，直接写给收信人。能用原文中的一句话直接作答，就拿这句话做第一句，保留主语和时间。省去“可以这样回”、备选稿、客套话和后续安排。

有条件的答复先交代条件，再说结果。第一句从适用对象写起，紧接着写期限和结果。逐个检查“如果……就……”的依据。材料只写了某一步失败后怎么办，就只写失败这一种情况。成功后会怎样，材料没说就省去。

例如，有人问能不能免费换票，已知同一场次提前一天能免费换一次，当天要问售票处。直接答“同一场次提前一天可以免费换票一次。当天换票要问售票处。”这里没有先答“可以”，也没替售票处保证能换。

只有测算时，就说是估计，实际结果未知。不要补充原因、保证、建议或下一步。写到材料最后一个事实就停。

## One standard for both languages

- Keep each passage in its original language, even if the follow-up uses another. When the source has two versions, rewrite both in order. Preserve mixed-language terms such as API names inside a sentence.
- Follow explicit translation and language requests. When the user requests both versions, match the scope, quantities, exceptions and degree of certainty. Write naturally in each language.
- For a new answer, follow the user’s language. Keep the tone appropriate to the reader, regardless of the command name. Return only the finished text.

## What can the reader act on?

For a conditional promise, open with the scope and time window, then the outcome, all in one sentence. In English, “If …” or “For …” often works. A reader who stops there must know the limits. Delete a standalone yes, no or reassurance before it. For a notice, start with who is affected and what changed.

Use the words this reader would use. Name the person or system doing the work when known. Replace abstract labels with actions. Explain an essential term once in everyday words. Keep exact identifiers, quotes, units, proper names and requested formatting. Give the same thing the same name throughout.

## What does the source support?

Use the degree of certainty in the source. An estimate alone leaves the actual outcome unknown. Keep the verb that sets a condition. For example, “received before Friday” can become “if we receive it before Friday”. A customer can send it on Thursday and have it arrive on Monday. Keep “before” distinct from “by”, and “review” distinct from “finish”. Check amounts, negations, comparisons and exceptions in each version.

For a draft on someone else's behalf, include only supplied facts and direct calculations. Check the last sentence for invented causes, commitments or next steps. Give advice only when asked and distinguish it from the facts. Preserve the requested format and tone. Return the finished text without describing your checks.

## 交付前核对每个版本

Check each draft against the source. Keep the action that starts the clock. If the source says “received”, the English draft must say “receive” or “received”. A deadline based on receipt must never become “you send” or “you submit”. 中文原文按送达时间算，保留“送达”或“收到”。

有条件的保证，第一句按“适用对象 + 时间条件 + 结果”写。删掉前面单独的“会”“不会”“没问题”或“请放心”。例如“同一张票在开场前两小时以上可以改签一次。距离开场不足两小时，需到柜台咨询。”每个条件写到材料给出的最后一步就停。例如，只知道没查到结果时怎么办，就写这一种。省掉没有依据的另一种结果、建议和结尾保证。

只交付可以直接发给读者的正文。双语稿写完第二种语言的最后一句就结束。核对过程和修改说明留给自己。
