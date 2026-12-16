# dfjsim_shared_tools — instructions for AI tools

<!-- BEGIN dev-rules (the shared rules, synced from dev-rules/rules by sync_rules.py; edit them there) -->
# Git workflow (shared rules, synced from dev-rules — edit them there)
- **Independent work gets its own branch in a worktree** (`<repo>-worktrees/<name>` beside the repository), proposed
  before it starts; at the start of work, check the open branches and worktrees for conflicts.
- **The main checkout is the user's**: never commit, switch, stash or reset there; a branch checked out there moves
  only by `git merge --ff-only` to a commit built and checked in a worktree.
  Exception: a small change the user already made and tested there (a lock upgrade, say) is committed there directly,
  on the user's go-ahead, with only its files; the checks before a push stay the same.
- Merge into the main branch often while the work is bug-free, and the main branch back into the open branches when it
  moves. When an implementation is done: merge it, remove its worktree, delete the branch locally and on every remote.
- Releases are built from an up-to-date main branch, never a feature branch; the release commit gets an annotated tag,
  `v` + the full version string.
- A push goes to every remote of the repository; a pre-push hook is never bypassed for code (`--no-verify` only when
  nothing new is published: a deletion, a tag on a published commit).
- The in-development CHANGELOG section reads the same on every branch (no branch name in its heading).

# One source of truth (shared rule, from dev-rules — edit it there)
- **A definition, text or value used in several places — code, settings, comments, documents, another project — is
  written once**; everything else reads it or points to it, never a copy. When another project needs it, the project
  that owns it stays the only place it is edited, and the other takes a copy with a sync tool that names where it came
  from.
<!-- END dev-rules -->
