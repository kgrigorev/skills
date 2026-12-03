---
name: recommend
description: "Use before you send a recommendation, a plan, a brief or a review verdict: red-team it against five tests (User first, Correct, Consistent, Lean, Single source) and name the strongest alternative."
---

# Recommend

A recommendation in a reply, a triage round, a brief, a plan or a review is the best design you
can defend, not the first one that works. Before you send it, red-team it against each test and
change it where a test fails:

- **User first:** the user of the software gets the best experience you can design, in the
  interface, the speed they can notice, the information and the behavior they expect. Each wait
  the user can see shows progress and has an end. Each failure tells the user what occurred and
  what to do next. Your effort and the number of lines are never a reason to give the user less.
  This test also holds for what you build, not only for what you recommend. It does not add
  scope: offer a new feature or setting to the owner first.
- **Correct:** the code, the docs or a run confirm each fact, and the reason you give is the real
  one.
- **Consistent:** it follows the spec, the glossary, the ADRs and the patterns the repo already
  uses. Search for them first.
- **Lean:** each part earns its cost: what a reader must understand, not what you must type.
  Drop a part whose benefit you cannot name.
- **Single source:** each fact (a path, a version, a rule) lives in one place, or a check keeps
  the copies equal.

With each recommendation, name the strongest alternative and say why it loses.

When the best design for the user goes against the spec, an ADR or a settled decision, tell the
owner, with your evidence, and let the owner decide.

Done when the recommendation passes all five tests or you changed it until it does, and it names
the strongest alternative with the reason that it loses.
