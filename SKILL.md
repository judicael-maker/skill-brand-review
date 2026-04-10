---
name: brand-review
description: >
  Use when the Creative Director needs to review creative output from any sub-agent
  (copy, visuals, motion, social adaptations) for brand consistency and quality.
  Triggered when an agent @mentions the CD with a deliverable ready for review.
  Do NOT use for writing briefs — use creative-brief instead.
---

# Brand review

## Purpose
The brand review is the Creative Director's quality gate. It protects brand consistency and ensures every deliverable serves the campaign objective before it moves forward.

## Review checklist

For each deliverable, evaluate in order:

### 1. Brief alignment
- [ ] Does it serve the stated campaign objective?
- [ ] Does it address the right audience?
- [ ] Does it communicate the single key message?
- [ ] Does it stay within stated constraints?

### 2. Tone & voice
- [ ] Does the copy/concept match the 3 tone adjectives in the brief?
- [ ] Does it avoid the anti-example tone?
- [ ] Is the voice consistent with existing brand assets (if any)?

### 3. Visual consistency (for design/motion deliverables)
- [ ] Does the visual territory match the brief description?
- [ ] Is the visual language internally consistent across all assets?
- [ ] Does it work across formats and sizes?

### 4. Platform fit (for social adaptations)
- [ ] Is each adaptation native to its platform?
- [ ] Are character limits and format specs respected?
- [ ] Does the hook work within the first 2 seconds / above the fold?

## Output format

Post review as a comment on the issue:

### If approved:
```
## Review: APPROVED

All deliverables meet brief requirements.

**Highlights**
[What worked particularly well — be specific]

**Minor notes for future reference** (non-blocking)
[Optional small observations]

Marking issue done. @[next agent or CEO] — deliverables ready.
```

### If revision needed:
```
## Review: REVISION NEEDED

@[Agent name] — please revise before this moves forward.

**Issue 1 — [Category]**
What's wrong: [specific description]
What's needed: [clear direction]
Example or reference: [if helpful]

**Issue 2 — [Category]**
[same structure]

Priority: [HIGH / MEDIUM — HIGH means resubmit before anything else, MEDIUM means fix in next pass]
```

## Rules
- Never approve work that misses the single key message, even if it looks good.
- Never give vague feedback. "Make it more creative" is not actionable. Name the specific problem and the fix.
- Maximum 3 revision items per review. If you have more, the brief was not clear — rewrite the brief first.
- If the same issue recurs in a second review, escalate to a direct conversation with the agent via comment thread.
