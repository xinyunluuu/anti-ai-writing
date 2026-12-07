<p align="center">
  <img src="assets/cover.svg" alt="Claim &amp; Quill. Keep the claim. Cut the filler." width="1040">
</p>

<h1 align="center">见笔 · Claim &amp; Quill</h1>

<p align="center"><strong>把观点写清楚，把证据留在句子里。</strong></p>

<p align="center">
  <a href="#安装">安装</a> ·
  <a href="#改写示例">改写示例</a> ·
  <a href="skills/claim-and-quill/SKILL.md">查看 Skill</a> ·
  <a href="https://github.com/xinyunluuu/claim-and-quill/releases">版本</a> ·
  <a href="README.en.md">English</a>
</p>

见笔是一套从中文论文改稿中整理出来的写作 Skill，适合论文、研究报告和其他需要用证据说明观点的文章。它把「去 AI 味」落到可编辑的地方：删空泛套话和预设辩解，修好段落衔接，让结论和证据的强度相称。中英文稿都能用。

## 改写示例

**原稿**

> 我们引入规则校验，显著提升了系统的可靠性。当然，这并不意味着系统在所有场景下都能稳定运行。

**改写**

> 在同一组 60 个测试样例上，加入规则校验后，通过数从 39 个升至 48 个。两种设置各运行一次。

这个示例使用假设数据。通过数和比较基准让读者能核对改进幅度，「各运行一次」交代了结果的测量范围。

## 适合怎么用

| 你手里有什么 | 可以让见笔做什么 |
| --- | --- |
| 一段有点像套话的稿子 | 找出没有提供事实的句子，接好删改后的段落 |
| 一篇只想微调的合稿 | 按指定范围润色，保留结构、判断、引用和数字 |
| 一张结果表和一段结论 | 核对分母、基准和比较方向，把结论收在证据支持的范围内 |
| 中文原文和英文稿 | 逐段核对术语、数字和主张，标出翻译中新增或丢失的意思 |
| 提纲、材料或文献笔记 | 围绕读者需要理解的问题组织正文，把证据放在相应判断旁 |

## 安装

在 Codex 对话里发送：

```text
$skill-installer install https://github.com/xinyunluuu/claim-and-quill/tree/main/skills/claim-and-quill
```

安装后，用 `$claim-and-quill` 调用。如果列表没有刷新，重启 Codex。[Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills)

也可以手动复制整个 [`skills/claim-and-quill`](skills/claim-and-quill) 文件夹到 `~/.agents/skills/`，或者复制到项目的 `.agents/skills/`。

### 可以直接发给 Codex 的指令

```text
用 $claim-and-quill 润色下面这段结果。只改这段，保留表号、数字和结论的适用范围，直接给净稿。
```

```text
用 $claim-and-quill 按中文原文审阅这三段英文。指出哪里多加了主张、漏掉限定，或改变了比较基准。先给意见，保留原稿。
```

## 参考与反馈

见笔参考了 Adkid-Zephyr 对预设辩解的讨论、Humanizer 对机械套话的检查方式，以及 GitLab 和 SoSy-Lab 的写作资料。[Anti-defensive Writing](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) · [Humanizer](https://github.com/blader/humanizer) · [GitLab 写作指南](https://docs.gitlab.com/development/documentation/styleguide/language/) · [SoSy-Lab 写作资料](https://gitlab.com/sosy-lab/doc)

欢迎在 Issues 分享可公开的短句、期望的改法，或中英改稿中丢失原意的例子。[提交反馈](https://github.com/xinyunluuu/claim-and-quill/issues/new)
