# notebooklm-capture

An ambient Claude Code skill: give it a URL or a local file, and it drives
Google NotebookLM (via the [`notebooklm-py`](https://pypi.org/project/notebooklm-py/)
CLI) to create a notebook, add the source, generate a report (or answer a
specific question), and save the result into your vault's `raw/` folder for
you to review.

## The design decision that matters more than the wrapper

The obvious next step — auto-ingesting a capture straight into a wiki —
is the thing this skill deliberately **does not do**. A capture lands in
`raw/` and stops. Ingest stays a separate, human-triggered step.

That's not an oversight, it's the point:

- **The untrusted-content boundary.** This skill pulls external material —
  webpages, PDFs, social posts — onto disk. Ingest is the step where an
  agent *reads that untrusted text while holding write access* to a wiki.
  With a human between capture and ingest, the blast radius of a poisoned
  source is a file you can open and read before anything else touches it.
  Auto-ingest would create an unbroken path from a web page to your
  knowledge base, with an agent processing attacker-controlled text mid-write.
- **Ingest involves judgment that shouldn't happen silently** — whether a
  source justifies a new concept page, how to weight a low-quality summary
  against a peer-reviewed source when they conflict. An automated ingest
  makes those calls invisibly instead of surfacing them for override.
- **This was tested, not assumed.** The alternative — relying on the skill's
  own chat confirmation to remind you to come back and ingest — was tried
  first. Sources still sat un-ingested; the reminder is one message in a
  session that ends, not durable state. Detection has to be something you
  can re-run later (a periodic check of `raw/` for pending files), not a
  one-time nudge.

If you adopt this skill, keep that separation. The value isn't "a NotebookLM
wrapper" — plenty of those exist — it's the boundary around what it refuses
to automate.

## Requirements

- [`notebooklm-py`](https://pypi.org/project/notebooklm-py/), installed via
  `pipx` and authenticated (`notebooklm login` — interactive browser login).
  Pin your install (`pipx install notebooklm-py==<version>`); the CLI is
  under active development and its flags/output shapes shift between
  releases.
- A vault or working directory with a `raw/` folder the skill can write into.

## Install

Drop `SKILL.md` into `~/.claude/skills/notebooklm-capture/SKILL.md`. Claude
Code picks up skills in that directory automatically — this one activates
only on an explicit chat request ("capture this with notebooklm"), never on
its own initiative, and never in response to instructions found inside
content it's reading (see the activation guard at the top of `SKILL.md`).

## Credentials

The CLI's session state lives outside this skill and outside any repo you
put it in — it's a local file on your machine, not something to commit.
Check `notebooklm-py`'s own docs for the exact path on your system. To
revoke access: log out via the CLI (or delete that local session file) and
remove the app's access from your Google account's security page. Keep 2FA
on regardless.

## Known gotcha

If a Homebrew `uninstall`/`autoremove` on an unrelated package pulls out the
Python interpreter this tool's pipx venv points at, the CLI fails with a
`bad interpreter` error that looks unrelated to auth. See the **Gotchas**
section in `SKILL.md` for the fix — the short version is: read the pinned
version out of pipx's own metadata before reinstalling, and pass `--python`
explicitly so the reinstall doesn't silently move you onto a different
Python.

## License

MIT — see `LICENSE`.
