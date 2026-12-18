title: OSG 26 News

OSG 26 News
===========

**Supported OS Versions:** EL8, EL9, EL10 (see [this document](supported_platforms.md) for details)

OSG 26 is the fourth release series following our [annual release schedule](release_series.md).
The initial release includes GlideinWMS 3.11.4, HTCondor 26.0.1, HTCondor 26.1.0, HTCondor-CE 26.0.1, and XRootD 6.2.0.

OSG 26 will be supported for [approximately two years total](release_series.md#series-life-cycle).

For notes on upgrading to OSG 26, visit the [OSG 26 upgrade instructions page](updating-to-osg-26.md).

!!! info "OSG 24 end-of-life"
    Following our [release series support policy](release_series.md#series-life-cycle),
    OSG 24 has reached its end-of-life and will no longer be supported with the release of OSG 26.

Announcements
-------------

Updates to critical packages are also announced by email and are sent to the following recipients and lists:

-   [Registered administrative contacts](../common/registration.md#registering-resources)
-   [site-announce@osg-htc.org](https://groups.google.com/u/1/a/osg-htc.org/g/site-announce)
-   [software-discuss@osg-htc.org](https://groups.google.com/a/osg-htc.org/g/software-discuss)

Latest News
-----------

**December 17, 2026:** HTCondor 26.0.3; Upcoming: 26.2.2
----------------------------------------------------------------------------------------------------------------------
-   [HTCondor 26.0.3](https://htcondor.readthedocs.io/en/26.0/version-history/lts-versions-26-0.html#version-26-0-3)
    -   [Security Fixes](https://htcondor.org/security/vulnerabilities/):
        -   [HTCONDOR-2026-0003](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0003)
        -   [HTCONDOR-2026-0004](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0004)
        -   [HTCONDOR-2026-0005](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0005)
        -   [HTCONDOR-2026-0006](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0006)
        -   [HTCONDOR-2026-0007](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0007)
        -   [HTCONDOR-2026-0008](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0008)
    -   Improved kernel tuning for cgroup v2 systems
    -   Improved GPU utilization reporting
    -   Fix bug calculating TransferOutQueued
    -   Fix bug where late materialization jobs submitted on hold started idle
    -   Improved handling of Ctrl+C by `condor_watch_q`
    -   Fix bug where lower priority jobs were not scheduled with slots available
    -   Fix recent bug where the `HOLD_IF_DISK_EXCEEDED` policy never evicted jobs
    -   Fix `condor_watch_q` bug to show the correct job state after a checkpoint
    -   Fix `condor_shadow` job history rotation to not lose epoch records
    -   Fix `condor_userprio` bug to not show bogus resource usage when none exists
    -   Fix a bug that could cause the schedd to exit when `$$()` expansion fails
    -   HTCondor now closes files as the job owner to work better with Lustre

-   Upcoming
    -   [HTCondor 26.2.2](https://htcondor.readthedocs.io/en/26.x/version-history/feature-versions-26-x.html#version-26-2-2)
        -   [Security Fixes](https://htcondor.org/security/vulnerabilities/):
            -   [HTCONDOR-2026-0003](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0003)
            -   [HTCONDOR-2026-0004](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0004)
            -   [HTCONDOR-2026-0005](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0005)
            -   [HTCONDOR-2026-0006](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0006)
            -   [HTCONDOR-2026-0007](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0007)
            -   [HTCONDOR-2026-0008](https://htcondor.org/security/vulnerabilities/HTCONDOR-2026-0008)
        -   Add organized output submit commands to put job results in directories
        -   Better detection and isolation of GPUs
        -   Improved handling of mixed mode networking (IPv4 and IPv6)
        -   The job ad now contains attributes to monitor memory request and usage
        -   Improved batch grid universe to specify the number of CPUs and machines
        -   Incremental improvements to HTCondor annexes
        -   Removed the deprecated legacy DAGMan file parser
        -   Improved kernel tuning for cgroup v2 systems
        -   Improved GPU utilization reporting
        -   Fix bug calculating TransferOutQueued
        -   Fix bug where late materialization jobs submitted on hold started idle
        -   Improved handling of Ctrl+C by `condor_watch_q`
        -   Fix bug where lower priority jobs were not scheduled with slots available
        -   Fix recent bug where the `HOLD_IF_DISK_EXCEEDED` policy never evicted jobs
        -   Fix `condor_watch_q` bug to show the correct job state after a checkpoint
        -   Fix `condor_shadow` job history rotation to not lose epoch records
        -   Fix `condor_userprio` bug to not show bogus resource usage when none exists
        -   Fix a bug that could cause the schedd to exit when `$$()` expansion fails
        -   HTCondor now closes files as the job owner to work better with Lustre

**December 15, 2026:** XRootD 6.2.2-1.2
----------------------------------------------------------------------------------------------------------------------
-   XRootD 6.2.2-1.2
    -   Fix random crashes in Pelican cache servers

**December 10, 2026:** IGTF 1.149, HTCondor-CE 25.0.15, XRootD Monitoring Shoveler 2.4.0, xrootd-s3-http 0.6.10, htgettoken 2.7, CVMFS 2.14.2, GlideinWMS 3.11.5, XRootD 6.2.2-1.1
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.149](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added RPDNC namespaces aligned with GEANT TCS and TENET CPS v2.3 (EU,ZA)
-   [HTCondor-CE 26.0.3](https://htcondor.com/htcondor-ce/v26/releases/#december-10-2026-2603)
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

**November 16, 2026:** IGTF 1.148
----------------------------------------------------------------------------------------------------------------------
-   CA certificates based on [IGTF 1.148](http://dist.eugridpma.info/distribution/igtf/current/CHANGES)
    -   Added InCommon (DC=org,DC=incommon) RPDNC namespace also to emigtfc5r1 (US)  
        \[this is part one of a two-step transitioning process for CertiNext/InCommon\]

**November 13, 2026:** Initial Release
--------------------------------------


This initial release contains the following notable changes compared to the current OSG 25 release in [main](../common/yum.md):

-   [HTCondor 26.0.1](https://htcondor.readthedocs.io/en/26.0/version-history/lts-versions-26-0.html#version-26-0-1) (see the [HTCondor upgrade notes](https://htcondor.readthedocs.io/en/26.0/version-history/upgrading-from-25-0-to-26-0-versions.html) and the [OSG upgrade notes](updating-to-osg-26.md#updating-your-htcondor-hosts))
    -   Initial implementation of the common files feature, where immutable files may only be transferred once when jobs run on the same execution point
    -   New self-service annex mode that works with any Slurm cluster
    -   `condor_dag_checker` can now check submit files, sub-DAGs, and scripts
    -   Several improvements to throttle and monitor DAGMan resource usage
    -   New DAGMan `TOLERANCE` which gives fine control over what is a failure
    -   Added weak dependencies to DAGMan
    -   HTCondor now detects AMD GPUs that use ROCM 7
    -   Container universe adds the detected GPU flag to the container command line
    -   Several improvements to the `condor_credmon`
    -   Administrators can now require units on memory and disk requests
    -   Can now append columns to `condor_q`, `condor_qusers`, `condor_status`, and `condor_who` output
    -   Can now automatically retry a job with a larger disk request
    -   Initial support for EP health checks
    -   `condor_config_val` `--trace` finds a definition in a complex configuration
    -   Can now set a duration for a user's ceiling, floor, or priority factor
    -   New metric daemon that can export metrics to Prometheus and Ganglia
    -   Add CCB Tunneling for daemons with no outbound network connectivity
    -   The CCB can now proxy connections with both ends on private networks
    -   Can now maintain a job index to speed up common condor history queries
    -   `condor_rm` now accepts the `-held` option

-   [HTCondor-CE 26.0.1](https://htcondor.com/htcondor-ce/v26/releases/) (see [upgrade notes](updating-to-osg-26.md#updating-your-osg-compute-entrypoint))

-   [Pelican 26.0.2](https://github.com/PelicanPlatform/pelican/releases/tag/v26.0.0) brings usability enhancements, a new Collections feature for delegating access management, a web-based client for Origins, and other features and bug fixes (see [upgrade notes](updating-to-osg-26.md#updating-your-osdf-cache-or-origin)):
    -   New Features and Enhancements
        -   [Origin]: New registration view for Origins
        -   [Origin]: HTTPS/WebDav, Globus, S3/Blob added as V2 Pelican backends
        -   [Client]: Client agent now has remote transfer server functionality
        -   [Client]: Error messages are more human readable
        -   [Origin]: Web client added
        -   [Cache]: Per-origin fair scheduler added to prevent single slow Origin from blocking a Cache’s other transfers
        -   [Client] Now infers destination filename when uploading to a directory
        -   [Origin] Added a standalone mode for the Origin, which allows the Origin to be its own federation
        -   [Origin] Per namespace IssuerJwks for embedded OAuth2 Issuer
        -   [Origin] Added pstore, an Origin storage backend that uses Cache V2 block store as an Origin’s primary data store rather than as a Cache
        -   [Origin] Added POSC, object metadata tracking/publishing to the V2 Origin
    -   Bugs Fixed
        -   [Origin] Added CORS support for the embedded OIDC issuer endpoints
        -   [Origin/Cache] All issuer keys registered at startup, not just lexicographically-first one
        -   [Client] No longer download a collection as if it were an object
        -   [Client] List a plain object instead of claiming listings are unsupported against POSIX V2 Origins
        -   [Origin] Added OPTIONS /  handler, no longer returns 405 #3626
        -   [Client] PelicanFS now forwards transfer options to the transfer jobs it creates
        -   [Client] Improve Director-response Cache keys and reuse #3655
        -   [Client] Upload now uses scopes with storage.modify if Client.EnableOverwrites is set
        -   [Servers] Added token clock skew tolerance to account for differences across servers

    - Pelican 26.0.2 also includes all of the features and fixes from [Pelican 7.27.1](https://github.com/PelicanPlatform/pelican/releases/tag/v7.27.1)

-   GlideinWMS 3.11.4 (see [upgrade notes](updating-to-osg-26.md#updating-your-glideinwms-frontend))

-   XRootD 6.2.0
    -   Many fixes and features; see [release announcement for 6.0.0](https://listserv.slac.stanford.edu/scripts/wa.exe?A2=XROOTD-L;8f4e2464.2302&FT=&P=3558585&H=N&S=) and [releases pages](https://github.com/xrootd/xrootd/releases)

-   Upcoming
    -   [HTCondor 26.1.0](https://htcondor.readthedocs.io/en/26.x/version-history/feature-versions-26-x.html#version-26-1-0)
        -   Add `htcondor cluster` tool to profile jobs and identify problems
        -   `condor_gpu_discovery` identifies integrated GPUs that share host memory
        -   The DAGMan Node Status file can be written in JSON format
        -   Can now limit job's usage of compressed swap (zswap) on newer platforms
        -   All changes from the recent 26.0.1 release


### Package removals ###

The following packages were removed for OSG 26:


-   `osg-ca-certs-updater`: we recommend alternative means for automatically updating the osg-ca-certs RPM
-   `osg-pki-tools`: we recommend using Let's Encrypt certificates where possible. For IGTF certificates, contact your institution.
