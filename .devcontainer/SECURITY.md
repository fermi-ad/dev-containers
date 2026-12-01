# Devcontainer image security note

This note records the scan evidence, the scope of temporary risk acceptance, and the project's maintenance approach. It is **not** a claim that the image has zero vulnerabilities or that every scanner finding applies.

## Derived image triage (2026-12-01)

Clean builds from the refreshed Python index (`3.12-20261022-d9d7f4f`, `sha256:d850fcadb6b9cae4563998ced7ed864ec64ad3c640ccbf1f831199f917d6096c`) succeeded for `linux/amd64` and `linux/arm64`. Both images have `ca-certificates` `2026.2.92_v9.0.319-90.3.el9_8`, curl/libcurl `7.76.1-44.el9_9.1`, and pip's vendored `certifi` `2026.10.23`. The [OS trust-store](https://access.redhat.com/errata/RHSA-2026:88459) and [certifi](https://github.com/advisories/GHSA-6q48-6c7w-9gw2) findings and the earlier curl findings no longer appear in the final images.

Trivy 0.76.2 (DB updated 2026-12-01 13:06 UTC) reported 169 High rows and no Critical rows per architecture. Of those, 145 were for `kernel-headers`. Those headers are not the running kernel; the development host's kernel and Docker daemon need separate patching. The other 24 rows per architecture cover 15 distinct advisory IDs. With the same scanner and database, the previous AMD64 image had 57 non-header rows. These are scanner matches, not a count of confirmed exploitable issues.

- **Patched:** Both images have `krb5-libs` `1.21.1-10.el9_9.2`, `util-linux` `2.37.4-28.el9_9.1`, `vim-common` `8.2.2637-44.el9_9`, and pip `26.3` with vendored `urllib3` `2.8.0` and `msgpack` `1.2.4`. The corresponding previous findings no longer appear. Trivy still reports `setuptools` from pip's vendoring manifest; the verified pip wheel contains no `setuptools` package, and neither standalone nor vendored `setuptools` is importable in either checked image.

- **Buildx:** No High/Critical matches remained in the Docker CLI. For the three Buildx matches, the [v0.39.1 source](https://github.com/docker/buildx/tree/v0.39.1/vendor/github.com) vendors only the Docker Engine name generator and the archive module's compression subpackage, not the affected daemon handlers or tar extractors. Inspection of both installed binaries was consistent with that scope. Treat these matches as not applicable to the scanned Buildx client; assess the host's Docker Engine and any separate BuildKit daemon independently.
- **Inherited userspace:** Red Hat marks RHEL 9 Git affected by [CVE-2026-111760](https://access.redhat.com/security/cve/CVE-2026-111760), CVE-2026-105437, and CVE-2026-114466; the vendor records list no RHEL 9 fix. Do not recursively clone repositories you do not trust. Red Hat's [libxml2 erratum](https://access.redhat.com/errata/RHSA-2026:71585) lists the installed `2.9.13-14.el9_8.5` as fixed for both reported libxml2 CVEs, despite the scanner's newer fixed-version threshold. The updates resolved the OpenSSH client matches and all but one Expat finding, [CVE-2026-76641](https://access.redhat.com/security/cve/CVE-2026-76641), for which Red Hat lists Expat as affected without a RHEL 9 fix. The other unresolved scanner matches are for `json-glib`, `libzstd`, and `sqlite-libs`. Track those for vendor applicability review; they are not classified as fixed or inapplicable.
- **Runtime verification:** ShellCheck and 34 unit tests passed on both architectures. The Docker proxy fixture passed on `amd64`. The [native ARM64 smoke test](https://github.com/fermi-ad/dev-containers/actions/runs/46687998355/job/142787330538) passed before this update. Local ARM64 verification is emulated; rerun the native proxy smoke test in PR CI for this patch.

## Temporary risk acceptance (2026-12-01)

@beauremus accepts the remaining Git and Expat risks through 2026-12-31, only on dedicated development Docker hosts with trusted repositories, tools, and inputs. This does not authorize use with operational or shared Docker hosts or with untrusted PRs. Recheck vendor fixes for Git and Expat and triage `json-glib`, `libzstd`, and `sqlite-libs` by that date. Apply available fixes or make a new explicit decision before extending the exception.

## Historical base-image scan evidence

Harbor's NeuVector 4.245 scan of the Python base image's multi-platform index was generated **2026-10-16 14:46 UTC** for `adregistry.fnal.gov/dev-containers/python:3.12-20261016-d9d7f4f`, index digest `sha256:505b8c4e313b20e7b562c52ffae2b2d5a282fbea5fa0e8311eba619e3098bfcc` ([Harbor artifact](https://adregistry.fnal.gov/harbor/projects/dev-containers/repositories/python/artifacts-tab); [vulnerability report API](https://adregistry.fnal.gov/api/v2.0/projects/dev-containers/repositories/python/artifacts/sha256:505b8c4e313b20e7b562c52ffae2b2d5a282fbea5fa0e8311eba619e3098bfcc/additions/vulnerabilities)). The report contained 639 High-severity rows, including 415 `kernel-headers` rows. Rows repeat CVEs across packages and platforms, so the raw count is not a count of distinct exploitable vulnerabilities.

Excluding `kernel-headers`, the report contains 81 distinct High CVE identifiers across 13 package names. The report text explicitly says Red Hat's versions are **not affected** for 16 of those identifiers. The remaining findings are scanner matches in userspace packages; they have not been individually confirmed against vendor advisories here.

This historical scan covered the previous Python base image only. See the derived-image triage above for the refreshed build and its added tools.

## Maintenance approach

The pinned Python image is the current intended base for this repository's devcontainer. Ideally, new and updated images would have zero reported vulnerabilities, but that is difficult to guarantee in practice. This devcontainer is part of the repository's container ecosystem and should be kept current when the base containers are routinely updated; its scan results should be reviewed as part of that maintenance.

The Docker socket makes the consequence of a compromised development tool higher, as explained in the [README](../README.md#this-repositorys-dev-container). The temporary acceptance above does not resolve every finding or cover future findings. Reassess when the base or tools change.
