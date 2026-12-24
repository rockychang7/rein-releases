# rein

rein keeps the acceptance sheet of one requirement for your coding agent: a
short confirmation before the work, a solid verification before it is handed
to the testers, and nothing in between. The agent writes the code; rein never
calls a model.

- **Before the work** the agent puts one short page in front of you: what it
  understood, what is yours to decide and what it recommends, and what the
  requirement is done when.
- **Before the testers** an agent that did not write the code holds it to the
  requirement once. Then each thing on the sheet is run for real, up to what
  a user sees, and rein keeps what came back and the code it ran on.
- **You read one page at the end**: what is yours to decide, what was not done
  or not verified, then each result, with its picture or output to open.

The sheet goes with the requirement across sessions, folders and
repositories. A small bug has none.

## Install

**macOS and Linux**

```sh
curl -fsSL https://github.com/rockychang7/rein-releases/releases/latest/download/install.sh | sh
```

**Windows**

```powershell
irm https://github.com/rockychang7/rein-releases/releases/latest/download/install.ps1 | iex
```

**npm, pnpm, yarn or bun**

```sh
npm install -g @rein-dev/rein
```

Then run `rein init`, once for every project: it shows what it would write
into your own folder and waits for your yes. It connects Claude Code and
Codex. To update, install the new version the same way and run it again.

## What is in this repository

Binaries and nothing else: six platforms, their `SHA256SUMS`, and the two
install scripts. The source is not public.

The checksums catch a download that arrived damaged or was rewritten in
transit. They ship from the same release as the archives, so they are not
evidence of who built anything.

And today nothing is. There is no signature and no build attestation here —
attestation is not available for a private repository of the kind the source
is. So what you get is integrity and no claim about origin. It is written
here rather than left to be discovered, because the difference matters to some
people and to some places of work.

## Something is wrong

Open an issue here. Include the output of `rein version`, and what you expected
to happen.
