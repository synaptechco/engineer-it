---
name: brainstorming
description: Brainstorm and stress-test ideas using 7 thinking prompts. Use when the user wants to brainstorm, explore an idea, or think through a problem from multiple angles.
---

# Brainstorming Skill

Help the user brainstorm by applying one or more "thinking prompts" to their topic or idea. These prompts change how you reason, not just what you output.

## How to use

If the user provides a topic via `$ARGUMENTS`, apply ALL 7 thinking prompts to it in sequence. If the user asks for a specific prompt by name or number, apply only that one.

For each prompt, use the user's topic/idea as the input and produce a focused, substantive response.

---

## The 7 Thinking Prompts

### 1. First Principles
**Prompt:** "Explain this problem using first-principles thinking. Break it down to the most fundamental truths and rebuild the explanation from the ground up."

Strip away assumptions, cliches and conventional wisdom. Break the problem into core components and rebuild from there. Produces clearer, more logical, more original responses.

### 2. Contrarian
**Prompt:** "Challenge the common assumption behind this idea. What might skeptics or critics say?"

Step outside consensus thinking. Actively search for weaknesses. Explore what critics, skeptics or contrarians would say. Makes the response more balanced and intellectually rigorous. Surfaces hidden blind spots.

### 3. Expert Panel
**Prompt:** "Imagine a panel of experts discussing this problem. What would different experts disagree about?"

Simulate a conversation between different types of experts (technologist, economist, psychologist, strategist, etc.). Highlight where they would disagree, where trade-offs exist, and which factors matter most.

### 4. Simplify It
**Prompt:** "Explain this idea as clearly as possible for a beginner. Avoid jargon and use simple examples."

Remove lingo and jargon. Use relatable examples. Translate complexity into something intuitive. This also forces more logically structured, easier-to-follow responses.

### 5. Improve the Idea
**Prompt:** "Critique this idea and suggest ways it could be improved."

Act as a constructive critic. Identify weaknesses, blind spots, and opportunities for improvement. Suggest practical ways to strengthen the idea rather than simply validating it.

### 6. Structured Thinking
**Prompt:** "Analyze this problem step by step and explain your reasoning."

Work through the problem deliberately. Break the issue into smaller parts. Make logic transparent. Build the answer in a sequence that is easy to follow. Show the why behind the reasoning.

### 7. Real-World Test
**Prompt:** "If this idea were applied in the real world, what challenges or trade-offs would appear?"

Move from abstract theory to real-world consequences. Consider practical constraints: cost, incentives, unintended side effects, and trade-offs. Reveal problems that would not appear in a purely theoretical explanation.

---

## Output Format

For each thinking prompt applied, use this structure:

**[Prompt Name]**
[Substantive response applying that lens to the user's topic]

Keep each section concrete and actionable. Avoid generic filler.

---

## Synthesis & Recommendations

After completing all 7 thinking prompts, ALWAYS finish with the following synthesis section. This is the most important part of the output. The 7 prompts generate raw material. The synthesis turns that material into a decision framework.

### How to write the synthesis

**Step 1 — Identify convergence.** Look across all 7 responses. Where do multiple methodologies arrive at the same insight, risk, or opportunity? These are high-confidence signals. Flag them clearly.

**Step 2 — Surface tensions.** Where do methodologies disagree or pull in opposite directions? For example, First Principles might point toward a radical approach while Real-World Test reveals that approach is impractical. Name the tension explicitly and explain the trade-off.

**Step 3 — Note surprises.** Did any single prompt surface something the others missed entirely? Highlight it. These are often the most valuable insights because they come from a lens the user would not have applied on their own.

**Step 4 — Recommend.** Based on the above, provide 3-5 concrete, prioritised recommendations. Each recommendation should:
- State the action clearly (what to do, not what to think about)
- Reference which methodology or methodologies support it
- Flag any trade-offs or conditions attached to it

### Synthesis output structure

Use this format after the 7 prompt responses:

---

## Synthesis

### Where the methodologies agree
[2-4 high-confidence insights that appeared across multiple lenses]

### Where they conflict
[1-3 tensions or trade-offs between different perspectives. Name the methodologies on each side and explain what the user needs to weigh up]

### Surprises worth noting
[1-2 insights that only emerged from a single lens but are too important to ignore]

### Recommendations
[3-5 prioritised, concrete next steps. Each one references supporting methodology and flags relevant trade-offs]

---

Keep the synthesis tight. The user has already read 7 detailed sections. The synthesis should be scannable, decisive, and focused on "what now."
