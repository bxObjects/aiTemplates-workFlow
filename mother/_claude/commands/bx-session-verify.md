Before the user closes this session: verify that everything this session did is recorded and
committed. Report first; write nothing until the user agrees.

Scope: ONLY what this session changed --- the user has other tools for the whole host.

If this session taught anything that a skill or command should have known, =/bx-skills-improve=
comes first: its edits are repos this verify must then cover. Say so when it has not been run.

1. From this session's own record (the conversation, and its summary if compacted), list
   every directory you changed files in, resolved to its git top-level, and every change
   outside any repo (e.g. /etc/hosts, a venv). Say which you are unsure about rather than
   guessing. Do not trust memory for this: a compacted summary drops the odd one-line fix in a
   repo outside the activity (found 2026-11-14: a path fix in a shared tool, never walked). List
   the paths of every Edit and Write call in the session's transcript (the =.jsonl= under
   =~/.claude/projects/=, named in the compaction summary when there is one; =python3= over its
   =tool_use= entries, =input.file_path=), plus the files changed by Bash =sed -i=, redirects, or
   scripts that write files (a =python3= heredoc's =open(...).write=; found 2026-12-09: a skill
   edited that way was missing from the Edit/Write paths), and resolve each to its git top level *by its real path* (=readlink -f=): a symlinked file
   such as =AI-Outputs.org= belongs to the repo its target is in, not to the one holding the link.
   A repo found only that way goes on the list.
2. For each repo, check on disk --- not from memory:
   - AI-DevStatus.org reflects this session's work there (current state, what works, what is
     untested, decisions). A repo worked in without the AI files at all: say so.
   - AI-WorkPlan.org has Results for every TODO worked on, and states that are true.
   - README.org reflects user-visible changes (new commands, files, decisions).
3. Cross-references resolve: every TODO anchor cited (e.g. "palsWithBcm 1.4") exists where it
   is cited to be; file and repo pointers name things that exist.
4. Out-of-chain records have pointers: a decision written outside a repo's import chain has a
   one-line pointer in that repo's AI-DevStatus.org (AI-WORKFLOW.org: Documentation Outside
   The Import Chain).
5. Git: do what =/bx-git-uncommitted-list= does for the same repos --- staged, unstaged,
   untracked, unpushed --- including any commit order between repos. Also whether each repo is
   behind its remote (=git fetch=, then =git rev-list --count HEAD..@{u}=): another host may have
   moved the same files (AI-WorkPlan.org stage numbers, AI-DevStatus.org), so a repo that is behind
   is pulled with =git pull --rebase= before it is committed, not after a rejected push.
6. Report the gaps as a table: repo, file, what is missing. Mark each repo native or foreign
   (=aiActivity.cs -i activityReport --sessionRoot=<the session's working directory> <repo>=;
   AI-WORKFLOW.org, "The AI-Activities of a Session"): native repos are this session's own; a
   foreign one belongs to another AI-Activity Root, where another session may also have work. Then offer to fill them.
   If the user agrees, fill them; never stage, commit or push.
7. End with one line: either "nothing left --- you can close this session", or the remaining
   steps in order (fills, then the commits, e.g. via =/bx-git-commit-msg <repo>=). When repos are
   left to commit, offer =/bx-git-commit-walk=: it writes every commit message at once, then opens
   each repo in the user's editor in turn (with an opener configured; see that command).
