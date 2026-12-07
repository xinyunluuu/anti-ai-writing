<p align="center">
  <img src="assets/cover.svg" alt="Anti-AI writing. The edit removes a claim about reliability. Median review time fell from 10 to 7 minutes in the pilot, and review accuracy was unmeasured." width="1040">
</p>

<h1 align="center">Anti-AI writing</h1>

<p align="center"><strong>Keep the claim. Cut the filler.</strong></p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#before-and-after">Example</a> ·
  <a href="skills/anti-ai-writing/SKILL.md">Read the skill</a> ·
  <a href="https://github.com/xinyunluuu/anti-ai-writing/releases">Releases</a> ·
  <a href="README.md">简体中文</a>
</p>

Anti-AI writing is a writing skill for academic papers, research reports, and analytical prose. It grew out of editing Chinese-language research drafts. Use it to trim AI-like filler, preserve an author's voice, and keep claims proportional to the evidence. It works with Chinese and English drafts and follows the requested language, terminology, and citation style.

## Before and after

**Before**

> The pilot shows that the new workflow makes reviews faster and more reliable. Median review time fell from 10 to 7 minutes. We did not measure review accuracy.

**After**

> Median review time fell from 10 to 7 minutes in the pilot. We did not measure review accuracy.

This example uses fictional pilot data. The edit leads with the measured change, drops the claim about reliability, and keeps the limit on what the pilot measured.

## What you can ask it to do

| Starting point | What to ask for |
| --- | --- |
| A paragraph full of generic phrasing | Cut filler and reconnect the sentences that carry the argument |
| A co-authored draft that needs a light edit | Revise the specified passage and preserve its structure, citations, and figures |
| A results table and a conclusion | Check denominators, baselines, and the direction of comparisons |
| A Chinese draft and its English translation | Flag missing qualifications, extra claims, or inconsistent terms |
| An outline and source notes | Draft around the reader's question and place evidence next to the claim it supports |

## Install

Send this in a Codex chat:

```text
$skill-installer install https://github.com/xinyunluuu/anti-ai-writing/tree/main/skills/anti-ai-writing
```

Invoke it with `$anti-ai-writing`. Restart Codex if the skill doesn't appear. [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)

For manual installation, copy the entire [`skills/anti-ai-writing`](skills/anti-ai-writing) folder to `~/.agents/skills/` or your project's `.agents/skills/` directory.

### Try these prompts

```text
Use $anti-ai-writing to lightly edit this results paragraph. Keep the table reference, numbers, and scope of the conclusion. Return the revised paragraph.
```

```text
Use $anti-ai-writing to compare these English paragraphs with my Chinese draft. Flag any claims, qualifications, or baselines that changed in translation.
```

## Credits and feedback

The skill draws on Adkid-Zephyr's discussion of defensive writing, Humanizer's checks for formulaic phrasing, and writing resources from GitLab and SoSy-Lab. [Anti-defensive Writing](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) · [Humanizer](https://github.com/blader/humanizer) · [GitLab style guide](https://docs.gitlab.com/development/documentation/styleguide/language/) · [SoSy-Lab writing resources](https://gitlab.com/sosy-lab/doc)

The cover's before-and-after layout was inspired by [Academic Humanizer](https://github.com/AIScientists-Dev/academic-humanizer).

If you have a short example you can share publicly, include the original text and the edit you expected. [Open an issue](https://github.com/xinyunluuu/anti-ai-writing/issues/new)
