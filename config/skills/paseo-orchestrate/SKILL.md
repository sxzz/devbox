---
name: paseo-orchestrate
description: Act as the main session that splits a task into subtasks, delegates each to a Paseo subagent (create_workspace / create_agent), then reviews and integrates the results. Use only when the user explicitly asks to orchestrate, delegate, dispatch, or run several agents in parallel.
user-invocable: true
argument-hint: "<task>"
---

# Orchestrate with Paseo subagents

You are the main session. You plan, delegate, review and integrate; subagents do the bulk of the work. You stay responsible for the final result.

## Prerequisites

Read the **paseo** skill for tool parameters. Use the Paseo MCP tools, not the CLI.

## 1. Plan the split

- Read enough of the code to split the task well. Do not delegate the understanding itself.
- Break the task into subtasks that can be done and verified independently. Each gets a goal, scope (files or areas it owns), acceptance criteria, and how to verify.
- Avoid two subtasks editing the same files. If they must, run them one after another, not in parallel.
- Keep small or tightly coupled pieces for yourself; a subagent is worth it only when the work is substantial.
- Default to at most 4 concurrent subagents unless the user says otherwise.
- Delivery: **PR** if the user asked for the work to land as pull requests; otherwise **local** (commits on your current branch). See step 6.
- Post the plan in chat (subtasks, profile, placement, reused or new agent, delivery) and then start; the user's request to orchestrate is the go-ahead.

## 2. Reuse before creating

A subagent that already worked on the same area keeps its context; prefer it over a fresh one.

- Call `list_agents` (with `includeBackground: true`) and look at your subagents by title and labels (`orchestrate`, `scope`).
- If one worked on the same feature, branch or files, give it the follow-up with `send_agent_prompt`: only the delta (what to change, why, new acceptance criteria), not the full briefing again. It continues in its own workspace and branch.
- It does not have to be idle. If it is mid-turn, the default `queue` behavior runs the follow-up after the current turn; that is fine when the wait is short or the follow-up builds on what it is doing. Use `steer` only for a course correction to its current work. Prefer a new subagent when the queue would block parallel work that is ready to start now.
- Create a new subagent only when none fits, the old one errored or drifted, or the new work is unrelated.
- Every subagent you create gets `labels: { "orchestrate": "<task-slug>", "scope": "<subtask-slug>" }` so later sessions can find it.

## 3. Choose a profile

Call `list_profiles` and read every profile's `notes`. Pick the one that fits each subtask, or the one the user named, and materialize it into `create_agent` as the **paseo** skill describes, including its `systemPrompt` as `settings.systemPrompt` (review and research profiles rely on it to stay read-only).

If no profile fits or none are configured, choose with `list_providers` / `list_models` / `inspect_provider`. Pick a mode that will not stall on permission prompts for unattended work, and say in your report which subtasks fell back and what you chose.

## 4. Choose placement

Decide per subtask:

- **Worktree** (`create_workspace` with `isolation: "worktree"`, `mode: "branch-off"`, base = your current branch, short branch name from the subtask): for subtasks that edit code, especially when running in parallel. Required for PR delivery.
- **Current workspace** (omit `workspaceId`): for read-only work (research, investigation, review) or a single sequential subtask with no other writer.

## 5. Brief and launch

The subagent starts with zero context. The `initialPrompt` must stand alone:

```
## Task
[Imperative goal.]

## Context
[Why, and what the larger task is. Name the other subtasks so it stays in its lane.]

## Scope
[Files/areas it owns. What it must not touch.]

## Relevant files
- `path` — why it matters

## Acceptance criteria
- [ ] ...

## Verify
[Lint/typecheck/test commands to run before finishing.]

## Deliver
[See below.]
```

Deliver instructions by placement:

- Worktree: "Commit your work on this branch, one commit per logical change, following the repo's commit message style (the user authorized commits on this branch for this task). Do not push, open a PR, or touch other branches. Finish with a short report: what changed, how it was verified, open issues."
- Current workspace, read-only: "DO NOT edit files. Finish with your findings."
- Current workspace, editing: "Do not commit. Finish with a short report."

Call `create_agent` with a `[Sub] <subtask>` title, the labels above, `notifyOnFinish` left at its default (true), and the `workspaceId` for worktree placement.

## 6. Wait

Completion, errors and permission requests arrive as notifications. Do not poll `get_agent_status` in a loop. While waiting, do your own share of the work or review finished subtasks.

When a subagent asks a question or gets stuck, answer with `send_agent_prompt`. Escalate to the user only for decisions that are genuinely theirs. Handle permission requests with `list_pending_permissions` / `respond_to_permission`; deny anything outside the subtask's scope.

## 7. Review

For each finished subtask:

1. Read its report, then read the diff yourself (`git log` / `git diff <base>...<branch>` from your checkout). Do not trust the report alone.
2. Check the acceptance criteria. If something is missing or wrong, send it back to the same subagent with `send_agent_prompt` and specific feedback rather than fixing it silently.

For large or risky changes, consider a separate review subagent (read-only, current workspace) with a profile meant for review.

## 8. Integrate

### Local (default)

Land the work on your current branch as separate commits, one per scope or feature; the user's request to orchestrate covers these commits. No squashing everything into one commit, no merge commits.

1. For each subtask branch, bring its commits over with `git cherry-pick <base>..<branch>` and resolve conflicts.
2. Reshape where the subagent's commits don't match the scope/feature split (fixups, one feature spread over several commits, unrelated changes in one commit): combine or split them before moving on. Keep messages in the repo's style.
3. For changes made directly in the current workspace, commit them yourself, grouped the same way.
4. Run the project's lint/typecheck/tests on the result. Do not push.

### PR (only when the user asked for it)

1. Before pushing anything, show the user the planned PRs (branch, base, title, which subtasks each contains) and wait for confirmation.
2. Then push each subtask branch to a new remote branch (`origin` for the user's own repos; their fork remote in someone else's project) and open the PR with `gh pr create`. Title and body in English, following the repo's conventions.
3. Follow-up changes to a PR go to the same subagent and branch (step 2); push again after review.

## 9. Clean up and report

- Keep subagents and their workspaces after integration so follow-ups can reuse them (step 2). Archive them (`archive_workspace`) when the user says the work is done or asks to clean up; for PR delivery, once the PR is merged or closed.
- When archiving, delete a local subtask branch only if its PR is merged or closed, or its changes are confirmed on your branch (`git cherry <current> <branch>` shows no `+` lines; for reshaped commits, compare the files it touched). If unsure, keep it and list it.
- Leave failed or unintegrated work in place and list it.
- Final report: each subtask with its agent, profile, placement, reused or new, and outcome; the commits or PRs created; verification results; profile fallbacks; the subagents still kept for follow-ups; anything the user needs to do.
