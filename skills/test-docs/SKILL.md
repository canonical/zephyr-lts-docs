---
name: test-docs
description: >-
  Test the Workshop tutorials end to end as a brand-new user would: build the docs, start a
  disposable LXD VM, run every documented command exactly as rendered, compare real output
  with the documented output, run lightweight samples on QEMU in place of flashing, and
  report every gap. Use when asked to test, verify, smoke-test or walk through the
  tutorials, check that the documented commands still work, or validate the docs before a
  release.
---

# Walk the tutorials as a fresh user → findings report

A **read-only** runbook: turn the rendered tutorials into an evidence-backed list of places
where the docs and reality differ. Report format: `references/report-template.md`.

## Guardrails

- **Never run tutorial steps on the host.** They install snaps with `sudo` and change group
  membership. Everything runs in a disposable VM. If LXD or nested virtualization is
  unavailable, stop and say so; never fall back to the host.
- **Read-only on the repo.** No docs edits, no commits. The output is a report for human
  review. Propose fixes in the report; apply them only when asked.
- **Follow the page, not your knowledge.** Run commands exactly as rendered. Do not fix
  typos, add flags or run setup the page does not mention. An unstated prerequisite is a
  finding.
- **Never flash hardware**, even if a board is attached.
- **Always delete the VM**, even after a failure, unless the user asks to keep it.

## 0. Which tutorials, which versions

Test every page listed in `docs/tutorials/index.rst`, in that order. Versions, tags and
channels come from `docs/versions.env` (`DOC_VERSION`, `SOURCE_TAG`, and others). Read
them there; do not assume them. On a release branch (`<YY.MM>-branch`) the values differ
from `main`. Test the branch that was asked for.

## 1. Build the docs and read what a user sees

```bash
make -C docs html
```

Take commands from the rendered pages in `docs/_build/tutorials/`, not the `.rst`
sources. Rendered pages have the `|substitutions|` and `versions.env` values filled in,
which is what a user copies. Use the `.rst` only to cite the file and line in a finding.

| Block | Treat as |
|---|---|
| `console` | lines with a prompt (`$`, or the Workshop prompts) are commands; the rest is expected output |
| `text` | expected output |
| `literalinclude`, `yaml` | file contents to write exactly as shown, or expected output |

## 2. Start a disposable VM

Use the Ubuntu release the tutorial's prerequisites name. 24.04 is the example below.

```bash
name=docs-test-$(date +%s)
lxc launch ubuntu:24.04 "$name" --vm -c limits.cpu=4 -c limits.memory=8GiB -d root,size=40GiB
lxc exec "$name" -- cloud-init status --wait
lxc exec "$name" -- useradd -m -s /bin/bash -G sudo tester
lxc exec "$name" -- sh -c 'echo "tester ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/tester'
```

Run every step as `tester` through a login shell, so that group changes and `PATH` behave as
they do for a real user:

```bash
lxc exec "$name" -- su - tester -c '<command>'
```

## 3. Follow each tutorial exactly

For each step, in order:

- Run the commands as rendered. Write any file the page shows with exactly the shown contents.
- Compare real output with documented output. Ignore values that naturally vary: hashes,
  timestamps, paths, progress bars. Report differences in meaning: wrong versions or tags,
  different messages, missing lines, renamed commands or flags.
- On failure, record it, then decide whether later steps can still run. Keep going where
  possible.

**Interactive commands** (`newgrp`, `workshop shell`) cannot run verbatim in a script.
Reproduce their effect instead: a new login shell, or the next commands passed to the
Workshop non-interactively. Record each adapted step and why.

## 4. The hardware tutorial, without hardware

| Step | Action |
|---|---|
| `sdk.yaml`, `workshop.yaml` examples | write them and apply with `workshop refresh` where the page does, to prove they are valid |
| `lsusb`, `udevadm`, `workshop connect` to a device, `west flash` | skip; list as untested |
| in place of flashing | build and run lightweight samples on QEMU in the same Workshop |

```bash
west build -p always -b qemu_x86 samples/philosophers
west build -t run
west build -p always -b qemu_x86 samples/synchronization
west build -t run
```

QEMU runs until stopped. Wait for the sample's expected output, then stop it, for example
with `timeout`.

## 5. Clean up

```bash
lxc delete --force "$name"
```

## 6. Report

Write the report from `references/report-template.md` in the reply. Do not commit it.
Group findings by root cause: one stale version string that breaks three steps is one
finding.
