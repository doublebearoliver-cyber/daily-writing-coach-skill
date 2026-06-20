# Daily Writing Coach Skill

一个面向泛写作新手和恢复写作者的 Codex Skill：帮助用户低压力开始每日写作、找题、处理模糊感受、完成最小版本、反馈草稿，并在需要时进行判断训练和发布适配。

This is a Codex Skill for gentle daily writing practice. It helps beginner and returning writers start small, discover topics from everyday life, review drafts, and adapt writing for public platforms.

## What It Helps With

- 不知道今天写什么
- 只有一点模糊感受，但说不清
- 今天很累，只想留下 50-100 字
- 有一个具体场景，想写成短文
- 有草稿，需要轻量反馈
- 想基于外部资料做判断训练
- 想把内容适配公众号或小红书

## Install

Clone this repository into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/doublebearoliver-cyber/daily-writing-coach-skill.git ~/.codex/skills/daily-writing-coach
```

Then start a new Codex session and ask:

```text
使用 $daily-writing-coach 陪我完成今天的30分钟写作。
```

## Update

```bash
cd ~/.codex/skills/daily-writing-coach
git pull
```

## Files

- `SKILL.md`: the Skill instructions
- `agents/openai.yaml`: UI metadata for Codex
- `LICENSE`: non-commercial license terms

## License

This project is source-available for non-commercial use under the PolyForm Noncommercial License 1.0.0.

Commercial use is not permitted without separate written permission from the copyright holder.

