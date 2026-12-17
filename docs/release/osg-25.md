title: OSG 25 News

OSG 25 News
===========

**Supported OS Versions:** EL8, EL9, EL10 (see [this document](supported_platforms.md) for details)

OSG 25 is the third release series following our [annual release schedule](release_series.md) and includes support for
EL10. The initial release includes GlideinWMS 3.10.15, HTCondor 25.0.2, HTCondor 25.2.1, HTCondor-CE 25.0.1, and XRootD 5.8.4.

OSG 25 will be supported for [approximately two years total](release_series.md#series-life-cycle).

!!! danger "Breaking Pelican changes coming"
    In the coming weeks, we will be releasing Pelican v7.27 into OSG 25 main (as opposed to upcoming),
    which will contain breaking changes if you are upgrading a Pelican service <= v7.26.3.
    We will provide specific upgrade instructions at the time of release but in the meantime,
    if you are running a Pelican-based service (e.g., OSDF cache or origin) we recommend disabling
    Yum auto-updates or setting your container image tag to `v7.26.3` instead of `latest`.

!!! info "OSG 23 end-of-life"
    Following our [release series support policy](release_series.md#series-life-cycle),
    OSG 23 has reached its end-of-life and will no longer be supported with the release of OSG 25.


!!! danger "Deprecation of the CVMFS OSG WN client `current` symlink"
    In January 2026, we plan to remove the the `current` symlink for the CVMFS-based OSG WN client,
    i.e. `/cvmfs/oasis.opensciencegrid.org/osg-software/osg-wn-client/current`

Enterprise Linux 10
-------------------

### Microarchitecture ###

The x86-64 architecture contains multiple subversions with different CPU feature sets, referred to as
[microarchitectures](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels)
Support for x86-64-v2, released in 2008, [has been dropped from RHEL 10](https://access.redhat.com/solutions/7066628), 
Centos Stream 10, and Rocky Linux 10. Almalinux 10 continues support for v2 and has dedicated
[Yum repositories](https://almalinux.org/blog/2025-06-26-epel-v2-now-covers-almalinux-10-stable/) for these packages.

Before EL10, all OSG Software `x86_64` packages were built against the v2 microarchitecture.
Starting in EL10, OSG Software `x86_64` architecture packages are built against the v3 microarchitecture,
while a separate `x86_64_v2` architecture is maintained to support v2 Almalinux 10. 
`yum` will automatically select the correct `$basearch` for your host when 
[installing the OSG yum repos](../common/yum.md).

### EPEL ###

In EL10, the EPEL repositories have minor versions that correspond to your operating system's minor versions
(see [this presentation](https://archive.fosdem.org/2025/events/attachments/fosdem-2025-6844-the-road-to-epel-10/slides/238616/the-road-_Ny3Et4L.pdf) for details).
As a result, there are packages missing from EPEL 10.0 that are availabe in EPEL 10.1 or EPEL 10.2.
CentOS Stream 10 installations will point at the latest EPEL sub-version but other EL variants will need to upgrade OS
minor versions to access packages in newer EPEL sub-versions.

Note that at the time of this writing, Alma Linux, RHEL, and Rocky Linux have not released 10.1 or above.

Announcements
-------------

Updates to critical packages are also announced by email and are sent to the following recipients and lists:

-   [Registered administrative contacts](../common/registration.md#registering-resources)
-   [site-announce@osg-htc.org](https://groups.google.com/u/1/a/osg-htc.org/g/site-announce)
-   [software-discuss@osg-htc.org](https://groups.google.com/a/osg-htc.org/g/software-discuss)

Latest News
-----------

**December 17, 2026:** HTCondor 25.0.17; Upcoming: 25.15.17
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 25.0.17](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-17)
    -   [Security Fixes](https://htcondor.org/security/vulnerabilities/):
        -   [HTCONDOR-2026-0003](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0003)
        -   [HTCONDOR-2026-0004](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0004)
        -   [HTCONDOR-2026-0005](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0005)
        -   [HTCONDOR-2026-0006](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0006)
        -   [HTCONDOR-2026-0007](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0007)
    -   Fix `condor_watch_q` bug to show the correct job state after a checkpoint
    -   Fix `condor_shadow` job history rotation to not lose epoch records
    -   Fix `condor_userprio` bug to not show bogus resource usage when none exists
    -   Fix a bug that could cause the schedd to exit when `$$()` expansion fails
    -   HTCondor now closes files as the job owner to work better with Lustre

-   Upcoming
    -   [HTCondor 25.15.17](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-15-17)
        -   [Security Fixes](https://htcondor.org/security/vulnerabilities/):
            -   [HTCONDOR-2026-0003](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0003)
            -   [HTCONDOR-2026-0004](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0004)
            -   [HTCONDOR-2026-0005](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0005)
            -   [HTCONDOR-2026-0006](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0006)
            -   [HTCONDOR-2026-0007](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0007)
            -   [HTCONDOR-2026-0008](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0008)
        -   Fix bug where lower priority jobs were not scheduled with slots available
        -   Fix recent bug where the `HOLD_IF_DISK_EXCEEDED` policy never evicted jobs
        -   Fix `condor_watch_q` bug to show the correct job state after a checkpoint
        -   Fix `condor_shadow` job history rotation to not lose epoch records
        -   Fix `condor_userprio` bug to not show bogus resource usage when none exists
        -   Fix a bug that could cause the schedd to exit when `$$()` expansion fails
        -   HTCondor now closes files as the job owner to work better with Lustre

**December 15, 2026:** gfal2 2.35.1-1.1
----------------------------------------------------------------------------------------------------------------------
-   gfal2 2.35.1-1.1
    -   Built to work with the XRootD 5 present in OSG 25

**December 10, 2026:** IGTF 1.149, HTCondor-CE 25.0.15, XRootD Monitoring Shoveler 2.4.0, xrootd-s3-http 0.6.10, htgettoken 2.7, XRootD 5.9.9; Upcoming: CVMFS 2.14.2, GlideinWMS 3.11.5, XRootD 6.2.2-1.1
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.149](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added RPDNC namespaces aligned with GEANT TCS and TENET CPS v2.3 (EU,ZA)
-   [HTCondor-CE 25.0.15](https://htcondor.com/htcondor-ce/v25/releases/#december-10-2026-25015)
    -   Update to support Slurm 26
-   [XRootD Monitoring Shoveler 2.4.0](https://github.com/opensciencegrid/xrootd-monitoring-shoveler/releases/tag/v2.4.0)
    -   Updated from 1.4.0 to 2.4.0
    -   Adds the xrootd-monitoring-collector
    -   Adds optional OAuth2 self-registration with the OSG shoveler registry
    -   Add AMQP reliability and throughput improvements
    -   See upstream release notes for details
-   [xrootd-s3-http 0.6.10](https://github.com/PelicanPlatform/xrootd-s3-http/releases/tag/v0.6.10)
    -   Fixes security issue relating to pointer and buffer handling
-   [htgettoken 2.7](https://github.com/fermitools/htgettoken/releases/tag/v2.7)
    -   Improves retry handling when a server in a high-availability configuration is down
-   [XRootD 5.9.9](https://github.com/xrootd/xrootd/releases/tag/v5.9.9)
    -   Fixes security issue relating to pointer and buffer handling
-   Upcoming
    -   [CVMFS 2.14.2](https://cvmfs.readthedocs.io/en/stable/cpt-releasenotes/#release-notes-for-cernvm-fs-2142)
        -   Fixes important bugs
        -   Everyone running 2.14.1 is strongly encouraged to upgrade
    -   [GlideinWMS 3.11.5](https://glideinwms.fnal.gov/doc.v3_11_5/history.html#development)
        -   All features and fixes from the [3.10.19](https://glideinwms.fnal.gov/doc.v3_10_19/history.html#stable) production release
        -   Timeout no longer defaults to ten minutes
        -   Full cvmfsexec support, via a feature flag
        -   Fixes and improvements mostly to credential configuration and handling
        -   See the section in the [CHANGELOG](https://github.com/glideinWMS/glideinwms/blob/branch_v3_11/CHANGELOG.md#v3115-2026-11-21) for important default changes
    -   [XRootD 6.2.2-1.1](https://github.com/xrootd/xrootd/releases/tag/v6.2.2)
        -   Multiple security and bug fixes; see release notes for details
    -   [HTCondor-CE 25.15.15](https://htcondor.com/htcondor-ce/v25/releases/#december-10-2026-251515)
        -   Update to support Slurm 26

**November 24, 2026:** xrdcl-pelican 1.8.4; Upcoming: XRootD 6.2.0, xrdcl-pelican 1.8.4, xrdhttp-pelican 0.0.14, xrootd-lotman 0.1.0
----------------------------------------------------------------------------------------------------------------------
-   [xrdcl-pelican 1.8.4](https://github.com/PelicanPlatform/xrdcl-pelican/releases#release-v1.8.3)
    -   Various crash and hang fixes
    -   Parse all supported checksum types from Digest headers
-   Upcoming
    -   [XRootD 6.2.0](https://github.com/xrootd/xrootd/releases/tag/v6.2.0)
        -   Improvements for streaming checksum support
        -   Client support for HTTP TPC in the client (xrdcp)
        -   Client support for the WLCG tape REST API (xrdcp/xrdfs)
        -   Support for gfal-style full URL syntax commands in xrdfs
        -   New -4/-6 options in xrdfs to select IPv4/IPv6
        -   New syntax to allow sec.protbind to bind to localhost
    -   [xrdcl-pelican 1.8.4](https://github.com/PelicanPlatform/xrdcl-pelican/releases#release-v1.8.3)
        -   Various crash and hang fixes
        -   Parse all supported checksum types from Digest headers
    -   [xrdhttp-pelican 0.0.14](https://github.com/PelicanPlatform/xrdhttp-pelican/releases#release-v0.0.14)
        -   Compatible with xrootd 6.2.0
    -   xrootd-lotman 0.1.0
        -   Add compatibility with Lotman 0.1.0

**November 16, 2026:** IGTF 1.148, Lotman 0.1.0, XRootD Lotman 0.1.0
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.148](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added InCommon (DC=org,DC=incommon) RPDNC namespace also to emigtfc5r1 (US)  
        \[this is part one of a two-step transitioning process for CertiNext/InCommon\]

-   Lotman 0.1.0
    -   Strict hierarchy mode and reservation semantics; extended APIs for lot timeline filtering. 
    -   **Note**: Incompatible with Pelican Server < 7.27 (Pelican 26.0 is available in OSG 25)
    
**November 9, 2026:** IGTF 1.147, XRootD 5.9.8-1.3
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.147](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Add new CERN Root CA 3 and Grid CA 2 ICA (CERN)
    -   Updated DFN-GridGermany-Root with new SHA-2 family self-signature (DE)
    -   Removed discontinued DigiCert roots and ICAs from TAGPMA:
        DigiCertGridRootCA-Root, DigiCertGridTrustCAG2-Classic,
        DigiCertGridCA-1G2-Classic-2015, DigiCertAssuredIDRootCA-Root,
        DigiCert-Assured-ID-Grid-Client-RSA2048-SHA256-2022-CA1,
        DigiCert-Assured-ID-Grid-TLS-RSA2048-SHA256-2022-CA1 (US)
    -   Removed obsolete TCS Gen4 and Gen4B issuing CAs, as well as the Gen4B
        private trust roots and USERTrustECCCertificationAuthority (EU)
    -   Due to the dependency of the (outgoing) InCommon-RSA-IGTF-Server-CA-3,
        the USERTrustRSACertificationAuthority is temporarily retained (US)
-   [XRootD 5.9.8](https://github.com/xrootd/xrootd/releases/tag/v5.9.8)
    -   Various bug fixes, see release notes for details

**October 15, 2026:** GlideinWMS 3.10.19, osg-token-renewer 1.0.1
----------------------------------------------------------------------------------------------------------------------
-   [GlideinWMS 3.10.19](https://glideinwms.fnal.gov/doc.v3_10_19/history.html#stable)
    -   This release adds a few bug fixes, especially to the Glideins
    -   The custom scripts timeout now must be enabled explicitly, no more 10 minutes timeout by default
    -   See the [CHANGELOG](https://github.com/glideinWMS/glideinwms/blob/master/CHANGELOG.md#v31019-2026-10-01) for important default changes
-   [osg-token-renewer 1.0.1](https://github.com/opensciencegrid/osg-token-renewer/releases/tag/v1.0.1)
    -   Fix bug that prevented the service user and group from being properly created and used

**October 8, 2026:** vo-client 143, OpenBao 2.6.4
----------------------------------------------------------------------------------------------------------------------
-   [vo-client 143](https://github.com/opensciencegrid/osg-vo-config/releases/tag/release-143)
    -   Update DN of LSST VOMS Server
-   XCache 4.1.1
    -   Migrate to htcondor2 Python bindings

**September 24, 2026:** Upcoming: HTCondor 25.14.1, XRootD 6.1.1
----------------------------------------------------------------------------------------------------------------------
-   Upcoming
    -   [HTCondor 25.14.1](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-14-1)
        -   HTCondor no longer accepts multiple `queue` statements in a submit file
        -   The credmon can now obtain and renew OAuth2 access tokens from Pelican
        -   HTCondor now detects AMD GPUs that use ROCM 7
        -   Container universe adds the detected GPU flag to the container command line
        -   New self-service annex mode that works with any Slurm cluster
        -   New metric daemon that can export metrics to Prometheus and Ganglia
        -   Improvements to `condor_adstash` (see version history)
        -   `condor_rm` now accepts the `-held` option
        -   condor_watch_q now restores the terminal after exiting
        -   Fix `condor_q` crash when using both `-batch` and `-af`
    -   [XRootD 6.1.1](https://github.com/xrootd/xrootd/releases/tag/v6.0.0)
        -   This is initial release of XRootD 6 in the 25-upcoming repository
        -   New client plugins for HTTP and S3 protocol support based on CURL
        -   New Rucio aware tape remote storage element plugin for backups (XrdOssArc)
        -   New summary monitoring and g-stream monitoring support for HTTP traffic
        -   HTTP ETag header support in XCache for enhanced cache control and validation
        -   Support for sharing physical storage between multiple files (file cloning)
        -   Support for statx syscall on Linux (improved XrdPosix on modern systems)
        -   Support for tape operations with tokens (storage.stage and storage.poll in token scope)
        -   Systemd units updated for better security and to enable privileged ports by default
        -   WLCG data integrity support for HTTP TPC transfers using Repr-Digest header
        -   Also see the [talk](https://indico.cern.ch/event/1622471/contributions/6945846/) on XRootD 6.0 at the EOS Workshop 2026 (slides & recording)

**September 22, 2026:** HTCondor 25.0.14; Upcoming: HTCondor 25.13.3
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 25.0.14](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-14)
    -   Access Point [Security Fix](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0002)
-   Upcoming
    -   [HTCondor 25.13.3](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-13-3)
        -   Access Point [Security Fix](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0002)

**September 10, 2026:** XRootD 5.9.7, xrootd-s3-http 0.6.9, xrdcl-pelican 1.8.2, xrdhttp-pelican 0.0.13
----------------------------------------------------------------------------------------------------------------------
-   [XRootD 5.9.7](https://github.com/xrootd/xrootd/releases/tag/v5.9.7)
    -   Fix HTTP TPC buffer exhaustion with multi-stream PULL
    -   Fix potential crash with Pelican cache self tests
    -   Other bug fixes
-   [xrootd-s3-http 0.6.9](https://github.com/PelicanPlatform/xrootd-s3-http/releases#release-v0.6.9-1)
    -   Fix POSC and listing bugs
    -   Create intermediate directories on file open
    -   Remove `s3_Statistics` log messages
    -   Add WebDAV directory listing and creation
    -   Add HTTP authorization callouts
-   [xrdcl-pelican 1.8.2](https://github.com/PelicanPlatform/xrdcl-pelican/releases#release-v1.8.2)
    -   Add per-origin fair scheduler
    -   Back port various XRootD fixes
    -   Crash and data truncation fixes
-   [xrdhttp-pelican 0.0.13](https://github.com/PelicanPlatform/xrdhttp-pelican/releases#release-v0.0.13)
    -   Make crash handler async signal safe
    -   Add deadlock watchdog timer

**September 3, 2026:** IGTF 1.146, openbao 2.6.2
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.146](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Removed superseded REUNA 2007 CA (CL)
    -   Added IHEP 2026 hierarchy (CN)
    -   Removed deprecated emSignClass1CAG1 (emSign Class 1 CA - G1) (IN)

**August 21, 2026:** osg-ca-certs 1.144-3
----------------------------------------------------------------------------------------------------------------------
-   osg-ca-certs 1.144-3
    -   Fix a syntax error in Let's Encrypt ISRG Root Cert Signing Policy

**August 20, 2026:** HTCondor 25.0.13, osdf-server 25-4, json-schema-validator 2.3.0-3; Upcoming: HTCondor 25.13.2, CVMFS 2.14.1
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 25.0.13](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-13)
    -   Fix bug where `condor_q` crashes when given `-batch` and `-af` arguments
    -   Fix bug where FS authentication fails when `TCP_FORWARDING_HOST` is set
    -   Fix bug where `condor_history` might not find a specific cluster or proc
    -   HTCondor tarballs now contain Apptainer 1.5.3 and [Pelican 7.26.0](https://github.com/PelicanPlatform/pelican/releases/tag/v7.26.0)
    -   Removing Pelican server code reduces tarball size by 10 megabytes

-   osdf-server 25-4
    -   Include xrootd-s3-http on EL8
-   json-schema-validator 2.3.0-3
    -   Split executables and versioned libraries out of the -devel sub-package.

    !!! note
        Downgrading to the previous version of
        `json-schema-validator-devel` requires removing `json-schema-validator`
        to avoid file conflicts, as follows:
        `yum swap json-schema-validator 'json-schema-validator-devel < 2.3.0-3'`

-   Upcoming
    -   [HTCondor 25.13.2](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-13-2)
        -   The `condor_credmon_oauth` now properly handles credentials with handles
        -   Improve providing OAuth credentials to all jobs on the Access Point
        -   Add WEAK dependencies to DAGman which only require finishing, not success
        -   Provides condor scratch mount for Apptainer jobs with no file transfer
        -   `condor_submit` now recommends using `condor_watch_q` to monitor jobs
        -   The CCB can now proxy connections with both ends on private networks
        -   Add CCB Tunneling for daemons with no outbound network connectivity
        -   Fix bug where `condor_q` crashes when given `-batch` and `-af` arguments
        -   Fix bug where FS authentication fails when `TCP_FORWARDING_HOST` is set
        -   Fix bug where `condor_history` might not find a specific cluster or proc
        -   HTCondor tarballs now contain Apptainer 1.5.3 and [Pelican 7.26.0](https://github.com/PelicanPlatform/pelican/releases/tag/v7.26.0)
        -   Removing Pelican server code reduces tarball size by 10 megabytes
    -   [CVMFS 2.14.1](https://cvmfs.readthedocs.io/en/stable/cpt-releasenotes/#release-notes-for-cernvm-fs-2141)
        -   Major update over 2.13 including many bug fixes and features,
            including significant improvements in defensive security.
            Sites are encouraged to upgrade, especially large sites,
            and to watch for and report problems.

**August 6, 2026:** osg-ca-certs 1.144-2, Pelican 7.26.0, xrdcl-pelican 1.7.1, OpenBao 2.6.0, htvault-config 2.4.1
----------------------------------------------------------------------------------------------------------------------
-   [osg-ca-certs 1.144-2](https://github.com/opensciencegrid/osg-certificates/releases/tag/v1.144.igtf.1.144-2)
    -   Provide hash symbolic links for Let's Encrypt CAs
-   [Pelican 7.26.0](https://github.com/PelicanPlatform/pelican/releases/tag/v7.26.0)
    -   Separate client and server binary to reduce client size
-   [xrdcl-pelican 1.7.1](https://github.com/PelicanPlatform/xrdcl-pelican/releases/tag/v1.7.1)
    -   Cancels prefetch requests when a file is closed or destroyed
-   [htvault-config 2.4.1](https://github.com/fermitools/htvault-config/releases/tag/v2.4.1)
    -   Update for compatibility with openbao-2.6
    -   Make rate limit configuration more robust for high-availability clusters

**July 23, 2026:** IGTF 1.144, gratia-probe 2.9.3
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.144](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Extended validity period of SiGNET CA within current policy (SI)
    -   Corrected tagging of DCVOTA accredited CAs in RPM packaging
-   gratia-probe 2.9.3
    -   Now compresses old log files when it rotates them

**July 21, 2026:** HTCondor 25.0.12; Upcoming 25.12.2
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 25.0.12](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-12)
    -   Access Point [Security Fix](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0001)
    -   Fix rare job router crash when removing a recently routed job
    -   Fix a bug that could cause the `arc_gahp` to crash
    -   Reduce the size of Python wheels by 84% by removing debug symbols
    -   Fix issue where tools could infinitely loop when using trust on first use
-   Upcoming
    -   [HTCondor 25.12.2](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-12-2)
        -   Access Point [Security Fix](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0001)
        -   Maintains a job index to speed up condor history queries
        -   Can now set a duration for a user's floor or priority factor
        -   DAGMan will go into cool-down if it fails to launch
        -   Improved column headers for `condor_top`
        -   Audit log is now enabled by default on the Access Point
        -   Fix rare job router crash when removing a recently routed job
        -   Fix a bug that could cause the `arc_gahp` to crash
        -   Reduce the size of Python wheels by 84% by removing debug symbols
        -   Fix issue where tools could infinitely loop when using trust on first use

**July 8, 2026:** XRootD 5.9.6, osg-ca-certs 1.143-3, osg-ce 25-4
----------------------------------------------------------------------------------------------------------------------
-   [XRootD 5.9.6-1.1](https://github.com/xrootd/xrootd/releases/tag/v5.9.6)
    -   Security fixes for
        -   HTTP protocol plugin
        -   Third-Party Copy plugin
        -   macaroons
        -   SciTokens plugin
-   osg-ca-certs 1.143-3
    -   Add root CAs for ISRG Root YE and ISRG Root YR
    -   Add subordinate CAs for Let's Encrypt YE and Let's Encrypt YR
-   osg-ce 25-4
    -   Add back frontier-squid dependency now that it's available on EL10

**June 25, 2026:** IGTF 1.143, osg-wn-client 25-4
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.143](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Replaced trust anchor for DZeScience authority by DZeScience G2 (DZ)
    -   Added new InCommon Gen 4 issuing authority and updated HLCA (US)
-   osg-wn-client
    -   Change gfal2-plugin-xrootd into a weak dependency

**June 11, 2026:** HTCondor 25.0.11; Upcoming: HTCondor 25.11.0
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 25.0.11](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-11)
    -   Fix rare EP crash when using a custom docker wrapper script
    -   Fix rare issue where `condor_dagman` would abort after a system reboot
    -   HTCondor tarballs now contain Apptainer 1.5.0
    -   HTCondor tarballs now contain Pelican 7.25.0
        -   Fix preferred-cache routing
        -   Improved proxy detection
        -   Improved authentication and checksum error messages
-   Upcoming:
    -   [HTCondor 25.11.0](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-11-0)
        -   Prevent one user's many file transfers from halting matches for all users
        -   `condor_watch_q` will gather DAGs that started after it did
        -   `condor_dag_checker` can now check submit files, sub-DAGs, and scripts
        -   Gangliad can now aggregate deltas of monotonically increasing values
        -   `condor_config_val -trace` finds a definition in a complex configuration
        -   Now able to set a duration to a user's running jobs ceiling
        -   Multi-call binaries can now be used with DAGMan
        -   Initial support for EP health checks
        -   Fix rare EP crash when using a custom docker wrapper script
        -   Fix rare issue where `condor_dagman` would abort after a system reboot
        -   HTCondor tarballs now contain Apptainer 1.5.0
        -   HTCondor tarballs now contain Pelican 7.25.0
            -   Fix preferred-cache routing
            -   Improved proxy detection
            -   Improved authentication and checksum error messages

**June 4, 2026:** Upcoming: GlideinWMS 3.11.4
----------------------------------------------------------------------------------------------------------------------
-   Upcoming
    -   [GlideinWMS 3.11.4](https://glideinwms.fnal.gov/doc.v3_11_4/history.html#development)
        -   Pilot ARM submission
        -   Correct `project_ID` reporting
        -   IdTokenGenerator uses Entry name when `GLIDEIN_Site` is not available
        -   Initial release on Enterprise Linux 10
        -   All changes and fixes from the recent [GlideinWMS 3.10.18](https://glideinwms.fnal.gov/doc.v3_10_18/history.html#stable) release

**May 28, 2026:** GlideinWMS 3.10.18
----------------------------------------------------------------------------------------------------------------------
-   [GlideinWMS 3.10.18](https://glideinwms.fnal.gov/doc.v3_10_18/history.html#stable)
    -   Adds custom scripts timeout
    -   Fixes job monitoring and a few other bugs
    -   See the CHANGELOG for important default changes

**May 22, 2026:** IGTF 1.141, Pelican 7.25.0
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.141](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added new UK eScience CA ECC hierarchy (UK)
    -   Withdrawn expiring HellasGrid2016 CA (GR)
    -   Withdrawn expiring SRCE CA (HR)
    -   Removed GPG Gen3 package signing key (GPG-KEY-EUGridPMA-RPM-3)

-   [Pelican 7.25.0](https://github.com/PelicanPlatform/pelican/releases/tag/v7.25.0)
    -   Pelican Client Changes
        -   Fixes preferred-cache routing
        -   Improves proxy detection
        -   Makes auth and checksum error more straightforward
    -   Pelican Federation Changes
        -   Improves director forwarding by applying cache storage consumption monitoring

**May 14, 2026:** gratia-probe 2.9.2, vo-client 142, HTCondor 25.0.10; Upcoming: HTCondor 25.10.1
----------------------------------------------------------------------------------------------------------------------
-   gratia-probe 2.9.2
    -   Fixes bug in 2.9.1 that prevented record delivery in the htcondor-ce probe
    
    !!! bug "Issue in previous gratia-probe-htcondor-ce release"
        If you previously installed gratia-probe-htcondor-ce 2.9.1, please move any held records back into the 
        processing directory for reprocessing:

        1.   Confirm that `PER_JOB_HISTORY_DIR` is set in your HTCondor config:  
            ```
            $ condor_ce_config_val PER_JOB_HISTORY_DIR
            ```
        1.   Move quarantined gratia records back into the per job history dir:  
            ```
            mv $(condor_ce_config_val PER_JOB_HISTORY_DIR)/quarantine/history* \
               $(condor_ce_config_val PER_JOB_HISTORY_DIR)
            ```
        1.   gratia-probe-htcondor-ce uses only `RoutedJob` ads and will move any non-`RoutedJob` ad into quarantine 
             even when functioning properly. Confirm that no re-quarantined records have a `RoutedJob` attribute:
            ```
            grep 'RoutedJob' $(condor_ce_config_val PER_JOB_HISTORY_DIR)/quarantine/history*
            ```

-   vo-client 142
    -   Add voms2-*-.cern.ch VOMS servers

-   [HTCondor 25.0.10](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-10)
    -   Add support for Ubuntu 26.04 (Resolute Raccoon)
    -   Fix reporting of `RemoteUserCPU` in parallel universe
    -   `condor_ssh_to_job` can now execute one-shot commands when using containers
    -   `condor_ssh_to_job` now enters the proper cgroup when using containers
    -   HTCondor tarballs now contain Pelican 7.24.2
-   Upcoming:
    -   [HTCondor 25.10.1](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-10-1)
        -   Several improvements to throttle and monitor DAGMan resource usage
        -   Can now automatically retry a job with a larger disk request
        -   `.chirp.config` has been moved out of the job's scratch directory
        -   Disables swap for jobs on cgroup v1 systems by default
        -   Can now append columns to `condor_(qusers|status|who)` output
        -   Allow URL style container images when file transfer is off
        -   Improvements to handling batch universe jobs
        -   Add support for Ubuntu 26.04 (Resolute Raccoon)
        -   Fixed Access Point spooled X.509 job proxy refresh
        -   Fix reporting of `RemoteUserCPU` in parallel universe
        -   `condor_ssh_to_job` can now execute one-shot commands when using containers
        -   `condor_ssh_to_job` now enters the proper cgroup when using containers
        -   HTCondor tarballs now contain Pelican 7.24.2

**April 23, 2026:** Pelican 7.24.2, gratia-probe 2.9.1, ospool-ap 25-2
----------------------------------------------------------------------------------------------------------------------
-   [Pelican 7.24.2](https://github.com/PelicanPlatform/pelican/releases/tag/v7.24.2)
    -   Fixes security vulnerability for Pelican servers
-   gratia-probe 2.9.1 and ospool-ap 25-2
    -   Gratia now reports `OSG_INSTITUTION_ID` on APs

**April 16, 2026:** osg-token-renewer 1.0.0, HTCondor 24.0.19; Upcoming: HTCondor 24.12.19
----------------------------------------------------------------------------------------------------------------------
-   [osg-token-renewer 1.0.0](https://github.com/opensciencegrid/osg-token-renewer/releases/tag/v1.0.0)
    -   Add support for a client credentials mode that bypasses OIDC authentication

    !!! warning "Possible osg-token-renewer update issue"
        Make sure that `/etc/osg/token-renewer/config.ini` is owner:group of `root:osg-token-svc` and mode `640`,
        exactly like `/etc/osg/token-renewer/config.ini.rpmnew`.  Without this fix, tokens will not be able to renew.

-   [HTCondor 25.0.9](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-9)
    -   Fix crash when a user provided Docker script produces unexpected output
    -   Now properly reports NVIDIA MIG GPU device names
    -   Fix performance problem in the htcondor2 Python ClassAd parser
    -   Fix `AllowedExecuteDuration` to be reliably enforced when no file transfer
    -   Batch grid universe jobs now tolerate a dot in the username
    -   Fix huge reported job execution times when an AP restarts
    -   HTCondor tarballs now contain Pelican 7.24.0
-   Upcoming:
    -   [HTCondor 25.8.2](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-8-2)
        -   Fix detection and reporting of NVIDIA MIG GPU attributes
        -   Add `--rocm` flag to Apptainer GPU jobs to support AMD GPUs
        -   Fix bug where jobs went on hold, but should be rerun, when using Pelican
        -   Can now use `condor_rm -transfer` to fetch whatever output is available
        -   Can now use `condor_q -aaf` to append columns to the standard output
        -   Can now run `condor_top --history` to get fast response from stored data
        -   `htcondor dag status` now includes information about file transfers
        -   `htcondor job status` and `condor_q` now report cool down state information
        -   `condor_run` no longer passes `getenv = true` to the submit file
        -   Fix `condor_ssh_to_job` for setuid Apptainer or Singularity runtimes
        -   The negotiator now knows the user's floor to avoid improper preemption
        -   The `condor_shadow` now logs information about reconnect attempts
        -   `condor_config_val` can now report configuration option's default value
        -   Fix crash when a user provided Docker script produces unexpected output
        -   Now properly reports NVIDIA MIG GPU device names
        -   Fix performance problem in the htcondor2 Python ClassAd parser
        -   Fix `AllowedExecuteDuration` to be reliably enforced when no file transfer
        -   Batch grid universe jobs now tolerate a dot in the username
        -   Fix huge reported job execution times when an AP restarts
        -   HTCondor tarballs now contain Pelican 7.24.0

**April 9, 2026:** XRootD 5.9.2, xrootd-multiuser 2.2.1, Pelican 7.24.0, xrdcl-pelican 1.6.2, xrdhttp-pelican 0.0.11, xrootd-s3-http 2.2.0, htvault-config 2.2.0
----------------------------------------------------------------------------------------------------------------------
-   [XRootD 5.9.2-1.2](https://github.com/xrootd/xrootd/releases/tag/v5.9.2)
    -   Relative path security check
    -   Fix bug in user connection monitoring report
    -   Other major and minor bug fixes
-   [xrootd-multiuser 2.2.1-1.1](https://github.com/opensciencegrid/xrootd-multiuser/releases/tag/v2.2.1-1)
    -   Fix crash with gfal-sum and macaroons
-   [Pelican 7.24.0](https://github.com/PelicanPlatform/pelican/releases/tag/v7.24.0)
    -   Significant updates to error classifications in Clients to provide users
        with more actionable/intelligible errors
    -   Add support for PKCS#11 to protect TLS credentials from unanticipated
        XRootD security vulnerabilities
    -   Caches and Origins now check for installation of a minimum required XRootD
        version on startup and cause an error if no such version is found
-   [xrdcl-pelican 1.6.2](https://github.com/PelicanPlatform/xrdcl-pelican/releases/tag/v1.6.2)
    -   Add ability to override cache endpoints via environment variable
    -   Various bug fixes
-   [xrdhttp-pelican 0.0.11](https://github.com/PelicanPlatform/xrdhttp-pelican/releases/tag/v0.0.11)
    -   Handle federation token file in drop-privileges mode
-   [xrootd-s3-http 0.6.5](https://github.com/PelicanPlatform/xrootd-s3-http/blob/main/README.md)
    -   Initial release of xrootd-s3-http in OSG repositories
-   [htvault-config 2.2.0](https://github.com/fermitools/htvault-config/releases/tag/v2.2.0)
    -   Changed to wait for a leader to be selected in a raft cluster,
        to fix a problem seen with openbao 2.5.1 and 2.5.2

**April 2, 2026:** IGTF 1.140, osdf-server 25-3
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.140](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added server TLS specific trust hierarchy for eMudhra joint trust (IN)

    !!! note
        This will be the last release to include a build with Gen3 GPG
        package signatures.
        This release also deprecates SSLeay and OpenSSL 0.x series subject name
        hashes in the trust anchor directory (i.e. based on the MD5 encoding of the
        binary encoding of the subject distinguised name). These will be removed
        after August 2026. For reference, systems distributions dependent hereon
        reached end of support in 2020 (RHEL5 ELS) or 2016 (for Debian 6 "Squeeze").

-   osdf-server 25-3
    -   Add back xrdcl-pelican dependency

**March 26, 2026:** frontier-squid 6.14, osg-pki-tools 3.7.4
----------------------------------------------------------------------------------------------------------------------
-   [Frontier-squid 6.14](http://frontier.cern.ch/dist/frontier-squid-releasenotes.txt)

    !!! note
          If you have multiple workers, you must use the [Rock cache](https://twiki.cern.ch/twiki/bin/view/Frontier/InstallSquid#Rock_cache)

    -   Addressed security vulnerability [SQUID-2025:2 Information Disclosure in Error handling](https://github.com/squid-cache/squid/security/advisories/GHSA-c8cc-phh7-xmxr)
    -   Add support for Enterprise Linux 10.
    -   Disable admin emails from shoal-agent.
    -   Changed pip3 install of obsolete Python module `netifaces` to new `netifaces-plus` to  enable shoal-agent to run on EL10.
    -   Fixed setting permissions of shoal-download directories to prevent `Permission denied` errors.
    -   During build of source RPM, download additional Python modules `cffi` and
        `typing_extensions` to support building EL9 and EL10 from source RPM on OSG
        build machines where downloading is disabled.
    -   Support updating from frontier-squid-5 to this version.
    -   [Upgrade to 6.14-1 tarball](https://github.com/squid-cache/squid/releases/tag/SQUID_6_14)
    -   Add an `ignore_vary` option to prevent Vary headers (like those from
        Cloudflare) from interfering with caching in Rock cache, and enable
        that option by default.
    -   Add a default value of `shared_transient_entries_limit 1048576` to
        reduce the chances of clashing hashes of queries while using
        multiple workers.  A clashing hash causes a query to not be cached.
        This increased value could use up to 128MB of shared memory.
    -   Restored text of error messages that appear in rare cases and that were
        missing from the previous release.
    -   Improved checks for cache memory configuration to allow multiple services to
        have their own cache memory values and to prevent reduction in configured
        cache memory during re-starts. Also, increased safety buffer of shared memory from 10% to 20%.
    -   Removed obsolete in2p3, gridpp, and triumf from `acl ATLAS_FRONTIER`.
    -   Add a patch from v7 to avoid a `slot->sameKey()` assertion error in
        `rock/RockSwapDir.cc` that has been seen with multiple workers and
        causes one worker to restart and prevent a query from being cached
        until a full restart.

-   osg-pki-tools 3.7.4
    -   Change the certificate term for osg-incommon-cert-request from
        395 days to 199 days because that is now the maximum allowed

**March 19, 2026:** IGTF 1.139; Upcoming: HTCondor-CE 25.7.0
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.139](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Update ArmeSFo CA re-issued based on SHA-2 family digest (AM)
    -   The IGTF DCVOTA assurance profile has been added. For details, please refer to
        [Domain Control Validation-Only Trust Assurance with Secured Infrastructure](https://www.igtf.net/ap/dcvota/)
-   Upcoming
    -   [HTCondor-CE 25.7.0](https://htcondor.com/htcondor-ce/v25/releases/#march-12-2026-2570)
        -   Avoids confusing error messages when no routes are defined

**March 12, 2026:** Pelican 7.23.0, HTCondor 25.0.8; Upcoming: HTCOndor 25.7.2
----------------------------------------------------------------------------------------------------------------------
-   [Pelican 7.23.0](https://pelicanplatform.org/releases)
    -   Can retrieve Pelican configuration variables from HTCondor ClassAds
    -   There is now a CacheHit field in transfer output ClassAd
    -   `PELICAN_CLIENT_PREFERREDCACHES` environment variable no longer ignored
-   [HTCondor 25.0.8](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-8)
    -   Improve AMD GPU detection when using RCOM6/HIP libraries
    -   Fix for new jobs getting kicked off LVM EP due to quantization mismatch
    -   `condor_submit` now reports an error for circular requirement expressions
    -   `condor_status` now correctly reports offline GPUs
    -   Can use use a string for `since` with `htcondor.Schedd.history()`
    -   Fix for backfill GPUs disappearing on reconfig
    -   Enable use of in-memory SciTokens cache, if disk cache not usable
    -   Fix `condor_submit` using different executables with late materialization
    -   HTCondor tarballs now contain Pelican 7.23.0
-   Upcoming
    -   [HTCondor 25.7.2](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-7-2)
        -   Improve schedd performance with large job records by sizing pipe buffers
        -   `condor_watch_q` display improvements
        -   When a job runs out of memory, report how much memory was provisioned
        -   Fix the broken `htcondor2.Schedd.refreshGSIProxy()` Python method
        -   Improve `condor_history` performance on filesystems with I/O rate limits
        -   Improve AMD GPU detection when using RCOM6/HIP libraries
        -   Fix for new jobs getting kicked off LVM EP due to quantization mismatch
        -   `condor_submit` now reports an error for circular requirement expressions
        -   `condor_status` now correctly reports offline GPUs
        -   Can use use a string for `since` with `htcondor.Schedd.history()`
        -   Fix for backfill GPUs disappearing on reconfig
        -   Enable use of in-memory SciTokens cache, if disk cache not usable
        -   Fix `condor_submit` using different executables with late materialization
        -   HTCondor tarballs now contain Pelican 7.23.0

**February 19, 2026:** osg-configure 4.3.2
----------------------------------------------------------------------------------------------------------------------
-   osg-configure 4.3.2
    -   Fix crash on EL10 due to use of a deprecated ConfigParser method

**February 12, 2026:** xrdhttp-pelican 0.0.10, HTCondor 25.0.7; Upcoming: GlideinWMS 3.11.3
----------------------------------------------------------------------------------------------------------------------
-   xrdhttp-pelican 0.0.10
    -   Fixed pre-stage permission handler to work with tokens
-   [HTCondor 25.0.7](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-7)
    -   Fix the broken `htcondor2.Schedd.refreshGPIProxy()` Python method
    -   Improve `condor_history` performance on filesystems with I/O rate limits
-   Upcoming
    -   [GlideinWMS 3.11.3](https://glideinwms.fnal.gov/doc.v3_11_3/history.html#development)
        -   Improvements and fixes to the credentials generators
        -   Able to create and advertise a key to sign SciTokens in the frontend

**February 5, 2026:** XRootD 5.9.1-1.3
----------------------------------------------------------------------------------------------------------------------
-   XRootD 5.9.1-1.3
    -   Undo patch that changes 201 response code to 200
    -   Add patch for pcks11 support

**January 29, 2026:** vo-client 1.141, htgettoken 2.6, Pelican 7.22.0, HTCondor 25.0.6; Upcoming: HTCondor 25.6.1
----------------------------------------------------------------------------------------------------------------------
-   [vo-client 1.141](https://github.com/opensciencegrid/osg-vo-config/releases/tag/release-141)
    -   Update DN of voms1.fnal.gov in des, dune, fermilab
-   [htgettoken 2.6](https://github.com/fermitools/htgettoken/releases/tag/v2.6)
    -   Update `htdecodetoken` to hide token from `ps` when the new `scitokens-verify` command is available
    -   Update `htdestroytoken -f` to find the same CA certs that `htgettoken` does
-   [Pelican 7.22.0](https://pelicanplatform.org/releases)
    -   More robust error classification in the client
    -   Fixed authentication loop issue in the client
-   [HTCondor 25.0.6](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-6)
    -   Make HTCondor Python wheel usable with the python-slim Docker image
    -   Fix problem specifying scope or audience with a Vault-managed credential
    -   Fix late materialization bug when job transform sets immutable attribute
    -   Fix problem where a backfill slot would refuse claims
    -   Fix floating point memory or disk request not fitting into some slots
    -   Fix `condor_rooster` crash when unhibernate rank was not constant
    -   Fix memory leak in the `htcondor2.JobEventLog.events()` Python method
    -   `condor_history -long` now prints attributes in alphabetical order
    -   Fix LVM setup to not timeout when creating a large volume
    -   LVM creation no longer saves meta data which eventually fills the disk
    -   HTCondor tarballs now contain Pelican 7.22.0
        -   More robust error classification in the client
        -   Fixed authentication loop issue in the client
    -   HTCondor tarballs now contain Apptainer 1.4.5
-   Upcoming
    -   [HTCondor 25.6.1](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-6-1)
        -   DAGMan now uses the new DAG file parser used by `condor_dag_checker`
        -   The condor keyboard daemon now checks idle time via systemd and Mutter
        -   Can now specify DAGMan rescue file by name
        -   Adminstrators can now require units on `retry_request_memory`
        -   Make HTCondor Python wheel usable with the python-slim Docker image
        -   Fix problem specifying scope or audience with a Vault-managed credential
        -   Fix late materialization bug when job transform sets immutable attribute
        -   Fix problem where a backfill slot would refuse claims
        -   Fix floating point memory or disk request not fitting into some slots
        -   Fix `condor_rooster` crash when unhibernate rank was not constant
        -   Fix memory leak in the `htcondor2.JobEventLog.events()` Python method
        -   `condor_history -long` now prints attributes in alphabetical order
        -   Fix LVM setup to not timeout when creating a large volume
        -   LVM creation no longer saves meta data which eventually fills the disk
        -   HTCondor tarballs now contain Pelican 7.22.0
            -   More robust error classification in the client
            -   Fixed authentication loop issue in the client
        -   HTCondor tarballs now contain Apptainer 1.4.5

**January 15, 2026:** vo-client 1.140, osdf-server 25-2
----------------------------------------------------------------------------------------------------------------------
-   [vo-client 1.140](https://github.com/opensciencegrid/osg-vo-config/releases/tag/release-140)
    -   Update DN of voms2.fnal.gov in des, dune, fermilab
-   Initial OSG 25 release of OSDF server components (osdf-server)
    -   This replaces the previous osdf-cache, osdf-origin, osdf-director, and osdf-registry packages.
    -   NOTE: Manual actions are necessary when upgrading; please see the
        [upgrade documentation](https://osg-htc.org/docs/release/updating-to-osg-25/#updating-your-osdf-cache-or-origin)

**December 15, 2025:** HTCondor 25.0.5; Upcoming: HTCondor 25.5.1
----------------------------------------------------------------
-   [HTCondor 25.0.5](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-5)
    -   Initial support for Ubuntu 24.04 on the ARM64 platform
    -   `condor_submit` checks that `output_destination` is properly specified
    -   Fix bug where AP would fail to read job credential files
    -   Fix bugs that could causes a crash in the authentication code
    -   HTCondor tarballs now contain Pelican 7.21.1
        -   User interface improvements for the HTCondor plugin
    -   HTCondor tarballs now contain Apptainer 1.4.4
-   Upcoming
    -   [HTCondor 25.5.1](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-5-1)
        -   The negotiator can now use its own concept of slot weight (not the EP's)
        -   A stuck LVM logical volume will cause the EP slot to be broken and
            then later unbroken if and when the logical volume cleanup succeeds
        -   Made the AP more efficient at building resource requests for matchmaking
        -   Initial support for Ubuntu 24.04 on the ARM64 platform
        -   `condor_submit` checks that `output_destination` is properly specified
        -   Fix bug where AP would fail to read job credential files
        -   Fix bugs that could causes a crash in the authentication code
        -   HTCondor tarballs now contain Pelican 7.21.1
            -   User interface improvements for the HTCondor plugin
        -   HTCondor tarballs now contain Apptainer 1.4.4

**December 11, 2025:** XRootD 5.9.1-1.2, xrdhttp-pelican 0.0.8, htgettoken 2.5
----------------------------------------------------------------------------------------------------------------------
-   [XRootD 5.9.1-1.2](https://github.com/xrootd/xrootd/releases/tag/v5.9.1)
    -   Two bug fixes for deadlocks observed in XCache
    -   Fix bug in XrdSecsss for a problem parsing keytabs with invalid keys
    -   Several other minor bug fixes
-   [xrdhttp-pelican 0.0.8](https://github.com/PelicanPlatform/xrdhttp-pelican/releases/tag/v0.0.8)
    -   Rebuilt to use XRootD 5.9.x
-   [htgettoken 2.5](https://github.com/fermitools/htgettoken/releases/tag/v2.5)
    -   Add htgettoken `--novaulttoken` option
    -   Add htdestroytoken `-f` option to force removal of a refresh token
    -   Fixes a few issues with httokensh

**December 4, 2025:** IGTF 1.138, GlideinWMS 3.10.17
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.138](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Add new REUNA Issuing CA and updated RPDNC for HLCA emSign Trusted Root (CL)
    -   Withdraw superseded KEK CA (JP)
    -   Update RCauth Pilot ICA G1 with extended validity period (EU)
-   [GlideinWMS 3.10.17](https://glideinwms.fnal.gov/doc.v3_10_17/history.html#stable) (EL8 and EL9 only)
    -   Support for HTCondor v2 Python bindings
    -   Updated Factory monitoring of client requests
    -   Other features and fixes. See the [CHANGELOG](https://github.com/glideinWMS/glideinwms/blob/master/CHANGELOG.md#v31017-2025-11-20) for more details

**November 20, 2025:** Pelican 7.21.1
----------------------------------------------------------------------------------------------------------------------
-   [Pelican 7.21.1](https://pelicanplatform.org/releases)
    -   User interface improvements for Pelican Client, HTCondor plugin, and Pelican Servers
    -   Provide a short circuit mechanism for Caches/Origins with outdated XRootD configuration files
    -   Other useful updates (See release notes)

**November 13, 2025:** Upcoming: HTCondor 25.4.0
----------------------------------------------------------------------------------------------------------------------
-   Upcoming
    -   [HTCondor 25.4.0](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-4-0)
        -   Job scratch space is now in a sub-directory of the execute directory
        -   HTCondor EPs can now refresh credentials during output transfers
        -   HTCondor will now create intermediate directories with output remaps
        -   `condor_watch_q` now correctly accounts for unmaterialized jobs
        -   Now able to control maximum jobs running by user on an AP
        -   HTCondor now tracks when jobs are vacated prior to running
        -   Disk space allocated to jobs now more closely matches the request

**November 6, 2025:** CVMFS 2.13.3, osg-configure 4.3.1, GlideinWMS 3.10.16; Upcoming: GlideinWMS 3.11.2
----------------------------------------------------------------------------------------------------------------------
-   [CVMFS 2.13.3](https://cvmfs.readthedocs.io/en/2.13/cpt-releasenotes.html#release-notes-for-cernvm-fs-2-13-3)
    -   Fixes a race condition with auto unmount/mount introduced in 2.13.0 that sometimes caused hung clients

    !!! note
          This fix only takes effect on a new mount, after a repository is unmounted.  It does not take effect on a live upgrade.

    -   Adds an extended `cvmfs_config status <repo>` command to help with debugging
-   osg-configure 4.3.1
    -   Update to use version 2 of HTCondor Python bindings to fix critical bug that prevented configuration of CEs on OSG 25
-   [GlideinWMS 3.10.16](https://glideinwms.fnal.gov/doc.v3_10_16/history.html#stable)
    -   Various bug fixes. See the [CHANGELOG](https://github.com/glideinWMS/glideinwms/blob/master/CHANGELOG.md#v31016-2025-09-29) for more details
-   Upcoming
    -   [GlideinWMS 3.11.2](https://glideinwms.fnal.gov/doc.v3_11_2/history.html#development)
        -   Various bug fixes. See the [CHANGELOG](https://github.com/mambelli/glideinwms/blob/release_v3_11_2/CHANGELOG.md#v3112-2025-09-08) for more details

**November 3, 2025:** HTCondor 25.0.3; Upcoming: HTCondor 25.3.1
----------------------------------------------------------------
-   [HTCondor 25.0.3](https://htcondor.readthedocs.io/en/25.0/version-history/lts-versions-25-0.html#version-25-0-3)
    -   Fix interoperability problem between HTCondor-CE 24 and 25 which manifests as a Job Router crash when upgrading the CE to HTCondor 25
    -   Fix several issues when submitting jobs with itemdata in the htcondor2 Python bindings
    -   Fix bug when `using max_idle` and `transfer_input_files` that could result in the `container_image` to be only transferred with the first job
    -   Fix problem running PyTorch jobs on multiple GPUs with newer versions of the CUDA library by providing long GPU IDs in the `CUDA_VISIBLE_DEVICES` environment variable
    -   Other bug fixes (see the version history)
-   Upcoming
    -   [HTCondor 25.3.1](https://htcondor.readthedocs.io/en/25.x/version-history/feature-versions-25-x.html#version-25-3-1)
        -   Fix interoperability problem between HTCondor-CE 24 and 25 which manifests as a Job Router crash when upgrading the CE to HTCondor 25
        -   Fix several issues when submitting jobs with itemdata in the htcondor2 Python bindings
        -   Fix bug when `using max_idle` and `transfer_input_files` that could result in the `container_image` to be only transferred with the first job
        -   Fix problem running PyTorch jobs on multiple GPUs with newer versions of the CUDA library by providing long GPU IDs in the `CUDA_VISIBLE_DEVICES` environment variable
        -   Other bug fixes (see the version history)

**October 30, 2025:** XRootD 5.9.0
----------------------------------
-   [XRootD 5.9.0-1.1](https://github.com/xrootd/xrootd/releases/tag/v5.9.0)
    -   New redirect intercept plugin for SENSE
    -   udprefresh option for xrd.network directive to allow detecting and following DNS changes when sending out monitoring information
    -   New CORS plugin for XrdHttp
    -   Per-file cache control of block size and number of blocks via CGI elements
    -   Possibility to turn off client certificate authentication for HTTPS connections
    -   Updates to registerable summary monitoring statistics
    -   Optimization of HTTP requests with sequential I/O
    -   Refactoring of the XrdThrottle plugin as an OSS plugin
    -   As with previous releases, XRootD 5.9.0 is 100% [ABI compatible](https://xrootd.web.cern.ch/abi-tracker/timeline/xrootd/) with XRootD 5.8.x and earlier releases. There is a change in ABI in the XCache plugin due to new features, but it does not affect dependencies like EOS, ROOT, FTS, etc.

**October 21, 2025:** Initial Release
-------------------------------------

This initial release contains the following notable changes compared to the current OSG 24 release in [main](../common/yum.md):

-   [HTCondor 25.0.2](https://htcondor.readthedocs.io/en/latest/version-history/lts-versions-25-0.html) (see [upgrade notes](updating-to-osg-25.md#updating-your-htcondor-hosts))
    -   New and improved Python bindings: classad2 and htcondor2
        -   Python code must be migrated to the new bindings
    -   New `condor_dag_checker` tool finds syntax and logic errors before run
    -   Add the ability to enforce memory and CPU limits on local universe jobs
    -   Add job attributes to track why and how often a job is vacated
    -   New job attribute to report number of input files transferred by protocol
    -   New `condor_q -hold-codes` produces a summary of held jobs
    -   `condor_status -lvm` reports current disk usage by slots on the EPs
    -   Add new 'halt' and 'resume' verbs to "htcondor dag"
    -   htcondor ap status now reports the AP's RecentDaemonCoreDutyCycle
    -   Can limit the number of times that a job can be released
    -   `condor_watch_q` now displays when file transfer is happening
    -   Add ability to use authentication when fetching Docker images
    -   HTCondor marks slots as broken when the slot resources cannot be released
    -   HTCondor now advertises NVIDIA driver version
    -   Improved validation and cleanup of EXECUTE directories
    -   New `primary_unix_group` submit command that sets the job's primary group
    -   Add Singularity launcher to distinguish runtime failure from job failure
    -   Container Universe jobs can now mount a writable directory under scratch
    -   New job attributes FirstJobMatchDate and InitialWaitDuration
    -   Update Python file transfer plugins to use the new Python bindings
    -   Fix incorrect environment when using Singularity and nested scratch
    -   Fix bug that could cause Python job submission to crash

-   [HTCondor-CE 25.0.1](https://htcondor.com/htcondor-ce/v25/releases/#september-29-2025-2501) (see [upgrade notes](updating-to-osg-25.md#updating-your-osg-compute-entrypoint))
    -   If upgrading from HTCondor-CE 23, ensure that you have converted the old style Job Router configuration to
        [ClassAd transform syntax](https://htcondor.com/htcondor-ce/v25/releases/#updating-to-htcondor-ce-25)

!!! question "Where are the OSDF packages?"
    `osdf-cache`, `osdf-server`, `osdf-origin` are being reworked to align more closely with upstream Pelican configurations.
    These updates will require manual intervention, which will be documented and announced upon release.

-   [Pelican 7.20.2](https://pelicanplatform.org/releases/v7.20.0) brings a variety of Client usability improvements and
    bugfixes, server UI upgrades and Cache stability/debugging enhancements.
    -   New Features and Enhancements

        -   [Client]: Modified the Client command pelican object ls to produce single column outputs for better
            piping with grep
        -   [Plugin]: Enabled the HTCondor plugin to run condor_reconfig automatically whenever it's updated
        -   [Origin]: Gave Origin admins the ability to configure the issuer URL set in the Director's
            `X-Pelican-Token-Generation` response header (used by Clients for bootstrapping automatic token generation)
        -   [Cache]: Made a variety of new XRootD metrics available via Prometheus to aid in debugging server performance

    -   Bugs Fixed

        -   [Client]: Fixed various authorization errors related to listings and recursive deletes
        -   [Client]: Fixed a bug that prevented pelican origin token create from using custom paths for private keys
        -   [Client]: Fixed a Client deadlock that occurred in some transfers
        -   [Servers]: Fixed an RPM packaging bug that overrode the OSDF's discovery URL

And the following packages in [upcoming](../common/yum.md#upcoming-software):

-   [HTCondor 25.2.1](https://htcondor.readthedocs.io/en/latest/version-history/feature-versions-25-x.html#version-25-2-1)
    -   Support for re-running a job with an increased memory request
    -   Several DAGMan improvements
    -   Several local credmon improvements
    -   Fix problem that could prevent logging of hung file transfer plugins
    -   Plus all the fixes from HTCondor 25.0.2

### Package removals ###

The following packages were removed for OSG 25:

-  `cigetcert`: CILogon CA retired
-  `cilogon-openid-ca-cert`: CILogon CA retired
-  `openbao`: available in EPEL
-  `oidc-agent`: available in EPEL
-  `vault`: Superseded by openbao

### EL10 packaging differences ###

The following OSG packages are not yet available for Enterprise Linux 10:

-   osg-pki-tools

The following changes were made to packages in EL10:

-   OSG CE:

    !!! warning "Limited testing coverage"
        Due to missing EPEL dependencies, we are not currently testing `htcondor-ce-view` or `osg-ce-slurm` in our
        nightly integration tests.
        These packages however, are still available in case sites have alternative means to install the necessary
        `ganglia` and `slurm` dependencies.
        
    -   Removed `osg-ce-torque` as Torque is not available via EPEL

-   OSG WN Client:
    -   Removed gfal2 dependency as it is not supported on EL10
