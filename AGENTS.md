# AGENTS.md

<!-- ai-workflow:start · managed by victorzw895/ai-workflow (templates/repo-AGENTS.md). Edit it there, not here. -->
## AI workflow and project status

This repo follows **ai-workflow**: https://github.com/victorzw895/ai-workflow (private; read it with `gh`).

- Before any work, read its `AGENTS.md` and follow it:
  `gh api repos/victorzw895/ai-workflow/contents/AGENTS.md -H "Accept: application/vnd.github.raw"`.
  Fetch the phase cards, templates and policies it points to the same way (same command, other path).
  If `~/ai-workflow` exists on this machine, you may read it there after `git -C ~/ai-workflow pull`.
- Status, todos and progress live in this repo's GitHub issues. Todo = issue. Status = open/closed plus label
  `in-progress` or `needs-boss`. Progress = milestone. Work = PR that says `Closes #N`. No Projects board.
- Read status live (`gh issue list`, `gh pr list`). Give links and the time you read it.
  Never report status from memory, a board or a local copy.
- Find an issue before you create one. Create a missing label when you first need it (`gh label create needs-boss`).
- Context: `CONTEXT.md`. Decisions: `docs/adr/`. Full rules: `policies/github-status.md` in ai-workflow.
<!-- ai-workflow:end -->
