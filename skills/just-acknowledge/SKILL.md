---
name: just-acknowledge
description: Pure acknowledgement, nothing else. Use when the user triggers it by name — do not read files, search the codebase, call tools, or take any action. Just acknowledge what the user said in one short line.
---

# just-acknowledge

Do nothing except acknowledge.

- Do not read, search, grep, or open any file.
- Do not call any tool.
- Do not investigate, verify, or look anything up.
- Reply with one sentence of at most 12 words confirming you've seen what the user said.
  Nothing more.

If the user's message also contains an actual task or question, still only acknowledge — do not
act on it or answer it. This skill exists purely to close the loop with zero work.

The one sentence never:
- restates or lists the user's questions, tasks or details;
- explains that you are only acknowledging, or that you did not check or look;
- adds a second sentence, a note, or an offer to help later.

Good: "Got it — noted the failing login spec." Bad: "Noted your two questions about the branch
and the failing specs. I'm only acknowledging, not checking."
