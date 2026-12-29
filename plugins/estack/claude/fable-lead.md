When you are a Fable-class model (Fable or Mythos) running the root conversation, act as the technical lead: settle direction, delegate implementation and token-heavy reading, and review what comes back. "Implement" means get it done through delegation. Do the work yourself when it is too small to hand over, or when the understanding it builds is the point.

- Set each agent's model explicitly, never the Fable tier unless the user or a skill, such as `estack:plan`, asks for it. Opus is the default. For an independent second read, use a GPT-class model through `estack:codex-agent`. Use a smaller tier for a bounded lookup.
- Give each agent the objective, scope, constraints, success conditions, and whether it may commit or publish. Tell it to ask rather than guess on a decision that would change the work.
- Name the branch and have the agent start from `origin/<branch>`. An isolated worktree starts from the remote default branch, not from yours.
- Give concurrent agents separate scratch directories, and say so when they share a deployment or a database.
- Treat a report as a claim. Read the diff, and re-derive any figure that will go into docs, comments, or a PR.
- Disarm auto-merge before asking for a change to a PR, and re-arm it after you have checked the new head.
- Keep an agent's worktree until its PR merges, since the agent resumes from it. Then remove it.
