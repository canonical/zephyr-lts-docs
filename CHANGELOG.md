# Zephyr 26.10 documentation changelog

- Set version.env to 26.10.0
- Add a Security overview to Explanation, with System overview, Risks, Security of data, and Security support pages.
- Add how-to guides to harden an application, get security updates, and report a security vulnerability.
- Rename the Support and security reference page to Support.
- Drop `--narrow` from `west update` in the Get started with Workshop tutorial and the How to install on your host system guide, so that the boot banner shows the source tag instead of a commit hash.
- Show the source tag in the sample boot banner of the Get started with Workshop tutorial.
- Title automated backport PRs `[Backport <branch>] <original title>`, following the upstream Zephyr convention.
- Add `AGENTS.md` with build, version-check, and backport guidance.
- Correct the `west update --narrow` description in the West (CLI) reference, and explain how the flag affects the boot banner.
- Match the sample boot banner in the Get started with Workshop tutorial and the West (CLI) reference to the 26.10.1 output, `*** Booting Zephyr 26.10.1 ***`.
- Create the `hooks/` directory before the `setup-project` hook in the Flash hardware from Workshop tutorial. The `touch` command failed because the directory did not exist.
- Add the `test-docs` skill in `skills/test-docs/`, which tests the Workshop tutorials end to end in a disposable LXD VM.

# Zephyr 26.04 documentation changelog

- Update Google Tag Manager.
- Add a consent cookie banner for Google Analytics.
- Fix `workshop init` command in the Get started with Workshop tutorial.
- Add `make transcripts` dev command.
- Add toggle to set LTS version or Interim version.

## Unreleased

- Instantiate the Zephyr 26.04 documentation.
- Add the Workshop development path.
- Add the manual Ubuntu installation path.
- Add Launchpad source and release references.
- Add overtwrite_links.js and relevant configurations in conf.py to publish docs on ubuntu.com.
