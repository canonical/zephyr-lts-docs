.. _ref_releases:

.. meta::
   :description: Release naming, point releases, update channels, and source
                 identification for Canonical's Zephyr distribution.

Releases
========

Canonical uses an Ubuntu-style year and month for Zephyr LTS and interim
releases. The product name |product_release_samp| identifies this |release_kind|
release series.

Release identifiers
-------------------

.. list-table::
   :header-rows: 1

   * - Item
     - Identifier
   * - Product release
     - |product_name|
   * - Workshop SDK channel
     - |workshop_sdk_channel_samp|
   * - Manifest repository
     - |manifest_repository_url_samp|
   * - Source tag
     - |source_tag_samp|
   * - Upstream base
     - Zephyr |upstream_release|
   * - Upstream SDK
     - |sdk-version|

.. _ref_releases_point_releases:

Point releases
--------------

A point release is a tested update to a release line. Each point release has a
new immutable source tag that adds a number to the release line:
|product_release|.0 is the initial release, |product_release|.1 is the first
point release after the initial release, and so on.

Canonical publishes two kinds of point release:

Scheduled point releases
   The first scheduled point release follows three months after the release date
   of the release line. Later scheduled point releases follow every six months,
   until the release line reaches its end of life. The :ref:`support periods
   <ref_releases_support_periods>` table lists both dates for each release line.
   Canonical reviews bug reports and proposed changes, and selects what goes
   into each scheduled point release. Unless otherwise noted, and for as long as
   the corresponding upstream release is maintained, scheduled point releases
   typically fast-forward the Canonical release-line to the upstream's release.

Security point releases
   A fix for a vulnerability rated High or Critical, or listed in the CISA Known
   Exploited Vulnerabilities catalog, does not wait for the next scheduled point
   release. Canonical publishes the fix in a new point release as soon as it is
   feasible to do so. Security point releases do not change the dates of
   scheduled point releases. See :ref:`exp_security_support`.

For example, take a release line released in October 2026 that needs one
security point release, in February 2027. Its point releases are:

.. list-table::
   :header-rows: 1

   * - Date
     - Point release
     - Source tag
   * - October 2026
     - Initial release
     - :samp:`{YY.MM}.0`
   * - January 2027
     - First scheduled point release, three months after the release
     - :samp:`{YY.MM}.1`
   * - February 2027
     - Security point release
     - :samp:`{YY.MM}.2`
   * - July 2027
     - Second scheduled point release, six months after the first
     - :samp:`{YY.MM}.3`
   * - January 2028
     - Third scheduled point release
     - :samp:`{YY.MM}.4`

The security point release does not move the dates of the scheduled point
releases, but it takes the next number. The second scheduled point release is
therefore :samp:`{YY.MM}.3`, not :samp:`{YY.MM}.2`. Scheduled point releases
continue every six months until the release line reaches its Canonical end of
life.

Canonical never changes a published point release, so a fix reaches your
workspace only when you move the workspace to a point release that contains
the fix. For example, a workspace on |product_release|.1 does not receive a fix
from |product_release|.2 until you upgrade to |product_release|.2.

The `release plan
<https://discourse.ubuntu.com/t/zephyr-lts-release-plan-and-activity/89358>`__
lists the planned dates of the scheduled point releases.

Updates
-------

Canonical publishes compatible tool updates to the |sdk_ng_channel_samp|
SDK channel. Apply an SDK update with :command:`workshop refresh`:

.. code-block:: console
   :substitutions:

   $ workshop refresh |workshop_name|

Software in the |product_name| Personal Package Archive (PPA), |zephyr-lts-ppa|,
is updated on a rolling basis, as determined by the security scanning that
Canonical provides.

Each point release is given a new immutable tag. To move an existing workspace
to a newer point release, fetch and check out its tag in the manifest
repository:

.. code-block:: console
   :substitutions:

   $ git -C |manifest_repository| fetch origin tag <source-tag>
   $ git -C |manifest_repository| switch --detach <source-tag>

Then synchronize the other projects with the revisions in that tagged manifest:

.. code-block:: console
   :substitutions:

   $ workshop run |workshop_name| -- sync

To record a reproducible source identifier, query the manifest repository tag
from the workspace root:

.. code-block:: console
   :substitutions:

   $ git -C |manifest_repository| describe --tags --exact-match

Previous Releases
-----------------

All previous releases publish their source tags in the manifest repository
|manifest_repository_url_samp|.

.. list-table::
   :header-rows: 1

   * - Product release
     - Workshop SDK channel
     - Source tag
     - Upstream base
     - Upstream SDK
   * - Zephyr 26.04 LTS
     - ``26.04/stable``
     - ``26.04.0``
     - Zephyr 4.4
     - 1.0.1
   * - Zephyr 24.04 LTS
     - ``24.04/stable``
     - ``24.04.0``
     - Zephyr 3.7
     - 0.16.9

.. _ref_releases_support_periods:

Support periods
---------------

Each release line receives security fixes until its Canonical end of life.
After that date, the release line no longer receives security fixes.
The `release plan
<https://discourse.ubuntu.com/t/zephyr-lts-release-plan-and-activity/89358>`__
lists planned releases and is updated as plans change.

.. list-table::
   :header-rows: 1

   * - Release line
     - Support level
     - Release date
     - Zephyr version
     - Upstream end of life
     - Canonical end of life
   * - 26.10
     - Interim
     - Dec 2026
     - 4.5
     - Oct 2027
     - Aug 2027
   * - 26.04
     - LTS
     - Sep 2026
     - 4.4
     - Apr 2027
     - Apr 2037
   * - 24.04
     - LTS
     - Sep 2026
     - 3.7
     - Jul 2029
     - Jul 2039

See also
--------

Explanation:

- :ref:`exp_canonical_distribution`
- :ref:`exp_security_support`

Reference:

- :ref:`ref_repositories`
- :ref:`release-notes`
