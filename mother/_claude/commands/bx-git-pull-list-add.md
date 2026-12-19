Append a pull list for this session's repos to AI-Outputs.org, so other hosts can pull them.

Use after the repos are committed and pushed (e.g. after =/bx-git-commit-walk=). The pull list
only helps another host once the commits are on the remote, so this command reads git, not
memory, and is run on its own, not as a step of the walk. Arguments: none, or repo paths to
list instead of this session's repos.

1. *The repos.* The repos this session changed, as =/bx-git-uncommitted-list= finds them, or the
   paths given. Use each repo's git top level. For each, from git: committed
   (=git status --short= clean) and pushed (=git rev-list --count @{u}..HEAD= is 0; say so if
   there is no upstream).

   *Proprietary repos are left out, and not named.* =AI-Outputs.org= is on the public BISOS side:
   anything written in it is published, so a pull line for a proprietary repo (an organization's
   private repo, such as the Session-Root itself when it is one) would leak its name and path.
   List only repos whose remote is a public BISOS remote. A repo that is proprietary, or that you
   cannot tell is public (a remote that is not a BISOS one, no remote), gets no link and *no
   line at all*, not even the plain "not pushed" line of step 3: leave it out of the entry and
   of the text you show, except to tell the user in your reply, outside the file, which repos
   you left out and why. When unsure, ask the user; never guess that a repo is public.

2. *The file.* The real path of the Session-Root's =AI-Outputs.org= link, then =git rev-parse
   --show-toplevel= and the remote of the repo that holds it: if that remote is not a public BISOS
   one (the link may lead into an organization's private repo), do not write there; ask the user
   which public =AI-Outputs.org= to use. No =AI-Outputs.org=: say so and stop; do not create one.

3. *The entry.* At the very end of =AI-Outputs.org=, a last top-level section titled with an org
   date tag, "* Pull On Other Hosts <YYYY-MM-DD Day>". If the file's last section is already
   such a section for today and not DONE, update it instead of adding another. It holds an entry
   in the file's shape: a =TODO= headline "Pull on other hosts --- <date>, session at
   <Session-Root>" with =:REPO: other hosts= and =:FOUND: <date>=, whose body has:
   - one line per repo that is committed *and* pushed, as an org link
     =[[bashRun:git -C <path> pull]] --- <remote head, short hash>=, with =<path>= under
     =/bisos/git/bxRepos/...= (the same on every BISOS host; never =/bxRepos/...=, a hand-made
     link a rebuilt host does not have), not the host's real path. The repo that holds
     =AI-Outputs.org= is listed too: the entry is committed and pushed with it, so link it last
     and say that;
   - a repo that other hosts do not have yet (created, or first cloned, this session): a clone line
     in place of its pull line, =[[bashRun:git clone <remote> /bisos/git/bxRepos/<path>]] --- <short
     hash>=, listed first and left out of the pull-all loop; say what depends on it (a link, an
     sbom), and put the step that uses it under "After the pull:";
   - a last line that pulls them all:
     =[[bashRun:cd /bisos/git/bxRepos && for d in <rel1> <rel2> ...; do git -C $d pull; done]]=;
   - a public repo committed but not pushed, not committed, or not under =/bisos/git/bxRepos=: a
     plain line saying so, with no link (for the last case, with its path, to pull by hand). A
     proprietary repo has no line (step 1);
   - then "After the pull:" (step 3a), when it has lines.
   Where =bashRun:= links are not defined they show as plain text naming the command.

3a. *After the pull.* What a host needs beyond =git pull=, worked out from git and PyPI, never from
   memory. Compare each listed repo from the commit the previous pull entry gave it (else the
   session's first commit there) to its remote head:
   - *A bisos-pip package* (it has =py3/pypiProc.sh=); its name from =py3/setup.py --name=:
     - a version newly on PyPI (=pip index versions <name>=), for hosts that run the PyPI copy:
       =[[bashRun:/bisos/venv/py3/bisos3/bin/pip install --no-cache-dir --upgrade <name>]] --- <ver>=;
     - =py3/bin/= scripts added, removed or renamed, or =requires= changed (a pull does not make
       new scripts): =[[bashRun:cd <path>/py3 && ./pypiProc.sh -i pkgReInstall edit /bisos/venv/py3/dev-bisos3]]=;
     - code changed but not released: a link into the package, where the user releases it with
       =pypiProc.sh= (skill =bisos-pip-release=):
       =not released: [[bashRun:pushd <path>/py3]] (<PyPI version> on PyPI) --- <what changed>, <commits>=;
     - module code only: no line (the editable install takes it with the pull).
   - *Other follow-ups* the diff calls for: a templates tree with commands or skills added,
     renamed or deleted (=aiActivityAssemble.cs -i assemblyUpdate=); an =.el= to reload in Blee;
     a CBM whose capability changed (re-materialize; name it, do not give the command to run it).
   Each as one line, with its repo.

4. *Hand over.* Show the entry and say which repo holds the file; the user stages it there with
   whatever else is waiting and commits. The user marks the TODO DONE once the other hosts have
   pulled. Never stage, commit or push yourself.
