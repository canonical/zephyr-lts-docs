# Zephyr 24.04 documentation changelog

- Recut the 24.04 documentation from `main`, so that it shares its structure, tooling, and fixes with the other release lines, and fit it to Zephyr 24.04 LTS: Zephyr 3.7.2, Zephyr SDK 0.16.9, and the `24.04.0` source tag.
- Add a Security overview to Explanation, with System overview, Risks, Security of data, and Security support pages, based on the 24.04 threat model. A new section lists the features that the threat model does not cover.
- Add how-to guides to harden an application, get security updates, and report a security vulnerability. The hardening guide separates the controls that the threat model identifies from the advice for features outside it.
- Remove references to Zephyr features that 3.7 lacks: ZMS, PSA Secure Storage, and DTLS for the MCUmgr UDP transport. Use the 3.7 names of the MCUmgr Bluetooth authentication option and of the TLS socket options.
- Correct the capabilities of the supported platforms in Zephyr 3.7: no cryptography driver on STM32H753ZI, Bluetooth LE only on RW612, and GPIO and UART only on RA8M1.
- Note that Zephyr cannot provide secure random numbers on an SoC without an entropy driver, that LLEXT is available only on Arm and Xtensa cores, and that `west blobs fetch` does not fail on a checksum mismatch.
- Recommend TF-M Protected Storage, the standard way to store secrets encrypted in Zephyr 3.7, in the hardening guide. Keep the hardening guide and the Security of data and System overview pages independent of specific boards.
- Use the Zephyr 3.7 behavior of the flash runners in the Flash hardware from Workshop tutorial: OpenOCD is the default runner of the Nucleo H753ZI, and the esp32 runner uses the esptool 4.7 in the hal_espressif module. Show the esptool 4.7 output in the sample flash output.
- Add `python3-mock` and `python3-progress`, which Zephyr 3.7 requires, to the PPA dependency lists.
- Drop `--narrow` from `west update`, so that the boot banner shows the source tag instead of a commit hash, and show the board target in the Hello World output of the Get started with Workshop tutorial.
- Create the `hooks/` directory before the `setup-project` hook in the Flash hardware from Workshop tutorial.
- Update Google Tag Manager.
- Add a consent cookie banner for Google Analytics.
- Fix `workshop init` command in the Get started with Workshop tutorial.
- Add `make transcripts` and `make version-check` dev commands.
- Add toggle to set LTS version or Interim version.

## Unreleased

- Instantiate the Zephyr 24.04 documentation.
- Add the Workshop development path.
- Add the manual Ubuntu installation path.
- Add Launchpad source and release references.
- Add overtwrite_links.js and relevant configurations in conf.py to publish docs on ubuntu.com.
