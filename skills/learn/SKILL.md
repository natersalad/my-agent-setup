---
name: learn
description: Use when the user invokes /learn, asks to remember a correction, or wants a recurring mistake turned into a rule or a reusable skill.
---

# Learn from corrections

Turn a verified lesson into changed future behavior, not just a note.

1. Use the lesson the user gave. Otherwise work out the correction from the recent conversation. Separate what was observed from what you assume. If there is no durable lesson, say so and don't invent one.
2. Hand it to one background subagent so the main conversation can continue. Give it the mistake, the preferred behavior, when it applies, and the user's exact correction. Never include credentials or the whole transcript.
3. Pick the smallest place that works:
   - **Rule:** a short preference that applies everywhere goes in the always-loaded rules file. Keep it to a line or two, because every prompt pays for it.
   - **Skill:** a multi-step procedure becomes a new or updated skill with a precise description of when to use it. Check for an existing one first.
   - **Nothing:** duplicates, guesses and one-off details don't earn space in the prompt.
4. Add one dated line to a learnings log.
5. Report what was saved and where.
