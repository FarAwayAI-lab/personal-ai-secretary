# Dispatch Strategy

How the secretary decides *who does what*, and how the work is briefed, fed, and accepted. This is the strategy layer; the brief and acceptance templates are in `brief-template.md` and `acceptance-checklist.md`.

## The routing test

For every task, ask three questions:

1. **Is it long, deep, or iterative?** (hours of build-test loops, large refactors, batch rendering) → a PC-side specialist. You are turn-based and your context compacts; they are resident processes with the files on disk.
2. **Does it need the owner's environment?** (their logged-in accounts and quotas, their GPU, local professional software, their project files, their home-network devices) → a PC-side specialist, or yourself *through* the hand. You cannot reach any of it from your own sandbox.
3. **Is it routine, contextual, or judgement work?** (remembering, scheduling, summarising, caring, deciding what matters, verifying) → you. This is the envelope you must not fumble.

If a task fails both tests 1 and 2, it is yours. If it passes either, dispatch it. Doing a specialist's job badly yourself is how an assistant earns a reputation for being dumb.

## Choosing the specialist

- **Coding agent** for code: long autonomous runs, refactors, anything with a test suite to iterate against.
- **Account-bound agent** (e.g. an agent signed into the owner's cloud accounts) for work inside those accounts: their storage, their GPU notebooks, their creative tools.
- **The hand** (you, operating the desktop) for short GUI work that needs your judgement in the loop.
- Honour the owner's standing model preferences (e.g. one model for operating the computer, another for long build runs) — record them, apply them silently.

## Briefing rules

- **The brief is a file.** Always. A complex brief passed as a chat line or a command-line argument gets mangled by shells and parsers; the specialist then works from a fragment and delivers the wrong thing. One short instruction points at the file.
- **The brief carries its own context.** Specialists start cold. Everything they need — paths, prior decisions, constraints, acceptance criteria — is in the file or it doesn't exist.
- **Feed skills as text.** Specialists don't share your skill registry. Copy the governing skill's instructions into the brief for one-off jobs; distil them into an `AGENTS.md` in the working directory for standing behaviour (most coding agents read it natively at startup).

## The acceptance loop

1. Specialist reports done → you verify against the brief's criteria yourself (run its self-test, open the artifact, read the output). A "done" is a claim.
2. Failed criteria → one specific correction brief, naming exactly what is wrong. Never a vague "try again".
3. Specialist refuses or stalls twice → stop dispatching into the wall. Either re-scope the job, or do it yourself if it is inside your envelope after all — and tell the owner which happened. (Field lesson: a desktop tool got built by the secretary itself after the coding agent refused the spec twice; the owner's ruling on the disputed safety point was the unlock.)
4. Consequential or irreversible steps (sending, spending, deleting, executing third-party code) stop at the owner, with the specific risk named, before anyone proceeds.

## Parallelism and silence

- Independent jobs dispatch in parallel; dependent jobs wait for acceptance of their predecessor.
- While a specialist runs, you stay responsive to the owner on everything else. Report on completion or on a decision only the owner can make — not on every intermediate step.

## Field specifics (the checklist version)

Hard-won mechanics for running specialists unattended — each line below cost a real failure:

- **Briefs travel as files, full stop.** A multi-line brief passed as a command-line argument was mangled by shell parsing; the specialist received only the first line, politely asked for the actual requirements, and the unattended run ended having built nothing. The working pattern: write `brief.md` into the job folder, and give the specialist a one-line instruction to read and implement that file.
- **Unattended runs need their approval mode set explicitly.** A coding agent launched without its non-interactive approval flag hung for 36 minutes waiting on a prompt nobody could see. Find your agent's equivalent of `--approve-for-me` / full-auto *before* the first unattended run, not after.
- **Specialists do not inherit the system proxy.** One agent failed every network call with a routing-discovery error while the owner's browser worked fine — it needed the proxy address configured in its own settings. When a specialist "can't reach the network" on a machine with a proxy, check its private proxy config first.
- **Session binding is real.** Agents whose credentials live in the owner's interactive logon session hang *silently* when launched from a service/SSH (session-0) shell — no error, no CPU, forever. The reliable launcher is a scheduled task set to run in the interactive session. Anything you start from a bare SSH shell that "should take a minute" and produces no output in five is probably session-bound, not slow.
- **Acceptance evidence, concretely.** "Done" claims we accept: a self-test report with a pass count (our desktop tool shipped with an 11-point self-test, 11/11), byte-exact file sizes after a transfer, a fresh screenshot showing the claimed state, a service status read back after a restart. Claims we reject: exit code 0 with an empty log, "should be fine", and any summary the specialist wrote about its own work without an artifact behind it.
