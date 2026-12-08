# Brainstorming Skill for Claude Code

Stress-test any idea through 7 thinking prompts. Each prompt forces a different reasoning mode, then a synthesis ties it all together with prioritised recommendations.

## The 7 Prompts

1. **First Principles** - Strip assumptions, rebuild from fundamentals
2. **Contrarian** - What would skeptics or critics say?
3. **Expert Panel** - What would different experts disagree about?
4. **Simplify It** - Explain for a beginner, no jargon
5. **Improve the Idea** - Critique and suggest improvements
6. **Structured Thinking** - Analyse step by step, show reasoning
7. **Real-World Test** - What challenges or trade-offs would appear in practice?

After all 7 prompts, you get a **Synthesis** section: where the methodologies agree, where they conflict, surprises worth noting, and 3-5 concrete next steps.

## Install

```bash
git clone https://github.com/Keith-cclarity/brainstorming-skill.git ~/.claude/skills/brainstorming
```

## Usage

In Claude Code, type:

```
/brainstorming Should I pivot my SaaS from self-serve to enterprise sales?
```

Or just `/brainstorming` and describe your idea when prompted.

## Works with

- Claude Code (CLI and Desktop app)
- Any AI tool that supports custom instructions (paste the SKILL.md content as a system prompt)

## Author

Built by [Keith Teo](https://keithteo.ai). I run Claude Code workshops in Singapore.

## License

MIT
