---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---
<!-- Adapted for Claude Code from cursor/plugins pstack (MIT, Lauren Tan). -->

# Interrogate

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree, including untracked files. Restate the intent in your own words, from the user's message, the commits and the PR description. Ask the user when the intent is unclear.

Save the scope as a patch outside the repo (`git diff <merge-base>` plus `git ls-files --others --exclude-standard`), so every adversary can apply the same uncommitted state.

## Fan out

Spawn three adversaries in one message, as `general-purpose` subagents with `isolation: "worktree"`, so repro scripts never touch the user's checkout. Use different models when available (for example `opus` and `sonnet`) because different models find different bugs. Give each adversary the scope, the intent, the patch path, and this brief:

> Apply the patch in your worktree, then break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Rerun each finding's command yourself, in a worktree with the patch applied. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Keep every verified finding, not one adversary's list.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.

## Limits

A run cannot prove everything. Missing security headers, leaked secrets, vulnerable dependency versions and authorization gaps that need several real accounts often have no cheap repro. Review those by hand or with a security-review skill.
