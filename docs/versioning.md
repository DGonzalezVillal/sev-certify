sev-certify versions two things separately: **certification levels**, which define what a certificate proves, and **project releases**, which define the implementation that runs the tests and the dependencies and platforms it supports. This page describes both tracks, what bumps each one, and how they are tagged and released.

To add a test, follow [How to create new tests](how-to-create-new-tests.md). The levels that exist today are listed in [Certification Level Definitions](certifications.md#certification-level-definitions).

## Contents

- [Why two tracks](#why-two-tracks)
- [The two tracks](#the-two-tracks)
  - [How vs. what](#how-vs-what)
  - [Which track owns what](#which-track-owns-what)
- [Certification versions](#certification-versions)
  - [Scheme](#scheme)
  - [What bumps the certification version](#what-bumps-the-certification-version)
  - [Test versions (V2)](#test-versions-v2)
  - [Defect fixes and errata](#defect-fixes-and-errata)
  - [Deprecating a test](#deprecating-a-test)
- [Project release versions](#project-release-versions)
  - [Scheme](#project-release-scheme)
  - [What bumps the project version](#what-bumps-the-project-version)
- [Deciding which track a change belongs to](#deciding-which-track-a-change-belongs-to)
- [Worked examples](#worked-examples)
- [Tags, releases, and milestones](#tags-releases-and-milestones)
- [Release notes template](#release-notes-template)
- [Compatibility matrix](#compatibility-matrix)
- [Adopting this scheme](#adopting-this-scheme)
- [Open questions](#open-questions)

# Why two tracks

There are two kinds of change in this repository:

- **Infrastructure and compatibility** — Beacon, Dispatch, the `sev_verify` harness, the host and guest images, and support for firmware versions, kernels, VirTEE tools (`snphost`, `snpguest`), and processor generations.
- **Certification coverage** — which features are tested, what behavior the tests validate, and what counts as a pass or a fail.

Until now both were versioned as one: the only published release is tagged `v3.0.0-1`, the same as the certification level it shipped. That tag is being removed (see [Adopting this scheme](#adopting-this-scheme)). That makes it impossible to ship an infrastructure fix without implying that what is certified has changed.

Example: `snpguest` v0.11.0 ([virtee/snpguest#145](https://github.com/virtee/snpguest/pull/145)) changed `snpguest generate id-block --family-id/--image-id` from 16 ASCII characters to 32 hex characters. ID block generation in `sev_verify/cvm_props.py` broke, so `id-block-test` and `key-derivation` failed, and `versions.env` had to hold `snpguest` at v0.10.0. Updating the harness to pass hex IDs changes *how* the test builds the ID block. It does not change the feature tested or the expected behavior. That is a project release, and certification level `3.0.0-1` stays the same.

Moving tests off CLI output and onto stable interfaces (as `sev_verify/attestation_report.py` already does for `snpguest display report`) will reduce this kind of breakage, but compatibility changes still have to be managed today.

# The two tracks

| | Certification version | Project release version |
|---|---|---|
| Answers | What does a certificate prove? | Which implementation, dependencies and platforms produced it? |
| Format | `A.B.C-D`, e.g. `3.0.0-1` | `vMAJOR.MINOR.PATCH`, e.g. `v0.1.0` |
| Defined by | Released entries in `sev_verify/cert_tests/<gen>/manifest.toml`, the pass/fail criteria of those tests, and the requirements in [certifications.md](certifications.md) and [features/](features/) | Everything else: the harness, `images/`, `modules/`, `versions.env`, workflows |
| Git tag | None. Certification levels are not tagged in git. | `v<PROJECT_VERSION>`, e.g. `v0.1.0` |
| Artifacts | None (a definition) | GitHub release with host and guest images |

The two are related but independent:

- A project release **implements** one or more certification levels.
- A certification level is **implemented by** one or more project releases, possibly with different platform support.
- **New certification levels come with a project bump.** A release that adds the features needed to run new tests (new test modules, harness capabilities, or step kinds) is a project release, and it introduces the new levels it makes available.
- **Certification levels are not tagged in git.** Only project releases get tags. Each project release's notes list the levels it implements.

Today `v0.1.0` implements the existing levels, `3.0.0-0` and `3.0.0-1` (the manifest's `max_certification_level` is `3.0.0-1`). Adding features that run new tests means a new project release, such as `v0.2.0`, that lists the new levels.

Example: certification level `3.0.0-0` includes `attestation-test`. Project release v1 supports processors through Turin. Project release v2 adds Venice. The attestation test implementation may need updating to run on Venice, but if it still validates the same behavior against the same requirements, the level stays `3.0.0-0`. Both releases implement `3.0.0-0` with different platform support.

Each project release documents both its supported platforms and dependencies and the certification levels it implements (see the [release notes template](#release-notes-template)). Infrastructure can then evolve without redefining certification every time a dependency or platform changes.

## How vs. what

> **A change to HOW a test runs is a project change. A change to WHAT a test proves is a certification change.**

- *How*: the commands a step runs, tool invocations and their argument formats, parsing, `VMProfile` launch parameters, timeouts, harness code, platform detection.
- *What*: the requirement the test checks, its assertions, its `expected_result` values, which steps are `required` versus `info`, and which tests belong to a level.

If a test's requirements or pass/fail criteria change, that is a certification change. Prefer introducing a V2 of the test over silently changing the existing definition (see [Test versions](#test-versions-v2)). Fixing a genuine defect in the original test is handled explicitly (see [Defect fixes and errata](#defect-fixes-and-errata)).

## Which track owns what

| Component | Where | Track |
|---|---|---|
| Level assignments, `max_certification_level` | `sev_verify/cert_tests/<gen>/manifest.toml` | Certification |
| Assertions, `expected_result`, step `type` of released tests | test modules under `sev_verify/cert_tests/<gen>/<level>/` | Certification |
| Level and feature requirements | [certifications.md](certifications.md), [features/](features/) | Certification |
| Commands, tool calls, parsing, `VMProfile`, timeouts inside a test | test modules | Project |
| Prerequisites (`snp_ok`) | `sev_verify/cert_tests/common/` | Project. They gate every level but certify nothing. |
| Harness (`runner`, `cli`, `vm_profile`, `guest_vsock`, `cvm_props`, `attestation_report`, `output`) | `sev_verify/` | Project |
| Host and guest images, systemd test pipeline | `images/`, `modules/` | Project |
| Pinned tools: `snphost`, `snpguest`, `beacon`, `dispatch` | [`versions.env`](../versions.env) | Project |
| QEMU, OVMF, kernel | distro packages in each `images/*/mkosi.conf` (not pinned). Versions are recorded in each certificate's Environment section. | Project |
| Processor generation support | `SUPPORTED_GENERATIONS` in `sev_verify/attestation_report.py`, `get_processor_model.py`, `processorNativeLevel` in `.github/workflows/update-certification-matrix.yml` | Project |
| SEV firmware support | Firmware ships with the platform, not the project. Handling of report versions and new firmware fields lives in the harness. | Project |
| Beacon, Dispatch | separate repositories ([AMDEPYC/beacon](https://github.com/AMDEPYC/beacon), [AMDEPYC/dispatch](https://github.com/AMDEPYC/dispatch)) with their own releases. `BEACON_TAG` is the Beacon built into the images. `DISPATCH_TAG` is the Dispatch release compatible with that Beacon, which operators need to interact with the images | Project, through the pins |
| Certification matrix, certificate issues | `README.md`, [certifications.md](certifications.md), GitHub issues | Neither (results data) |

# Certification versions

## Scheme

Certification versions use the SEV version numbering `A.B.C-D` (for example `3.0.0-1`). The four parts are:

| Part | Meaning | Examples |
|---|---|---|
| `A` | **SEV technology generation**: `1` = SEV, `2` = SEV-ES, `3` = SNP, `4` = TIO, `5` = RMPOPT (per AMD's SEV naming) | `3` = SNP |
| `B` | **Chip release** within that technology generation | `3.0` = EPYC 7003 (Milan). `3.1` = EPYC 9004 (Genoa) and 8004. `4.0` = EPYC 8005 (Sorano). Sorano is Turin generation silicon without TIO, so it falls between generations 3 and 4. `4.1` = EPYC 9005 (Turin). `5.0` = EPYC 9006 (Venice). |
| `C` | **Current upstreaming version**. It is currently `0`. That number is handled outside the project and is not tracked in this repository. | `0` |
| `D` | **Certification number** for that chip release. It goes up each time a new certification version is released for a chip release that already exists. | `3.0.0-0` (attestation), `3.0.0-1` (adds key derivation, snphost config & commit, and ID block) |

The harness already enforces two rules:

- **Levels are cumulative.** A level is achieved only if every earlier level in the manifest also ran and passed (`_highest_certified_level` in `sev_verify/cli.py`).
- **Only released levels count.** `max_certification_level` in the manifest caps the achievable level, so tests can be developed at a higher level without affecting certificates.

**Policy:** a level is **released** when `max_certification_level` is raised to include it in the project release that ships it. The release notes list the level. A released level's test set and pass/fail criteria are frozen. No git tag is created for the level.

## What bumps the certification version

A certification change never edits a released level. It lands in a **new, unreleased level**, which becomes the next `D` for its chip release (for example `3.0.0-2` after `3.0.0-1`). A chip release that does not have a manifest yet starts at `-0`, for example `3.1.0-0`, and a feature for a newer processor goes into that chip release's manifest. `C` is not changed by the rules in this section.

Changes that require a new level:

- **A new test.** Add it at the newest unreleased level, never an older one (this rule is already in [How to create new tests](how-to-create-new-tests.md#add-a-test)).
- **New assertions in an existing test** (expanded coverage). Add a V2 of the test or a new test at the new level.
- **Tightened or changed pass/fail criteria.** This includes a different `expected_result`, an `info` step becoming `required`, or a stricter comparison. Add a V2 at the new level.
- **Changed requirements** in [certifications.md](certifications.md) or a feature page for a released level. Add a V2 at the new level.
- **A false pass in a released test.** Add a V2 at the new level and [deprecate](#deprecating-a-test) the original. See [Defect fixes and errata](#defect-fixes-and-errata).
- **Removing or loosening a requirement.** A released test is never deleted from a level. If its requirement turns out to be wrong, add a V2 with the corrected requirement at the new level and [deprecate](#deprecating-a-test) the original. This is a certification change, so it is a MINOR bump.

Changes that release a level:

- **Raising `max_certification_level`.** This publishes the level. Ship it in a project release (MINOR) and list it in that release's notes. No git tag is created for the level.

Changes that never bump the certification version: anything on the *how* side, such as tool argument formats, harness refactors, new platform or dependency support, timeouts, and logging.

## Test versions (V2)

When a released test's requirements or criteria must change, add a new version alongside it:

- Name it `<test>-v2` in the manifest (for example `id-block-test-v2`) and create the module as `<test>_v2.py` in the new level's folder.
- Write the `description` so it states what V2 proves that V1 does not.
- Leave V1 and its level untouched. Because levels are cumulative, V1 keeps running in every run that reaches V2's level, so it must stay working, unless V1 is [deprecated](#deprecating-a-test). Infrastructure fixes to V1 are project changes as usual.
- Move logic that V1 and V2 share to `sev_verify/cert_tests/common/`.

## Defect fixes and errata

A defect is a test that does not check what its level's documented requirement says. Fix defects explicitly, never as a silent edit.

- **False failure** (the test rejects platforms that meet the requirement, e.g. a wrong expected string or a timeout too short for large hosts): fix it in place. It is a project PATCH and the level is unchanged. Previously failed OSes can simply re-run. Mention it in the release notes.
- **False pass** (the test accepts behavior the requirement says to reject, e.g. a comparison that never ran): the fix rejects reports that used to pass, so it changes what passing proves. Fix it as a **V2**, never in place:
  - Add `<test>-v2` at the next unreleased level (see [Test versions](#test-versions-v2)). This is a certification change and a project MINOR.
  - [Deprecate](#deprecating-a-test) the original test. Its results can no longer be trusted, so the harness stops running it.
  - Add an *Errata* entry under the original level in [certifications.md](certifications.md). Include the date, a description, the V2 and project release that replace the test, and which earlier releases were affected.
  - List the erratum in the project release notes.
  - Mark certificates for the original level produced by affected releases for re-run, for example with a `cert-erratum` label on their issues.

Example erratum (illustrative: the defect, dates and release numbers are made up). It goes under the level's heading in [certifications.md](certifications.md):

```markdown
### Errata

#### 2027-01-15: `id-block-test` did not check the report policy (`3.0.0-1`)

- **Defect:** `id-block-test` compared `guest_svn`, `family_id` and `image_id` with the ID block, but not `policy`. A report with the wrong policy passed. This is a false pass.
- **Requirement:** [ID block](features/id-block.md) requires the guest policy to match the ID block.
- **Fix:** new level `3.0.0-2` adds `id-block-test-v2`, which also compares `policy`, in project release `v0.2.0`. `id-block-test` is deprecated and no longer runs. The requirement itself does not change.
- **Affected:** certificates produced with `v0.1.0` for `3.0.0-1`, on any processor generation where the test ran.
- **Action:** re-run on `3.0.0-2` with `v0.2.0`. Their issues carry the `cert-erratum` label until a `3.0.0-2` result replaces them.
```

The release notes for `v0.2.0` list the same entry under *Errata*, so the project release and the level point to each other.

## Deprecating a test

A released test is never deleted. When its results can no longer be trusted, for example after a false pass is fixed by a V2, it is **deprecated**:

- **Manifest:** the entry stays, marked with `deprecated = "<reason>"` and `superseded_by = "<test>-v2"` (proposed fields, see [Adopting this scheme](#adopting-this-scheme)). The test module and its history stay in the repository.
- **Harness:** a deprecated test does not run. It is reported as skipped, with the reason, so results show that it existed and why it did not run. Running the original level, for example `-v 3.0.0-1`, no longer executes it.
- **certifications.md:** the test stays in the level's table, struck through and linked to its erratum and its replacement, for example `~~id-block-test~~ (deprecated, see errata; replaced by id-block-test-v2 at 3.0.0-2)`.
- **Level status:** a level is achieved if every non-deprecated test in it passes and every earlier level is achieved. A deprecated test is reported as skipped with its reason. It is not counted as a pass or a fail, and it does not block the level.
- **Certificates:** certificates issued at the level before the deprecation become invalid as soon as the V2 is created. Their issues get the `cert-erratum` label, and the affected hosts must be re-run as soon as possible. A certificate stays invalid until a re-run passes.

If the "fix" really adopts a new or stricter reading of an ambiguous requirement, it is a requirement change, so add a V2. When in doubt, choose V2.

# Project release versions

<a id="project-release-scheme"></a>
## Scheme

Project releases use [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`. The current version is **`PROJECT_VERSION` in [`versions.env`](../versions.env)** (currently `0.1.0`), and the git tag is the same number with a `v` prefix (`v0.1.0`).

While a version is being developed, `PROJECT_VERSION` carries a `-dev` suffix, for example `0.2.0-dev`. This is the version the `devel` builds report, so a development result never looks like a release. The release is cut in three steps:

1. The last commit before the release removes the suffix (`0.2.0-dev` becomes `0.2.0`).
2. The tag `v0.2.0` is pushed, and the release images are built.
3. Starting the next version sets `PROJECT_VERSION` to the next number with `-dev`, for example `0.3.0-dev`.

A tag must never be pushed while `PROJECT_VERSION` still ends in `-dev`.

Why semver:

- Release consumers have to know whether they can upgrade without changing their setup. Consumers are operators running Dispatch with the host images, users running `sev_verify` standalone, and automation that reads result JSON and certificate issues (`beacon-report.sh`, `update-certification-matrix.yml`). Semver says exactly that.
- Project numbers must not look like certification levels. `v1.x` cannot be mistaken for level `3.0.0-1`, whereas `v3.x` could be.

## Where the version lives

`PROJECT_VERSION` in `versions.env` is the single number that is bumped, and everything else follows it:

| Consumer | How it follows `PROJECT_VERSION` |
|---|---|
| Git tag and GitHub release | Tag `v<PROJECT_VERSION>` (e.g. `v0.1.0`). `build-and-release.yml` builds the host and guest images when a `v*` tag is pushed and titles the release `SEV Certify vX.Y.Z`. |
| `sev-verify` package (`pyproject.toml`) | Set to the same number. The package is one part of the project, so it does not carry its own version. |
| Result JSON and Markdown, certificate issues | `sev_verify/environment.py` reads `PROJECT_VERSION` into the result's `environment.project_version` (from `versions.env` at the repository root in a checkout, or from the copy the host image build places in `sev_verify/` of the installed package), which the Markdown report prints and `beacon-report.sh` appends to the certificate issue title. |

The `-dev` suffix is removed in the release commit, and the tag is pushed from that commit. `PROJECT_VERSION` is not an upstream release tag, so `make check-versions` and the release workflow accept it without checking it against GitHub.

A **supported processor** is one the harness recognizes. Certificates show which supported processors have been validated for a level. A project release's **supported dependencies** are the versions pinned in `versions.env` plus the distro packages in its images. Other versions passed with `--snphost-path`, `--snpguest-path`, `--qemu-binary` or `--ovmf` are best effort.

## What bumps the project version

If a release contains several changes, the highest bump wins.

**MAJOR** (an operator has to change something, or something that worked stops working):

- Dropping a processor generation, OS image, firmware version, or certification level that a previous release supported.
- Incompatible changes to the `sev_verify` CLI (removed or renamed flags, changed defaults that change behavior).
- Incompatible changes to the result format (the JSON `schema_version` major), or to the issue titles, labels, or milestones that automation relies on.
- Incompatible changes to the test-authoring API (`Step`, `StepContext`, `VMProfile`, manifest fields) that break existing test modules.
- A `BEACON_TAG` bump that needs a different Dispatch than the previous release. Operators have to change their Dispatch setup, and `DISPATCH_TAG` moves with it.

**MINOR** (new support or capability, backward compatible):

- Adding a processor generation (e.g. Venice), an OS image, or support for a firmware version.
- Bumping a pinned tool in `versions.env` (`SNPHOST_TAG`, `SNPGUEST_TAG`, `BEACON_TAG`, compatible `DISPATCH_TAG`), including any harness changes needed to keep tests working with it.
- Supporting new firmware or request fields so that existing tests run on new platforms.
- Implementing a newly released certification level (raising `max_certification_level`).
- New harness features: new CLI flags, step kinds, or `VMProfile` fields, and additive result fields (`schema_version` minor).

**PATCH** (fixes only, with no new support and no interface change):

- Bug fixes in the harness, images, modules or workflows.
- False-failure test defect fixes. A false pass is not a PATCH: it is a V2 at a new level, which is a MINOR (see [Defect fixes and errata](#defect-fixes-and-errata)).
- Upstream patch-level pin bumps (e.g. `v0.9.0` to `v0.9.1`) with no harness changes.
- Rebuilding images to pick up distro package updates (kernel, QEMU, OVMF, security fixes). **Never replace the assets of a published release.** The build workflow deletes and recreates a release when its tag is pushed again, so cut a new PATCH instead.

**No release needed**:

- Documentation-only changes (the build workflow already ignores `docs/**` and `**.md` on push).
- Certification matrix and certificate issue updates.
- CI changes that do not affect the images or the harness (e.g. lint).

# Deciding which track a change belongs to

```mermaid
flowchart TD
    A[Change] --> B{Does it change WHAT a released-level test proves?<br/>requirements, assertions, expected_result,<br/>required vs info, tests in a level}
    B -- No --> P{Project impact}
    B -- Yes --> C{Was the test failing to match its<br/>documented requirement?}
    C -- Yes --> D{False pass?}
    D -- No --> P1[Fix in place<br/>project PATCH]
    D -- Yes --> E[V2 at the next unreleased level<br/>deprecate the old test + erratum<br/>re-run affected certificates<br/>project MINOR]
    C -- No --> F[New test or test V2<br/>at a new unreleased level]
    F --> G[Release the level in a project MINOR bump<br/>raise max_certification_level]
    P --> H{Breaks an operator, CLI,<br/>result format, or drops support?}
    H -- Yes --> MAJ[MAJOR]
    H -- No --> I{Adds platform, firmware, OS,<br/>dependency bump or feature?}
    I -- Yes --> MIN[MINOR]
    I -- No --> J{Changes shipped images or harness?}
    J -- Yes --> PAT[PATCH]
    J -- No --> NONE[No release]
```

Checklist for a PR description:

- [ ] **Does this change what any released-level test proves?** If yes: new level or V2. A false pass is a V2 with the old test deprecated and an erratum on the old level.
- [ ] **Does a test in a released level still check the same requirement with the same pass/fail criteria?** If yes, the change is infrastructure only.
- [ ] **Does it change `versions.env`, an image, platform detection, or firmware handling?** Note the project bump (MINOR or PATCH).
- [ ] **Does it remove support, or change the CLI, result format, or Dispatch/Beacon compatibility?** Then it is MAJOR.
- [ ] State both impacts in the PR, e.g. `Certification: none` / `Project: minor`.

# Worked examples

| Change | Certification | Project | Why |
|---|---|---|---|
| `snpguest` v0.11.0 changes `generate id-block` IDs from ASCII to hex; `cvm_props.py` passes hex and `SNPGUEST_TAG` is bumped | none (`3.0.0-1` unchanged) | MINOR | Same ID block fields checked, same rejections expected. Only the tool invocation changed. |
| Add Venice (EPYC 9006) support so the existing 3.0 tests run there (`SUPPORTED_GENERATIONS`, `get_processor_model.py`, matrix mapping, attestation test tweaks) | none | MINOR | Same behavior validated on a new platform. Venice-native features would be new 5.0 levels. |
| Key derivation: send the new request fields that Venice or firmware 1.59 expects, so `key-derivation` keeps working | none | MINOR | Still validates the same derived-key behavior. |
| Key derivation: add assertions that the new fields actually change or bind the derived key | new level (`key-derivation-v2` or a new test) | MINOR when the level is released | Expands what is certified. |
| Bump `SNPHOST_TAG` `v0.9.0` → `v0.10.0`, no test changes | none | MINOR (PATCH if upstream patch release) | Changes the supported dependency set. |
| Bump `BEACON_TAG` to a Beacon that needs a newer Dispatch, so `DISPATCH_TAG` moves with it | none | MAJOR | Operators must change their Dispatch setup to interact with the images. |
| Add a new test (e.g. memory hotplug for `3.1.1-0`) | new level | MINOR | New coverage. Adding it needs a project release, and that release introduces the level. |
| Tighten criteria: `id-block-test` must also reject an additional malformed ID block | new level with `id-block-test-v2` | MINOR when released | Changes what passing proves. |
| Defect, false failure: a step times out on large hosts | none | PATCH | Requirement unchanged. Affected OSes re-run. |
| Defect, false pass: a handler compared the wrong report field, so mismatches passed | new level with `<test>-v2`; the old test is deprecated; erratum on the old level | MINOR | The fix changes what passing proves. The old result is untrusted, so the old test stops running and affected certificates are re-run. |
| Add host and guest images for a new OS release | none | MINOR | New supported OS. |
| Drop an OS image or a processor generation | none | MAJOR | Removes support. |
| Add `project_version` to the result JSON | none | MINOR | Additive result field. |
| Fix a typo in a feature page | none | none | Documentation only. |

# Tags, releases, and milestones

| What | Name | Created by | Notes |
|---|---|---|---|
| Project release | tag `v<PROJECT_VERSION>`, GitHub release "SEV Certify vX.Y.Z" | bumping `PROJECT_VERSION` in `versions.env`, then pushing the matching tag (`build-and-release.yml` builds on `v*`) | Host and guest `.efi` assets. Body follows the [template](#release-notes-template). |
| Development build | `devel` | every push to `main` | Rolling pre-release, rebuilt in place. Reports `PROJECT_VERSION` with its `-dev` suffix, so its results are marked as development. Whether certification runs may use it is open (see [Open questions](#open-questions)). |
| Certification level | none in git | not applicable | Levels are listed in the release notes and in `max_certification_level` in the manifest. Only project releases are tagged. |
| Certificate | issue with milestone `cA.B.C-D` and labels `certificate`, `os-*`, `proc-*` | `beacon-report.sh` from `certified_level` | Existing format. `update-certification-matrix.yml` parses `^c(\d+\.\d+)`, so do not rename these milestones. |
| Certification level planning | milestone `cA.B.C-D`, the same milestone that holds that level's certificates | maintainers | Test work for a level (new tests, V2s, errata) is tracked on that level's milestone. |
| Project planning | milestone `vX.Y.Z`, one per project release | maintainers | Harness, image, and tool work for that release is tracked on it. |

How they relate:

- Every project release lists the certification levels it implements.
- Every certificate records the project release that produced it, next to the level and environment it already records. The result JSON has it as `environment.project_version`, the Markdown report prints it, and the certificate issue title carries it (see [Where the version lives](#where-the-version-lives)).
- A certificate is identified by *level + project release + platform*, e.g. `3.0.0-1` produced by `v0.1.0` on EPYC 7003.

# Release notes template

Use this as the GitHub release body for every `vX.Y.Z`. The values shown are examples:

```markdown
# SEV Certify vX.Y.Z

One-paragraph summary.

## Certification levels implemented
| Generation | Manifest | Levels (up to max_certification_level) | Change since previous release |
|---|---|---|---|
| 3.0 | c3_0 | 3.0.0-0 – 3.0.0-1 | none / newly released: 3.0.0-2 / erratum: ... / deprecated tests: ... |

## Supported platforms

A processor is **supported** in a release when the harness recognizes it. Status shows whether that release has certificates for it.

| Processor | Series | Status |
|---|---|---|
| Milan | EPYC 7003 | recognized, validated (certificates for the implemented levels) |
| Genoa | EPYC 9004 | recognized only |
| Sorano | EPYC 8005 | recognized only |
| Turin | EPYC 9005 | recognized only |

SEV firmware validated: <versions>

## OS images
Host and guest images: centos-10, debian-13, ...

## Pinned dependencies (versions.env)
| Component | Version |
|---|---|
| snphost | v0.9.0 |
| snpguest | v0.11.0 |
| beacon | v1.1.0 |
| dispatch (run on the Dispatch Host; the release compatible with the Beacon above) | v1.1.0 |

QEMU, OVMF and the kernel come from each OS image's distro packages. Per-image
versions are in each certificate's Environment section. The package manifests
are only generated when the image build runs with `GENERATE_MANIFEST=yes`.

## Changes
### Breaking
### Added
### Fixed

## Errata
None / <level>: <description>, affected releases <...>
```

# Compatibility matrix

Keep one row per project release here, updated when the release is cut.

| Project release | Certification levels | Processors | snphost | snpguest | beacon | dispatch |
|---|---|---|---|---|---|---|
| `v0.1.0` (current, `PROJECT_VERSION`) | 3.0.0-0 – 3.0.0-1 | Milan (EPYC 7003) validated; Genoa, Sorano, Turin recognized only | v0.9.0 | v0.11.0 | v1.1.0 | v1.1.0 |

# Adopting this scheme

These changes are needed to make the policy effective. None of them are implemented yet.

- Record the existing levels (`3.0.0-0`, `3.0.0-1`) in the `v0.1.0` release notes. No `cert-*` tags are created.
- Remove the legacy tag `v3.0.0-1` and its GitHub release. It is the only versioned tag today and is marked Latest, so `v0.1.0` becomes the Latest release when it is published.
- Merge the existing `v3.0.0-0`, `v3.1.0-0` and other level-named `v*` milestones into the matching `c*` milestones, so each level has one milestone. The `c` prefix is kept because `update-certification-matrix.yml` parses it.
- Set the `sev-verify` package version in `pyproject.toml` to `PROJECT_VERSION`, and keep the two equal from then on.
- Cut project releases by removing the `-dev` suffix from `PROJECT_VERSION`, pushing the matching `v<PROJECT_VERSION>` tag, and then setting the next version with `-dev`. The current value is `0.1.0`.
- Replace the release body in `build-and-release.yml` ("OS images for … certification") with the [template](#release-notes-template), filled from `versions.env` and the manifests where possible.
- Add an *Errata* subsection to each released level in [certifications.md](certifications.md).
- Add `deprecated` and `superseded_by` fields to the manifest, and make the harness skip a deprecated test and report the reason instead of running it.

# Open questions

1. **Certification on development images.** Should official certification runs happen only on official releases, or can they also run on `devel` images? Only releases means every certificate maps to a tag, and fixes on `main` wait for the next release. Allowing `devel` means certificates would show a `-dev` version.
2. **Should we currently be working on `0.1.0-dev`?** `versions.env` currently holds `0.1.0` without the suffix. If `v0.1.0` has not been released yet, the work in progress (the versioning PR and the tools bump) belongs to `0.1.0-dev`, and the suffix should be added now.
