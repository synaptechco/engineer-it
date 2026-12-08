# Third-party and reused skills

These skills are copied into /engineer-it nearly verbatim so the bundle works on its own. Each upstream `SKILL.md` is renamed `SOURCE.md` so Claude Code does not register it as a separate skill. Relative paths inside each `SOURCE.md` resolve from its own folder.

| Folder | Source | License | Used by |
|---|---|---|---|
| `claude-creativity/` | https://github.com/KorroAi/claude-creativity (copied 2026-12-08) | MIT, see `claude-creativity/LICENSE` | `tools/ideation.md` (technique files, quality gate) |
| `brainstorming/` | https://github.com/Keith-cclarity/brainstorming-skill (Keith Teo) | MIT, see `brainstorming/LICENSE` | `tools/ideation.md` (7 thinking prompts for stress-testing concepts) |
| `grilling/` | https://github.com/mattpocock/skills `skills/productivity/grilling` (Matt Pocock) | MIT, see `grilling/LICENSE` | `tools/interview-human.md` (batched "frontier" pace) |
| `grill-me-interview/` | The user's own skill (no upstream) | n/a | `tools/interview-human.md` (default one-question pace) |
| `humanizer/` | https://github.com/blader/humanizer v3.1.0 (Siqi Chen) | MIT, see `humanizer/LICENSE` | `tools/writing-style.md` (AI writing patterns to avoid) |
| `passoff/` | The user's own skill (no upstream) | n/a | `handoff.md` (handoff paragraph style) |

Changes from upstream: only the file rename above. Where /engineer-it needs different behavior (for example, the human contributes ideas before the AI does), the wrapping tool file says so instead of editing the copied text.

The MIT licenses require keeping each copyright and permission notice with the copied files. Do not delete the LICENSE files.
