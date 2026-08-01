# rein

A deterministic control plane you drop into any project: a layer of machine
checks that sits outside your coding agent rather than replacing it.

The agent does the work. rein decides whether it is done — by running the check
the ticket was born with, in a fresh subprocess, and recording what happened.
"I've finished" becomes a request rather than a conclusion.

> **Nothing has been released here yet.** The commands below are what the
> first release will answer to; today they will not find anything. Watch the
> repository if you want to know when that changes.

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
evidence of who built anything. That is what the build attestation is for, and
checking it is a thing you choose to do:

```sh
gh attestation verify rein_<version>_<os>_<arch>.tar.gz --repo rockychang7/rein
```

## Something is wrong

Open an issue here. Include the output of `rein version`, and what you expected
to happen.

---

Docs coming.
