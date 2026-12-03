---
name: a-question-is-not-an-order
description: "\"Why does X wait for me?\" from the maintainer asks for an answer, not for the merge; answer first, then ask"
metadata:
  type: feedback
---

When the maintainer asks "why does this pull request wait for me?", the answer is an answer. It is
not the order to merge, close or change anything.

**Why:** A Renovate pull request for one of our own packages was green and waited. The maintainer
asked why it waited for him. The session took the question as a go and merged at once. The merge
itself was allowed, but the maintainer had only wanted to understand the state: "You did not have
to merge it right away."

**How to apply:** Answer the question with the facts (what the pull request waits for, which rule
holds it). Then ask whether you should act. Act without asking only where a rule already allows
it, and say which rule that is.
