.. _exp_security_system_overview:

.. meta::
   :description: The components of a device built on Zephyr LTS and of its
                 supply chain, the trust boundaries between them, and the
                 security controls that protect each boundary.

System overview
===============

The system has two parts:

* The **firmware**: the Zephyr kernel, its subsystems and modules,
  the MCUboot bootloader, and your application, running on a device.
* The **supply chain**: the repositories, tools, and processes that deliver
  |product_name| to you, and your firmware to devices.

The threat model for |product_name| covers the firmware.


Firmware
--------

Zephyr builds the kernel, drivers, protocol stacks, and application into a
single firmware image. There are no processes or dynamically loaded programs,
unless you add loadable extensions (LLEXT).
The following diagram shows the components of a device
and the trust boundaries between them.

.. figure:: images/security-device-trust-boundaries.svg
   :alt: Diagram of a device running Zephyr. Network peers connect over
         Ethernet to the kernel-mode network stack. A system call boundary
         separates kernel mode from user-mode threads. Settings and NVS
         records are loaded from flash. MCUboot verifies firmware before it
         runs. Physical access reaches the hardware. Numbered markers identify
         five trust boundaries.
   :width: 100%

   Trust boundaries in a device running |product_name|

Data that crosses a trust boundary comes from a less trusted source,
so the receiving side must validate it:

.. list-table::
   :header-rows: 1
   :widths: 5 20 75

   * - #
     - Boundary
     - What crosses it
   * - 1
     - System calls
     - Pointers, lengths, and object handles that user-mode threads pass to
       the kernel. This boundary only exists when user mode is enabled.
   * - 2
     - Network
     - IP, UDP, TCP, and CoAP packets from any host that can reach the device
       over Ethernet. The traffic is unauthenticated
       until the application authenticates the peer.
   * - 3
     - Flash storage
     - Settings and NVS records that the firmware loads from flash.
       A record can be truncated, corrupted, or changed
       before the firmware reads it.
   * - 4
     - Boot
     - Firmware images that MCUboot must verify before they run,
       and the hand-off from MCUboot to the verified image.
   * - 5
     - Physical access
     - Memory and register access through an unlocked debug port,
       direct reads and writes of flash,
       and DMA transfers that bypass the MPU.

Inside the kernel, the network buffer pools hold packet data while the network
stack and the application process it. A buffer that overflows, is freed twice,
or is reused without being cleared can corrupt kernel memory or leak data
from an earlier packet.


.. _exp_security_outside_model:

Features outside the threat model
---------------------------------

The threat model does not cover the following features of |product_name|:

* Bluetooth LE, IEEE 802.15.4, and Thread radios, and USB.
* Device management with MCUmgr and the shell.
* Log output and coredumps.
* TLS and DTLS sessions.
* Loadable extensions (LLEXT).

Each of these features adds a trust boundary when your firmware enables it.
Treat the data that crosses it as untrusted,
and follow the advice for these features in :ref:`how_harden_an_application`.


.. _exp_security_user_mode:

Kernel and user mode
--------------------

By default, every Zephyr thread runs in kernel mode with access to all memory.
When you enable user mode, Zephyr uses the memory protection unit (MPU)
to confine each user-mode thread to the memory partitions that it was granted.
User-mode threads reach kernel services only through system calls,
and the kernel validates every argument they pass.
A bug in a user-mode thread then cannot corrupt the kernel
or read another thread's secrets.

Memory protection support differs by SoC. User mode needs memory protection
hardware, such as an MPU, and Zephyr's support for your SoC must enable it.
To check what your board supports, see :ref:`how_harden_an_application`.

On an SoC without memory protection, every thread runs with kernel privilege,
and so does every loadable extension.
A memory-safety bug anywhere in the firmware can compromise the whole device.
In |product_name|, loadable extensions are available only on Arm and Xtensa
cores.

MPU isolation is coarse: the number of MPU regions limits
how finely you can partition memory.

Without a secure processing environment, such as Trusted Firmware-M (TF-M),
secrets rely on the protections that the SoC provides,
rather than on an isolated secure world.


Supply chain
------------

The following diagram shows how source and fixes reach your devices:

.. figure:: images/security-supply-chain.svg
   :alt: Diagram of the Zephyr LTS supply chain. Source and binaries flow from
         upstream projects and vendors to Canonical, releases and fixes flow
         from Canonical to the device maker, and signed firmware flows from
         the device maker to devices. Vulnerability reporters send private
         reports to Canonical.
   :width: 100%

   The |product_name| supply chain

.. list-table::
   :header-rows: 1
   :widths: 5 30 65

   * - #
     - Boundary
     - Protection
   * - A
     - Upstream to Canonical
     - Upstream Zephyr requires code review and runs static analysis
       and fuzzing. Canonical pins every repository revision in its west
       manifest and tests the supported platforms on physical hardware.
       Each module pins its vendor binaries by SHA-256 checksum,
       which :command:`west blobs fetch` checks after each download.
       In |product_name|, a checksum mismatch is reported as an
       error but does not stop the command.
   * - B
     - Canonical to you
     - Each update is an immutable source tag that pins every repository
       revision. Updates reach you only when you move your workspace to a new
       tag. :command:`apt` verifies the signature of the PPA packages.
   * - C
     - You to devices
     - You sign firmware images with your own key,
       and MCUboot verifies them on the device.


.. _exp_security_controls:

Security controls
-----------------

The threat model identifies the following controls. In the **Who enables it**
column, *built in* controls work without extra configuration,
*you enable* controls are part of Zephyr but depend on your configuration,
and *you deploy* controls need keys, hardware settings,
or application code from you.
:ref:`how_harden_an_application` shows how to apply the controls
that you enable or deploy.

.. list-table::
   :header-rows: 1
   :widths: 22 58 20

   * - Control
     - How it helps
     - Who enables it
   * - Input validation
     - The network stack checks the lengths, offsets, and counts in IP, UDP,
       TCP, and CoAP packets before it uses them, and the settings and NVS
       code checks the records that it loads from flash. Malformed input is
       rejected instead of corrupting memory.
     - Built in
   * - System call validation
     - The kernel checks every pointer, length, and object handle that a
       user-mode thread passes in, so a faulty or malicious thread cannot make
       the kernel access memory that the thread does not own.
     - Built in, when user mode is enabled
   * - User mode and memory domains
     - The MPU confines each user-mode thread to its granted memory, and
       kernel object permissions limit which threads can use which kernel
       objects. A user-mode thread enters kernel mode only through a system
       call. A compromised thread cannot read secrets
       or change kernel data.
     - You enable, on MPU platforms
   * - Stack protection
     - Stack guards, canaries, and sentinels detect stack overflows
       before they corrupt adjacent memory.
     - You enable
   * - Bounded resource use
     - Fixed-size network buffer pools and limits on parsing work keep
       malformed or excessive traffic from exhausting memory.
       A flood of traffic can still fill the pools while it lasts.
     - Built in; you size the pools
   * - Storage integrity checks
     - The NVS and FCB backends, which the settings subsystem uses,
       check a checksum when they load each stored record.
       NVS checks only the record's metadata
       unless you enable ``CONFIG_NVS_DATA_CRC``.
     - Built in; you enable the NVS data check
   * - Cryptography and entropy
     - Mbed TLS provides standard algorithms, including through the PSA Crypto
       API. Entropy drivers seed it from the SoC's hardware random
       number generator. If |product_name| has no entropy driver for your SoC,
       Zephyr cannot provide secure random numbers on it.
     - Built in; you must not ship the test random generator
   * - Verified boot
     - MCUboot checks each image's signature, and optionally its version,
       before running it. Only images that you signed can run, and older
       vulnerable versions cannot be reinstalled.
     - You deploy your signing keys
   * - Debug port lockdown
     - Locking SWD/JTAG stops someone with physical access from reading
       memory or taking control of the CPU.
     - You deploy; specific to each SoC
   * - DMA restrictions
     - Restricting DMA-capable peripherals to dedicated buffers stops them
       from reading or writing kernel memory without MPU checks.
     - You deploy; specific to each SoC

For the :ref:`features outside the threat model <exp_security_outside_model>`,
:ref:`how_harden_an_application` also covers TLS peer verification,
Bluetooth LE Secure Connections and privacy, authenticated device management,
production diagnostics lockdown, and loadable extension checks.
The threat model does not cover these controls.


See also
--------

Explanation:

- :ref:`exp_security_risks`
- :ref:`exp_security_data`

How-to guides:

- :ref:`how_harden_an_application`

Reference:

- :ref:`ref_supported_boards`
- :zephyr-docs:`Upstream Zephyr user mode documentation <kernel/usermode/index.html>`
