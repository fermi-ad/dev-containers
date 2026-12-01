# Devcontainer image security note

This note records the available Harbor scan evidence and the project's maintenance approach. It is **not** a claim that the image has zero vulnerabilities, that every scanner finding applies, or that findings have received formal risk acceptance.

## Derived image triage (2026-11-30)

Clean builds from the refreshed Python index (`3.12-20261022-d9d7f4f`, `sha256:d850fcadb6b9cae4563998ced7ed864ec64ad3c640ccbf1f831199f917d6096c`) succeeded for `linux/amd64` and `linux/arm64`. Both images have `ca-certificates` `2026.2.92_v9.0.319-90.3.el9_8`, curl/libcurl `7.76.1-44.el9_9.1`, and pip's vendored `certifi` `2026.10.19`. The [OS trust-store](https://access.redhat.com/errata/RHSA-2026:88459) and [certifi](https://github.com/advisories/GHSA-6q48-6c7w-9gw2) findings and the earlier curl findings no longer appear in the final images.

Trivy 0.76.2 (DB updated 2026-11-30 13:07 UTC) reported 184 High/Critical rows per architecture after updating Expat and the OpenSSH client. Of those, 126 were for `kernel-headers`, including the only Critical row. Those headers are not the running kernel; the development host's kernel and Docker daemon need separate patching. The other 58 rows per architecture cover 37 distinct advisory IDs. These are scanner matches, not a count of confirmed exploitable issues.

- **Buildx:** No High/Critical matches remained in the Docker CLI. For the three Buildx matches, the [v0.39.1 source](https://github.com/docker/buildx/tree/v0.39.1/vendor/github.com) vendors only the Docker Engine name generator and the archive module's compression subpackage, not the affected daemon handlers or tar extractors. Inspection of both installed binaries was consistent with that scope. Treat these matches as not applicable to the scanned Buildx client; assess the host's Docker Engine and any separate BuildKit daemon independently.
- **Inherited userspace:** Red Hat marks RHEL 9 Git affected by [CVE-2026-111760](https://access.redhat.com/security/cve/CVE-2026-111760), CVE-2026-105437, and CVE-2026-114466; the vendor records list no RHEL 9 fix. Do not recursively clone repositories you do not trust. Red Hat's [libxml2 erratum](https://access.redhat.com/errata/RHSA-2026:71585) lists the installed `2.9.13-14.el9_8.5` as fixed for both reported libxml2 CVEs, despite the scanner's newer fixed-version threshold. The updates resolved the OpenSSH client matches and all but one Expat finding, [CVE-2026-76641](https://access.redhat.com/security/cve/CVE-2026-76641), for which Red Hat lists Expat as affected without a RHEL 9 fix. Review pip's vendored `urllib3` and the other inherited findings before accepting residual risk. No residual risk is accepted by this note.
- **Runtime verification:** ShellCheck and 34 unit tests passed on both architectures. The Docker proxy fixture passed on `amd64`. On the local emulated `arm64` runner, `sudo` fails to load as `dev` on both the previous base and the refreshed image; the PR workflow includes a native ARM64 smoke job for this path. Its result is pending.

## Historical base-image scan evidence

Harbor's NeuVector 4.245 scan of the Python base image's multi-platform index was generated **2026-10-16 14:46 UTC** for `adregistry.fnal.gov/dev-containers/python:3.12-20261016-d9d7f4f`, index digest `sha256:505b8c4e313b20e7b562c52ffae2b2d5a282fbea5fa0e8311eba619e3098bfcc` ([Harbor artifact](https://adregistry.fnal.gov/harbor/projects/dev-containers/repositories/python/artifacts-tab); [vulnerability report API](https://adregistry.fnal.gov/api/v2.0/projects/dev-containers/repositories/python/artifacts/sha256:505b8c4e313b20e7b562c52ffae2b2d5a282fbea5fa0e8311eba619e3098bfcc/additions/vulnerabilities)). The report contained 639 High-severity rows, including 415 `kernel-headers` rows. Rows repeat CVEs across packages and platforms, so the raw count is not a count of distinct exploitable vulnerabilities.

Excluding `kernel-headers`, the report contains 81 distinct High CVE identifiers across 13 package names. The report text explicitly says Red Hat's versions are **not affected** for 16 of those identifiers. The remaining findings are scanner matches in userspace packages; they have not been individually confirmed against vendor advisories here.

This historical scan covered the previous Python base image only. See the derived-image triage above for the refreshed build and its added tools.

## Maintenance approach

The pinned Python image is the current intended base for this repository's devcontainer. Ideally, new and updated images would have zero reported vulnerabilities, but that is difficult to guarantee in practice. This devcontainer is part of the repository's container ecosystem and should be kept current when the base containers are routinely updated; its scan results should be reviewed as part of that maintenance.

The Docker socket makes the consequence of a compromised development tool higher, as explained in the [README](../README.md#this-repositorys-dev-container). This note records the scan and maintenance intent; it does not resolve every finding or constitute formal risk acceptance. PR reviewers can decide whether any specific finding needs a fix or a separate follow-up.
