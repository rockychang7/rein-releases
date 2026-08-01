# rein

A deterministic control plane you drop into any project: a layer of machine
checks that sits outside your coding agent rather than replacing it.

The agent does the work. rein decides whether it is done — by running the check
the ticket was born with, in a fresh subprocess, and recording what happened.
"I've finished" becomes a request rather than a conclusion.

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

Then `rein --help`, and `rein init` inside a project.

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

---

Docs coming.
