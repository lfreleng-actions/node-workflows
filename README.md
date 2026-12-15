<!--
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: 2026 The Linux Foundation
-->

# 🛠️ Node.js Reusable Workflows

<!-- prettier-ignore-start -->
<!-- markdownlint-disable-next-line MD013 -->
[![Linux Foundation](https://img.shields.io/badge/Linux-Foundation-blue)](https://linuxfoundation.org/) [![Source Code](https://img.shields.io/badge/GitHub-100000?logo=github&logoColor=white&color=blue)](https://github.com/lfreleng-actions/node-workflows) [![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
<!-- prettier-ignore-end -->

Reusable GitHub workflows that build, test, audit and release Node.js
projects for the Linux Foundation. The workflows support both
GitHub-native projects and projects where Gerrit serves as the source
of truth (dispatched through gerrit_to_platform).

## Workflow Inventory

<!-- markdownlint-disable MD013 -->

| Workflow                                    | Trigger context           | Purpose                                                                                           |
| ------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------- |
| `.github/workflows/build-test.yaml`         | Pull request / verify     | Build, test, dependency audit, SBOM generation and Grype scan                                     |
| `.github/workflows/build-test-release.yaml` | Tag push (Model A)        | Everything above, plus GitHub release with signed/attested npm tarball and optional Nexus publish |
| `.github/workflows/merge.yaml`              | Merge to branch (Model B) | Snapshot publish on every merge; release publish when a release file merges                       |
| `.github/workflows/bundle-check.yaml`       | Pull request / push       | Check a committed bundle matches its sources; rebuild it on Dependabot pull requests              |

<!-- markdownlint-enable MD013 -->

Thin caller examples for each workflow live under `examples/`, with a
GitHub-native and a Gerrit-wrapped variant per workflow;
`bundle-check.yaml` has a GitHub-native caller alone.

## Job Graphs

`build-test.yaml` (`->` denotes sequence; `{ }` runs in parallel):

```text
gerrit-validate -> { repository-metadata | node-metadata }
node-metadata -> { build | lint }
build -> { tests | audit | sbom -> grype }
repository-metadata -> grype
```

`build-test-release.yaml` runs tests alongside audits after the build.
Attachment still requires every enabled check, attestation, and signature:

```text
gerrit-validate -> { repository-metadata | node-metadata | tag-validate }
{ tag-validate | node-metadata } -> build -> { tests | audit | sbom -> grype }
{ build | tests | audit | sbom | grype | attest | sign-artefacts }
  -> attach-artefacts -> nexus-publish -> promote-release
{ build | sbom } -> attest
build -> sign-artefacts
```

`nexus-publish` skips when `nexus_publish` is `false`, and
`promote-release` then follows `attach-artefacts` directly.

`merge.yaml`:

```text
gerrit-validate -> resolve-commit -> { repository-metadata
                                      | node-metadata
                                      | resolve-version }
resolve-version -> check-release
node-metadata -> build
{ resolve-commit | build } -> snapshot-freshness
{ resolve-version | build | snapshot-freshness } -> snapshot-publish
{ check-release | resolve-version | build } -> pack-release (stamp, pack, SBOM)
pack-release -> { attest | sign-artefacts | grype }
{ pack-release | attest | sign-artefacts } -> release-publish
{ pack-release | attest | sign-artefacts } -> release-publish-oidc
```

`bundle-check.yaml`:

```text
check -> repair (Dependabot pull requests with a stale bundle alone)
```

## Release Models

### Model A: tag-driven (`build-test-release.yaml`)

A signed semver tag drives the release. The workflow validates the
tag (semver shape, signature, GitHub presence), builds the project,
stamps `package.json` with the tag version, packs the npm tarball,
then attests and signs it:

- SLSA build provenance via `actions/attest`
  (toggle with the `attestations` input)
- CycloneDX SBOM attestation via `actions/attest`, naming the same
  tarball (needs both `attestations` and `sbom_enabled`)
- Sigstore keyless signature bundle via `cosign sign-blob`
  (toggle with the `sigstore_sign` input)

The tarball, Sigstore bundle and SBOM files attach to a draft GitHub
release. With `nexus_publish: true` the workflow then publishes the
package to every configured registry, in parallel, using the
credential contract below. The workflow promotes the release last,
once every publish leg has succeeded: a registry that refuses the
package leaves the release a draft, and re-running the failed jobs
completes it (see [Re-running a Release](#re-running-a-release)).

### Model B: merge-driven (`merge.yaml`)

The Jenkins-heritage LF/Gerrit flow, as used across ONAP and similar
projects. Every merge publishes a snapshot: the `build-metadata-action`
parses `version.properties` (`major=`/`minor=`/`patch=` keys, a
combined `release_version=X.Y.Z` key, or a `version=X.Y.Z` key,
skipping Jenkins-era `${...}` interpolated values) and the
workflow publishes `X.Y.Z-SNAPSHOT` to the snapshot targets under
the `snapshot` dist-tag, leaving `latest` on the newest release. When
the merged commit adds a file under `releases/` whose `version:`
matches `version.properties`, the workflow also publishes the plain
`X.Y.Z` release to the release targets. A version mismatch between
the release file and `version.properties` fails the run before the
release tarball packs, signs, attests or publishes. The snapshot
publish does not wait on that check, so the merge's snapshot can
still publish.
Detection compares the merged commit against its parent, so the run
fails rather than reporting no release when the checkout lacks that
parent.

On the Gerrit path a `resolve-commit` job asks Gerrit, not the
mirror, for one commit, and every job checks out that commit. Given
`gerrit_patchset_revision` (forward `GERRIT_PATCHSET_REVISION`), it
builds the commit that merged that change: the change itself when
fast-forwarded, otherwise its merge commit, so a change merging
mid-run cannot move or split the run. Without it, a branch refspec
builds the current tip. The change has to be on `gerrit_branch`: a
change ref re-runs an already-merged change, and an unmerged one
fails the run.

Because the run reads Gerrit, a caller has no reason to wait for
replication to the GitHub mirror before calling it.

Callers should serialise merge runs per repository: every merge
publishes the same `X.Y.Z-SNAPSHOT`, so two runs at once race to
publish it. Both callers in `examples/merge/` queue them with
`cancel-in-progress: false` and `queue: max`, rather than cancelling
runs or grouping them by change or branch. Without `queue: max` a
newer run replaces a pending one, and a release file that the
replaced run's commit added never publishes.

Re-runs cannot put an older snapshot back on top. Before the snapshot
publishes, a `snapshot-freshness` job checks that the built commit is
still the tip of its branch: `gerrit_branch` on Gerrit, read from
Gerrit, or the branch the GitHub-native run built. Once the branch has
moved on, the run for the newer commit owns the snapshot, so this run
skips it with a notice and the release leg carries on. A run that
builds a tag or a commit SHA has no branch to compare and publishes.
The check works per branch, so give each active branch its own
SNAPSHOT version: branches sharing one replace each other's snapshot
on every merge, re-run or not.
If the run cannot read the tip, the snapshot publishes with a warning
rather than leave the newest merge without one. The job summary
records the decision. "Re-run failed jobs" on a snapshot publish
fails, because it would reuse an earlier attempt's build; use
"Re-run all jobs". Release publishes take neither guard: a release
version is immutable, so a re-run republishes the same version.

Release publishes also gain attestation and a signature. The build job
uploads the built tree rather than a tarball, so a `pack-release` job
stamps that tree to the resolved release version and packs it. That is
the one stamp in the release path: the publish step receives the
archive and stamps nothing. The workflow then records:

- SLSA build provenance via `actions/attest`
  (toggle with the `attestations` input)
- CycloneDX SBOM attestation via `actions/attest`, naming the same
  tarball (needs both `attestations` and `sbom_enabled`)
- Sigstore keyless signature bundle via `cosign sign-blob`
  (toggle with the `sigstore_sign` input)

The release publish waits for the `attest` and `sign-artefacts` jobs
that make them. An enabled record that fails blocks the publish rather
than trailing it, because hosted npm repositories are typically
write-once: nothing can add provenance to a version that
already published without it, whereas a blocked publish is retryable.
Disabling either toggle skips that job and lets the publish proceed.
Disabling `sbom_enabled` skips the SBOM attestation, but the
provenance still runs.

Snapshot publishes stay unattested and unsigned by design, since every
merge replaces them.

The `pack-release` job also generates a CycloneDX SBOM of the release
(`sbom-action`, syft backend) and uploads it as the
`sbom-files-node-merge` workflow artefact, named apart from the verify
lane's `sbom-files`. It scans the project directory after the version
stamp, not the tarball: `npm pack` leaves out `package-lock.json`, so
the packed tree yields no components, while the stamped lockfile puts
the release version on the root component. A failed SBOM fails
`pack-release` and so blocks the publish, as the records above do, so
the run that publishes a version always uploads its SBOM; set
`sbom_enabled: false` to skip it. A dry run still generates it, since
a workflow artefact leaves no public record. Snapshots get no SBOM, as
with attestation and signing; the verify lane's SBOM already covers
each change's dependencies. Outside a dry run, the `attest` job also
attests this SBOM against the release tarball; see
[Verifying Release Artefacts](#verifying-release-artefacts-model-a).

A `grype` job then scans the release SBOM, informationally, as in
`java-workflows`' merge lane: findings at `grype_fail_on` (`medium`)
or above appear in the job summary, but the job never fails the run
and the publish does not wait for it. The verify lane's Grype scan is
the gate. `grype_only_fixed`, `grype_dependency_policy`,
`grype_transitive_fail_on` and `grype_bypass_repository` shape the
report as they do the verify lane's gate, and default to
`grype-scan-action`'s own values; `gerrit-validate` runs the action's
own validation over the same inputs, so a bad value fails before the
build runs. Set `grype_enabled: false` to skip the scan.

The calling job must grant `id-token: write` and `attestations: write`.
A caller's `permissions` block caps what the reusable workflow's jobs
can request, so a caller that grants `contents: read` alone leaves the
`attest` and `sign-artefacts` jobs unable to run. Set `attestations`
and `sigstore_sign` to `false` if you would rather not grant them.

Both release lanes publish the **same archive** they attest. The
`pack-release` job, and the matching step inside `build-test-release`'s
`build` job, pack once, and the publish job hands that file to npm
through `node-publish-action`'s `tarball_path`, so npm packs nothing
at publish time. The provenance, the SBOM attestation and the Sigstore
signature cover the exact bytes the registry received.

That also settles a difference the two paths used to carry. `npm pack`
and `npm publish` do not build identical archives: npm runs
`prepublishOnly` for `publish` and never for `pack`, so a project
generating content in that hook once shipped files the attestation did
not cover. With one archive there is no second pack to diverge.

One consequence is worth knowing. npm gates `prepack`, `prepare`,
`prepublishOnly`, `publish` and `postpublish` on packing a directory,
and publishing a tarball runs none of them. The packing hooks still
run in the pack step, where they belong; a project relying on
`postpublish` needs another home for that work.

Nexus npm repositories offer no registry-native provenance, which is
why the artefact-level records exist at all; publishing to a registry
that does support it (such as npmjs.org under trusted publishing)
yields registry-native provenance too.

#### Release files

The `check-release` job validates the release file against the npm
release schema with
[`verify-release-schema-action`](https://github.com/lfreleng-actions/verify-release-schema-action),
and reads its fields from the parsed file rather than searching for a
`version:` line:

```yaml
project: 'onap-ui-common'   # optional
version: '1.1.2'            # required
```

<!-- markdownlint-disable MD013 -->

| Field               | Required | Meaning                                                                       |
| ------------------- | -------- | ----------------------------------------------------------------------------- |
| `version`           | yes      | Full semantic version, such as `1.1.2`; it must match `version.properties`    |
| `project`           | no       | Package the file releases                                                     |
| `git_tag`           | no       | Tag to create for the release; read but not yet used                          |
| `tag_release`       | no       | Whether to tag the release, `true` or `false`; read but not yet used          |
| `ref`               | no       | Commit the release came from                                                  |
| `distribution_type` | no       | Must be `npm` when present                                                    |

<!-- markdownlint-enable MD013 -->

A file that fails the schema (malformed YAML, a missing or partial
`version` such as `1.1`, or another `distribution_type`) fails the run
with the schema error, before the release tarball packs, signs, attests
or publishes. The lane also rejects SemVer build metadata (`1.1.2+build`),
which the schema allows. Validation needs no credentials, so it runs on
dry runs too.

When the file sets `project`, the job compares it with the `name` in
`<path_prefix>/package.json`, accepting the name with or without its
npm scope (`@scope/name` or `name`). A mismatch emits a warning and
does not fail the run. The comparison ignores the repository name,
since a mirror such as `sdc-onap-ui-common` can publish a package
named `onap-ui-common`.

### Re-running a Release

npm never overwrites a published version, and a release reaching
more than one registry is not atomic. Before publishing, each release
leg (`merge.yaml`'s `release-publish`, and `build-test-release.yaml`'s
`nexus-publish`) asks its registry for the version
(`npm view <package>@<version> dist`), reading with the leg's own
credential, and compares what it finds with the tarball it would
publish. `release-publish-oidc`, which serves
[OIDC targets](#oidc-trusted-publishing), has no stored credential to
read with and leaves the same comparison to node-publish-action's
`if_exists: skip-if-identical`:

<!-- markdownlint-disable MD013 -->

| The registry holds the version | The leg                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------ |
| No (`E404`)                    | Publishes                                                                      |
| With identical content         | Succeeds without publishing, and says so in the job summary                    |
| With different content         | Fails: npm cannot replace it, and two artefacts under one version need a human |
| Cannot tell (any other error)  | Fails rather than publishing blind; a dry run warns and rehearses instead      |

<!-- markdownlint-enable MD013 -->

Identical means the registry's `sha512` integrity matches the staged
tarball, falling back to the legacy `sha1` shasum where a registry
reports no `sha512`. A leg that finds identical content succeeds, so a
re-run reports the release as published on every target holding it.

The comparison uses the tarball the run packed, so re-run in a way that
reuses it: **Re-run failed jobs** after a partial publish, or, when
every leg succeeded, re-run one `Publish Release (<target>)` job from
the run's summary. *Re-run all jobs* packs again instead, and unless
the build is byte-for-byte reproducible the new archive differs from
the one already published, failing every target that took the first.

When npm's configuration for the package (the tarball's
`publishConfig`, or the project's `.npmrc`) sends the publish to a
registry other than the leg's `registry_url`, the check would read the
wrong registry. That leg warns and publishes as it did before the
check existed.

#### Recovering a missed or partial release

- **Partly published.** Re-run the failed jobs of the original run.
  Targets that already hold the release skip it; the rest publish.
  In Model A the GitHub release stays a draft until every leg
  succeeds, so the same re-run then promotes it; promotion leaves an
  already published release untouched.
- **Never published** (the merge run skipped or lost the release, or is
  too old to re-run). Dispatch `merge.yaml` at the commit that added
  the release file, with `release_only: true`. On a GitHub caller set
  `ref` to that commit; on a Gerrit caller set `gerrit_refspec` to the
  release change's ref (`refs/changes/...`), which the run resolves to
  the commit that merged it. Your caller has to forward the input, for
  example from a `workflow_dispatch` input.

`release_only` skips the snapshot lane, which would otherwise republish
`X.Y.Z-SNAPSHOT` from the old commit over a newer one. The run fails if
the commit adds no release file, rather than skipping the snapshot and
publishing nothing. A recovery rebuilds and repacks, so any target that
already holds the release must hold identical bytes, as above; combine
it with `dry_run: true` to rehearse first.

## Inputs and Secrets

### build-test.yaml

<!-- markdownlint-disable MD013 -->

| Input                                  | Type    | Default      | Description                                                                                |
| -------------------------------------- | ------- | ------------ | ------------------------------------------------------------------------------------------ |
| `repository`                           | string  | `''`         | Repository to check out (owner/name); empty uses the caller                                |
| `ref`                                  | string  | `''`         | Checkout ref (empty = event ref; other repos: default branch)                              |
| `path_prefix`                          | string  | `'.'`        | Path to the project root directory                                                         |
| `node_version`                         | string  | `''`         | Node.js version; empty auto-detects `engines.node`, then 22                                |
| `node_eol_behaviour`                   | string  | `'warn'`     | `warn` or `fail` on an end-of-life Node.js version                                         |
| `build_node_version`                   | string  | `''`         | Node.js for jobs running the project's toolchain; empty follows `node_version`             |
| `test_node_version`                    | string  | `''`         | Node.js for the tests job; empty follows `node_version`                                    |
| `test_node_versions`                   | string  | `''`         | Node.js versions to test on, one leg each; JSON array or list, at most 10                  |
| `build_tool`                           | string  | `''`         | `npm`, `yarn`, `yarn-berry`, `pnpm` or `bun`; empty auto-detects                           |
| `build_scripts`                        | string  | `'build'`    | package.json script(s) the build job runs                                                  |
| `lockfile_required`                    | boolean | `false`      | Require the build tool's lockfile; see [Lockfiles](#lockfiles)                             |
| `tests_enabled`                        | boolean | `true`       | Run the tests job (set false to skip tests)                                                |
| `test_script`                          | string  | `'test'`     | package.json test script(s); comma/space/newline separated list                            |
| `test_permit_fail`                     | boolean | `false`      | Permit test failures without failing the workflow                                          |
| `test_artifact_path`                   | string  | `''`         | Test output/report path uploaded as an artefact; empty disables                            |
| `junit_report_path`                    | string  | `''`         | JUnit XML glob summarised in the tests job and uploaded; empty disables                    |
| `coverage_path`                        | string  | `''`         | `lcov.info`/`coverage-summary.json` (or their directory) summarised and kept               |
| `artifact_suffix`                      | string  | `''`         | Appended to every artefact name; give each call in one run its own                         |
| `lint_enabled`                         | boolean | `true`       | Run the lint job (set false to skip); see [Lint](#lint)                                    |
| `lint_hooks`                           | string  | `''`         | Hook ids or aliases to lint with; empty runs the configuration's `ci.skip`                 |
| `lint_permit_fail`                     | boolean | `false`      | Permit lint failures without failing the workflow                                          |
| `audit_enabled`                        | boolean | `true`       | Run the dependency audit job (set false to skip)                                           |
| `audit_level`                          | string  | `'high'`     | npm audit severity threshold that fails the audit                                          |
| `production_only`                      | boolean | `false`      | Restrict the audit to production dependencies                                              |
| `audit_permit_fail`                    | boolean | `false`      | Permit dependency audit failures (the NO_BLOCK pattern)                                    |
| `sbom_enabled`                         | boolean | `true`       | Generate an SBOM (set false to skip; Grype then has nothing to scan)                       |
| `grype_enabled`                        | boolean | `true`       | Run the Grype scan (set false to keep the SBOM but skip the scan)                          |
| `grype_fail_on`                        | string  | `'medium'`   | Severity threshold that fails the Grype scan, or `none`                                    |
| `grype_permit_fail`                    | boolean | `false`      | Permit Grype findings without failing the job                                              |
| `grype_bypass_repository`              | string  | `''`         | `owner/name` holding approved bypass issues; empty uses the calling repository             |
| `grype_gate_when`                      | string  | `'always'`   | `always`, or `dependencies-changed`; see [Grype gating](#grype-gating)                     |
| `grype_dependency_ecosystems`          | string  | `''`         | Comma-separated presets `dependencies-changed` watches; empty watches them all             |
| `grype_dependency_patterns`            | string  | `''`         | Extra dependency file patterns, one per line, added to the presets                         |
| `grype_dependency_policy`              | string  | `'declared'` | `all`, or `declared` to gate on declared packages alone; see [Grype gating](#grype-gating) |
| `grype_transitive_fail_on`             | string  | `'critical'` | Severity at which an inherited package still gates under `declared`                        |
| `grype_only_fixed`                     | boolean | `true`       | Gate on findings with a published fix alone; others become warnings                        |
| `grype_remediation_window_days`        | string  | `''`         | Days a fix may wait before an unarmed gate blocks; see [Grype gating](#grype-gating)       |
| `grype_remediation_window_start`       | string  | `''`         | `YYYY-MM-DD` the window counts from at the earliest; empty counts from each fix            |
| `build_timeout_minutes`                | number  | `15`         | Timeout (minutes) for the build job                                                        |
| `test_timeout_minutes`                 | number  | `10`         | Timeout (minutes) for the tests and lint jobs                                              |
| `audit_timeout_minutes`                | number  | `10`         | Timeout (minutes) for the audit, SBOM and Grype jobs                                       |
| `harden_runner_egress`                 | string  | `'block'`    | Harden-runner egress policy: `block` or `audit`                                            |
| `harden_runner_allowlist`              | string  | (pinned)     | Out-of-band harden-runner allow-list configuration                                         |
| `harden_runner_supplemental_allowlist` | string  | `''`         | Extra allow-list merged with the baseline; see [Egress allow-list](#egress-allow-list)     |
| `harden_runner_supplemental_unpinned`  | boolean | `false`      | Let a supplemental list in the caller's organisation follow its default branch             |
| `harden_runner_extra_endpoints`        | string  | `''`         | Inline `host[:port]` endpoints for a short-term fix                                        |
| `gerrit_refspec`                       | string  | `''`         | Gerrit refspec of the change under test                                                    |
| `gerrit_project`                       | string  | `''`         | Gerrit project name                                                                        |
| `gerrit_branch`                        | string  | `''`         | Gerrit target branch                                                                       |
| `gerrit_url`                           | string  | `''`         | Gerrit server URL; empty falls back to the `GERRIT_URL` variable                           |

<!-- markdownlint-enable MD013 -->

The workflow takes no secrets and exposes no outputs.

#### Calling a workflow more than once in a run

Every artefact a call uploads takes a fixed name: `sbom-files`,
`grype-scan-results`, the test report names below, and
`node-build-output` (`node-release-package` and `sigstore-bundle` in
`build-test-release.yaml`). A run that calls `build-test.yaml` or
`build-test-release.yaml` more than once, from a matrix over projects
or once per `path_prefix` in a monorepo, must give each call its own
`artifact_suffix`, such as `-${{ matrix.project }}`. The workflow
appends the suffix to every artefact name, so `sbom-files-api` and
`sbom-files-web` stay apart. The suffix takes letters, digits, `.`,
`_` and `-`.

Within a call, jobs hand artefacts to one another by artefact ID, never
by name, so the Grype job scans the SBOM its own call generated, and
the release jobs attest, sign, attach and publish their own call's
tarball. `actions/download-artifact` looks an ID up among the newest
artefact of each name, so when a later call in the run reuses an
artefact name, the earlier call fails its download rather than reading
the other call's artefact. The fix for that failure is a distinct
`artifact_suffix` per call.

#### Lint

The `lint` job runs the project's [pre-commit](https://pre-commit.com/)
hooks through
[`standalone-linting-action`](https://github.com/lfreleng-actions/standalone-linting-action),
from `<path_prefix>/.pre-commit-config.yaml`. By default it runs the
hooks that configuration lists under `ci.skip`: the ones pre-commit.ci
cannot run, such as local `language: system` hooks calling the
project's own `eslint`, `prettier` or `tsc`. `lint_hooks` names other
hooks instead. Before the hooks run, the action installs the project's
dependencies frozen to its lockfile, with install scripts off, under
the Node.js version the build uses. The action's README describes the
Node.js hook pattern, `language: system` hooks running
`npx --no-install …`, under
[Node.js / TypeScript projects](https://github.com/lfreleng-actions/standalone-linting-action#nodejs--typescript-projects).

The job needs `node-metadata` alone, so it runs beside the build. A
failing hook fails the workflow, and with it a Gerrit caller's vote.
`lint_permit_fail: true`, or the `NO_BLOCK_AUDIT_FAIL` variable,
reports the failure as a warning instead. A project without a
`.pre-commit-config.yaml` passes, with a notice naming the file the
job looked for. `lint_enabled: false` skips the job.

The job lints the same checkout as the other jobs, including a Gerrit
change under test. Hooks such as `gha-workflow-linter` that call the
GitHub API get the job's `github.token`, which can read the repository
contents and nothing more. The release and merge workflows do not
lint: they build commits that already passed this one.

#### Grype gating

With `grype_gate_when: dependencies-changed`, Grype still scans and
reports every finding. Findings at or above `grype_fail_on` block the
job when the change touched the dependency chain, and otherwise appear
as warnings. The `repository-metadata` job decides this through
`repository-metadata-action`'s
[dependency change detection](https://github.com/lfreleng-actions/repository-metadata-action#dependency-change-detection),
over the checkout that job already holds: full history, or a Gerrit
change with its parent. It hands the `grype` job a
`dependencies_changed` job output of `true`, `false` or empty. The
action's README lists the files each preset matches, how it chooses
the base commit for each event, and why a symbolic link or submodule
it cannot vouch for leaves the answer unresolved.

Detection watches every preset the action knows (`node`, `python`,
`go`, `maven`, `gradle`, `rust` and `docker`), so a change to a
Dockerfile or a Python helper's requirements arms the gate too.
`grype_dependency_ecosystems` narrows that to a comma-separated list,
which `gerrit-validate` checks against those names, and
`grype_dependency_patterns` adds file patterns of the repository's
own, one per line. Both look under `path_prefix`.

Detection fails closed: whenever it cannot prove what the change
touched, the verdict is empty and the gate stays on. That covers
scheduled and manual runs, and a `repository` or `ref` naming
something other than the triggering commit. The `grype` job waits for
`repository-metadata` but runs whatever its result. It drops the
verdict unless that job succeeded, so a failed or skipped metadata job
keeps the gate on rather than skipping the scan.

Three inputs shape what an armed gate blocks on, in both
`build-test.yaml` and `build-test-release.yaml`. Each reaches
`grype-scan-action` under its own name less the `grype_` prefix, with
hyphens for underscores:

- `grype_only_fixed` (`true`): the gate blocks on a finding with a
  known, published fix version, and nothing else. A finding nobody
  can act on yet appears as a warning, not a failure.
- `grype_dependency_policy` (`declared`): `declared` gates on packages
  the project declares and reports inherited ones as warnings; `all`
  gates on every finding.
- `grype_transitive_fail_on` (`critical`): the severity at which an
  inherited package gates anyway under `declared`, from `none`,
  `negligible`, `low`, `medium`, `high` or `critical`.

`dependency-policy: declared` changes nothing for Node today: syft
emits no dependency graph in the SBOM
([`sbom-action#45`](https://github.com/lfreleng-actions/sbom-action/issues/45)),
so `grype-scan-action` counts every package as declared, and the
relief comes from `grype_gate_when` alone. The default means the
policy takes effect once the graph arrives, without a caller change.

Two more inputs bound that relief in time. With `grype_gate_when:
dependencies-changed` and a change that left the dependency chain
alone, a finding stays a warning for `grype_remediation_window_days`
days after its fix became available, then gates as in an armed run.
The window does nothing on `always` runs, and a finding with no fix
never gates through it. `grype_remediation_window_start`, a
`YYYY-MM-DD` date, floors the clock: no finding's window opens before
that date, so an existing backlog gets the full window when a
repository adopts the setting. Both default to empty, which leaves the
window off, as in the action.

`grype_permit_fail` and the `NO_BLOCK_AUDIT_FAIL` variable apply on top
of the gate: either passes the job even when the gate blocks. A
repository that sets `grype_permit_fail: true` to tolerate inherited
advisories can instead set `grype_gate_when: dependencies-changed`, and
still block a change that adds a vulnerable dependency.
`grype_bypass_repository` names the `owner/name` repository whose
approved `BYPASS:` issues the scan honours, so repositories can
share one list; empty keeps the calling repository.
`build-test-release.yaml` does not take `grype_gate_when`: a release
always gates. It takes the remediation window inputs for parity, but
they have no effect on a gate that is always armed.

`grype-scan-action` checks every one of these inputs, but in the
`grype` job, after the build and SBOM jobs have run. So each
workflow's `gerrit-validate` job runs the action first in its
validation mode, at the same pin and with every input its scan step
passes, as the identical value, except the SBOM, the artefact name,
the token and the dependency-change signal a later job computes: the
action checks its inputs and stops, installing no Grype, fetching no
database, scanning nothing, reading no bypass issue and making no
network request. A typo in a `grype_*` input fails in seconds, by the
action's own rules, which cannot drift from what the scan accepts.
`grype_dependency_ecosystems` is an input of
`repository-metadata-action`, so `gerrit-validate` still checks it in
shell.

### build-test-release.yaml

All `build-test.yaml` inputs above except `grype_gate_when`,
`grype_dependency_ecosystems` and `grype_dependency_patterns` (with
`build_timeout_minutes` and `test_timeout_minutes` both defaulting to
`12`, and `lockfile_required` defaulting to `true`), plus:

<!-- markdownlint-disable MD013 -->

| Input                 | Type    | Default    | Description                                                            |
| --------------------- | ------- | ---------- | ---------------------------------------------------------------------- |
| `attestations`        | boolean | `true`     | Generate SLSA build provenance attestations for the packed tarball     |
| `sigstore_sign`       | boolean | `true`     | Sign the packed tarball with Sigstore (keyless/OIDC)                   |
| `nexus_publish`       | boolean | `false`    | Publish the package to one or more npm registries before promotion     |
| `publish_targets`     | string  | `''`       | JSON array of publish targets; see [Publish Targets](#publish-targets) |
| `registry_url`        | string  | `''`       | Single registry URL; deprecated, prefer `publish_targets`              |
| `nexus_user`          | string  | `''`       | Nexus username override; empty derives it from the repository name     |
| `npm_tag`             | string  | `'latest'` | npm dist-tag applied to the published version                          |
| `npm_access`          | string  | `''`       | npm publish access: `public` or `restricted`; empty keeps the default  |
| `dry_run`             | boolean | `false`    | Run the publish steps for every target without uploading               |
| `publish_environment` | string  | `''`       | GitHub environment gating the publish jobs; empty uses none            |

<!-- markdownlint-enable MD013 -->

<!-- markdownlint-disable MD013 -->

| Secret                     | Required | Description                                                            |
| -------------------------- | -------- | ---------------------------------------------------------------------- |
| `OP_SERVICE_ACCOUNT_TOKEN` | No       | 1Password service-account token for credential-load-action             |
| `VAULT_MAPPING_JSON`       | No       | Base64-encoded JSON mapping of organisation name to 1Password vault ID |

<!-- markdownlint-enable MD013 -->

| Output | Description                          |
| ------ | ------------------------------------ |
| `tag`  | Validated release tag/version string |

<!-- markdownlint-enable MD013 -->

### merge.yaml

<!-- markdownlint-disable MD013 -->

| Input                                  | Type    | Default      | Description                                                                                                                      |
| -------------------------------------- | ------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `repository`                           | string  | `''`         | Repository to check out (owner/name); empty uses the caller                                                                      |
| `ref`                                  | string  | `''`         | Checkout ref (empty = event ref; other repos: default branch)                                                                    |
| `path_prefix`                          | string  | `'.'`        | Path to the project root directory                                                                                               |
| `node_version`                         | string  | `''`         | Node.js version; empty auto-detects `engines.node`, then 22                                                                      |
| `node_eol_behaviour`                   | string  | `'warn'`     | `warn` or `fail` on an end-of-life Node.js version                                                                               |
| `build_node_version`                   | string  | `''`         | Node.js for jobs running the project's toolchain; empty follows `node_version`                                                   |
| `build_tool`                           | string  | `''`         | `npm`, `yarn`, `yarn-berry`, `pnpm` or `bun`; empty auto-detects                                                                 |
| `build_scripts`                        | string  | `'build'`    | package.json script(s) the build job runs                                                                                        |
| `lockfile_required`                    | boolean | `true`       | Require the build tool's lockfile and install from it frozen; see [Lockfiles](#lockfiles)                                        |
| `attestations`                         | boolean | `true`       | SLSA build provenance for the packed release tarball (release publishes)                                                         |
| `sigstore_sign`                        | boolean | `true`       | Sign the packed release tarball with Sigstore (release publishes)                                                                |
| `sbom_enabled`                         | boolean | `true`       | Generate the release SBOM (`sbom-files-node-merge` artefact); a failure blocks the release publish                               |
| `grype_enabled`                        | boolean | `true`       | Run the informational Grype scan over the release SBOM; never fails the run                                                      |
| `grype_fail_on`                        | string  | `'medium'`   | Severity at which findings count as failures in the report: `none`, `negligible`, `low`, `medium`, `high` or `critical`          |
| `grype_only_fixed`                     | boolean | `false`      | Count findings with a published fix alone as failures                                                                            |
| `grype_dependency_policy`              | string  | `'all'`      | `all`, or `declared` to count the packages the project declares                                                                  |
| `grype_transitive_fail_on`             | string  | `'none'`     | Severity at which an inherited package counts anyway under `declared`                                                            |
| `grype_bypass_repository`              | string  | `''`         | `owner/name` holding approved bypass issues; empty uses the calling repository                                                   |
| `snapshot_targets`                     | string  | `''`         | REQUIRED unless you set `snapshot_registry_url`: JSON array of snapshot publish targets; see [Publish Targets](#publish-targets) |
| `release_targets`                      | string  | `''`         | REQUIRED unless you set `release_registry_url`: JSON array of release publish targets; see [Publish Targets](#publish-targets)   |
| `snapshot_registry_url`                | string  | `''`         | REQUIRED unless you set `snapshot_targets`: single snapshot registry URL; deprecated, prefer `snapshot_targets`                  |
| `release_registry_url`                 | string  | `''`         | REQUIRED unless you set `release_targets`: single release registry URL; deprecated, prefer `release_targets`                     |
| `nexus_user`                           | string  | `''`         | Nexus username override; empty derives it from the repository name                                                               |
| `snapshot_dist_tag`                    | string  | `'snapshot'` | npm dist-tag for snapshot publishes; never `latest`, which must name the newest release                                          |
| `oidc_node_version`                    | string  | `'24'`       | Node.js for release targets with `auth: oidc`; must ship npm 11.5.2 or later, which Node.js 22 does not                          |
| `snapshot_environment`                 | string  | `''`         | GitHub environment gating the snapshot publish jobs; empty uses none                                                             |
| `release_environment`                  | string  | `''`         | GitHub environment gating the release publish jobs, e.g. one requiring a reviewer; empty uses none                               |
| `dry_run`                              | boolean | `false`      | Rehearse publishing without uploading; needs no secrets, and skips attestation and signing                                       |
| `release_only`                         | boolean | `false`      | Recovery: publish the release and skip the snapshot; see [Re-running a Release](#re-running-a-release)                           |
| `harden_runner_egress`                 | string  | `'block'`    | Harden-runner egress policy: `block` or `audit`                                                                                  |
| `build_permit_egress_traffic`          | boolean | `false`      | Audit egress for the `build` and `pack-release` jobs alone, for dependency CDNs; `pack-release` reinstalls a pnpm workspace      |
| `harden_runner_allowlist`              | string  | (pinned)     | Out-of-band harden-runner allow-list configuration                                                                               |
| `harden_runner_supplemental_allowlist` | string  | `''`         | Extra allow-list merged with the baseline; see [Egress allow-list](#egress-allow-list)                                           |
| `harden_runner_supplemental_unpinned`  | boolean | `false`      | Let a supplemental list in the caller's organisation follow its default branch                                                   |
| `harden_runner_extra_endpoints`        | string  | `''`         | Inline `host[:port]` endpoints for a short-term fix                                                                              |
| `gerrit_refspec`                       | string  | `''`         | Gerrit refspec: the branch ref, or a merged change's ref to re-run it; resolved once for every job                               |
| `gerrit_patchset_revision`             | string  | `''`         | Triggering change revision (`GERRIT_PATCHSET_REVISION`); pins the run to the commit that merged it                               |
| `gerrit_project`                       | string  | `''`         | Gerrit project name                                                                                                              |
| `gerrit_branch`                        | string  | `''`         | Gerrit target branch                                                                                                             |
| `gerrit_url`                           | string  | `''`         | Gerrit server URL; empty falls back to the `GERRIT_URL` variable                                                                 |

<!-- markdownlint-enable MD013 -->

<!-- markdownlint-disable MD013 -->

| Secret                     | Required | Description                                                            |
| -------------------------- | -------- | ---------------------------------------------------------------------- |
| `OP_SERVICE_ACCOUNT_TOKEN` | No       | 1Password service-account token for credential-load-action             |
| `VAULT_MAPPING_JSON`       | No       | Base64-encoded JSON mapping of organisation name to 1Password vault ID |

<!-- markdownlint-enable MD013 -->

A live run fails when either secret is unset, since `merge.yaml`
runs on merges, where a missing secret is a misconfiguration. A dry
run needs neither and never loads a credential, even when the caller
supplies both: it rehearses each publish without one, and skips
attestation and signing, which would leave permanent public records
for a version that never shipped.

The outputs report the merge outcome, so a caller can tell a release
that published from one that did not. `examples/merge/gerrit.yaml`
posts them to the change, for example `Released 1.1.1 to nexus`.
Each value comes from a job that has to succeed: a job that fails,
skips or stops on cancellation yields `''`, never what it wrote
before stopping. The two `*_published` outputs are the exception.
They are always `'true'` or `'false'`, and they come from the publish
job's combined result, because every matrix leg overwrites the
others' job outputs. `'true'` means every target accepted the
version. `'false'` does not mean none did: the legs run
independently, so a failed leg can leave the version on the other
targets.

<!-- markdownlint-disable MD013 -->

| Output                   | Description                                                                                                                        |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `commit`                 | Commit `resolve-commit` chose for the Gerrit path; `''` on the GitHub-native path, which builds `ref`                              |
| `snapshot_version`       | The `X.Y.Z-SNAPSHOT` version from `version.properties`                                                                             |
| `snapshot_published`     | `'true'` when every snapshot target accepted it; `'false'` on any failed leg, a skipped lane, or a dry run                         |
| `snapshot_target_names`  | Comma-separated names of the resolved snapshot targets                                                                             |
| `has_release`            | `'true'` when the merged commit adds a valid release file matching `version.properties`, `'false'` when it adds none; else `''`    |
| `release_version`        | Version the release file requests; `''` unless `has_release` is `'true'`                                                           |
| `release_published`      | `'true'` when every release target accepted it; `'false'` with no release, on any failed leg, or on a dry run                      |
| `release_target_names`   | Comma-separated names of the resolved release targets, set even when no release ran                                                |
| `release_tarball_sha256` | SHA-256 of the packed release tarball, the archive npm receives; set on dry runs too                                               |
| `attestation_url`        | URL of the tarball's build provenance; `''` with `attestations` off, on a dry run, or with no release                              |

<!-- markdownlint-enable MD013 -->

### bundle-check.yaml

<!-- markdownlint-disable MD013 -->

| Input                                  | Type    | Default   | Description                                                                      |
| -------------------------------------- | ------- | --------- | -------------------------------------------------------------------------------- |
| `node_version`                         | string  | `'22'`    | Node.js version passed to `actions/setup-node`                                   |
| `build_script`                         | string  | `'build'` | package.json script that writes the bundle                                       |
| `bundle_path`                          | string  | `'dist'`  | Directory holding the committed bundle, relative to `path_prefix`                |
| `path_prefix`                          | string  | `'.'`     | Path to the project root directory                                               |
| `app_client_id`                        | string  | `''`      | Client ID of the GitHub App that commits the rebuild; required with the key      |
| `repair_enabled`                       | boolean | `true`    | Commit the rebuilt bundle to a stale Dependabot pull request; false skips it     |
| `dry_run`                              | boolean | `false`   | Report the rebuild commit without minting a token or making it                   |
| `artifact_suffix`                      | string  | `''`      | Appended to the `bundle-repair` artefact name; give each call in one run its own |
| `timeout_minutes`                      | number  | `15`      | Timeout (minutes) for the check job                                              |
| `harden_runner_egress`                 | string  | `'block'` | Harden-runner egress policy: `block` or `audit`                                  |
| `harden_runner_allowlist`              | string  | (pinned)  | Out-of-band harden-runner allow-list configuration                               |
| `harden_runner_supplemental_allowlist` | string  | `''`      | Extra allow-list merged with the baseline                                        |
| `harden_runner_supplemental_unpinned`  | boolean | `false`   | Let a supplemental list in the caller's organisation follow its default branch   |
| `harden_runner_extra_endpoints`        | string  | `''`      | Inline `host[:port]` endpoints for a short-term fix                              |

| Secret            | Required | Description                                                                         |
| ----------------- | -------- | ----------------------------------------------------------------------------------- |
| `APP_PRIVATE_KEY` | No       | Private key of the App `app_client_id` names; without it no repair runs             |

<!-- markdownlint-enable MD013 -->

The workflow exposes no outputs. See
[Rebuilding Committed Bundles](#rebuilding-committed-bundles) for
how the repair works and what a caller needs to set up.

### Egress allow-list

Every job runs `step-security/harden-runner`, which in `block` mode
lets a job reach the endpoints on its allow-list and nothing else.
`lfreleng-actions/harden-runner-block-action` builds that list.
`build-test.yaml`, `build-test-release.yaml`, `merge.yaml` and
`bundle-check.yaml` take the same five inputs to shape it, and pass
each one to every job:

<!-- markdownlint-disable MD013 -->

| Input                                  | Type    | Default   | Passed to the action as                                                                     |
| -------------------------------------- | ------- | --------- | ------------------------------------------------------------------------------------------- |
| `harden_runner_egress`                 | string  | `'block'` | harden-runner's `egress-policy`; `audit` logs connections instead of blocking them          |
| `harden_runner_allowlist`              | string  | (pinned)  | `config`: the organisation list, pinned to a release                                        |
| `harden_runner_supplemental_allowlist` | string  | `''`      | `supplemental_config`, merged with the baseline; naming a list sets `supplemental_required` |
| `harden_runner_supplemental_unpinned`  | boolean | `false`   | `supplemental_unpinned`: let the supplemental list omit `@ref`                              |
| `harden_runner_extra_endpoints`        | string  | `''`      | `extra_endpoints`: `host[:port]` tokens merged into the list                                |

<!-- markdownlint-enable MD013 -->

An organisation whose builds need endpoints beyond the baseline keeps
its own list and names it in `harden_runner_supplemental_allowlist`,
in the same coordinate grammar as `harden_runner_allowlist`. ONAP,
whose builds reach `registry.nordix.org`, can follow its own list on
that list's default branch:

```yaml
    with:
      harden_runner_supplemental_allowlist: 'onap//'
      harden_runner_supplemental_unpinned: true
```

The action follows an unpinned list from the caller's own
organisation alone. A list in any other organisation must carry an
`@ref` pinning it to a commit, as in `'<org>//<path>@<commit SHA>'`,
and the job fails without one.

Naming a list makes the job depend on it. The workflows set
`supplemental_required` whenever
`harden_runner_supplemental_allowlist` is not empty, so a list the
action cannot find fails the job when the list loads, rather than at
the first blocked connection.

An unpinned list can change between two runs. The action's
`supplemental_source` and `supplemental_sha` outputs record the file
and the commit each job loaded, and form the audit trail for it.

`harden_runner_extra_endpoints` takes `host[:port]` tokens, separated
by spaces or newlines, and merges them into the list for the calls
that pass them. Use it as a short-term fix, to unblock a job while the
endpoint goes onto the organisation or supplemental list, which is the
lasting fix:

```yaml
    with:
      harden_runner_extra_endpoints: 'registry.nordix.org:443'
```

## Package Managers

The workflows build, test, audit and pack projects using npm, Yarn
classic (`yarn`), Yarn 2 and later (`yarn-berry`), pnpm or Bun. Set
`build_tool` to name one. Left empty, `build-metadata-action` detects
it: the `packageManager` field in `package.json` decides, then
`devEngines.packageManager`, then the lockfiles present; npm when
nothing names one. A `build_tool` outside those five, or a detected
tool the workflows do not support, fails `node-metadata` rather than
falling back to npm.

`node-build-action` installs the dependencies and runs the build and
test scripts with that tool. Yarn Berry and pnpm run through
Corepack, which fetches the release `packageManager` pins; Yarn Berry
needs that pin, since an unpinned Corepack runs Yarn classic. The
install mode follows `lockfile_required`; see [Lockfiles](#lockfiles).
A build script named in `build_scripts` that `package.json` lacks
fails the build.

The dependency audit runs the tool's own audit through
`node-audit-action`: `npm audit`, `yarn audit`, `yarn npm audit`,
`pnpm audit` or `bun audit`. Those read the tool's lockfile, so the
tool's own audit needs its lockfile in `path_prefix`:
`pnpm-lock.yaml` for pnpm, `yarn.lock` for either Yarn, `bun.lock` or
`bun.lockb` for Bun. A project without one, such as a pnpm project whose
one lockfile is `package-lock.json`, keeps the npm audit, which
synthesises a lockfile when it lacks one.

Both release lanes pack the release tarball with the same tool, so
`workspace:` and `catalog:` dependency specifiers become the versions
they name: `pnpm pack`, `yarn pack` (Yarn Berry, named
`<name>-<version>.tgz` like npm's archives) or `bun pm pack`. npm and
Yarn classic projects pack with `npm pack`, as before. Two limits
apply:

- `merge.yaml` packs in `pack-release` from the `node-build-content`
  artefact, which holds the `path_prefix` tree alone. A workspace
  member whose workspace root lies above `path_prefix` cannot resolve
  `workspace:` there, and the pack fails. `build-test-release.yaml`
  packs in the full checkout, so it can release such a package. The
  artefact also leaves `node_modules` behind, which pnpm 10 needs to
  resolve `workspace:`, so for a pnpm workspace `pack-release` first
  runs `pnpm install --frozen-lockfile --ignore-scripts` at the
  workspace root, from the `pnpm-lock.yaml` the build left. That
  install downloads what the build's did, so `pack-release` honours
  `build_permit_egress_traffic` as the `build` job does.
- The snapshot lane publishes through `node-publish-action`, which
  packs with npm and leaves those specifiers in place. For a pnpm,
  Yarn Berry or Bun project whose `package.json` uses `workspace:` or
  `catalog:`, `snapshot-publish` fails before it publishes rather
  than publishing a package nobody can install.

The SBOM comes from syft, which reads each tool's lockfile. It does
not apply `include_dev: false` to pnpm v9 lockfiles, so a pnpm SBOM
can list development dependencies too.

### Lockfiles

The audit, SBOM and Grype scan read the project's lockfile, so a
release has to ship the dependency tree that lockfile records. The
`lockfile_required` input decides how `node-build-action` installs
dependencies in the `build` and `tests` jobs:

<!-- markdownlint-disable MD013 -->

| Workflow                  | Default | Behaviour                                                         |
| ------------------------- | ------- | ----------------------------------------------------------------- |
| `build-test-release.yaml` | `true`  | Frozen install; `node-metadata` fails without the tool's lockfile |
| `merge.yaml`              | `true`  | Frozen install; `node-metadata` fails without the tool's lockfile |
| `build-test.yaml`         | `false` | Frozen install with the tool's lockfile, resolving without one    |

<!-- markdownlint-enable MD013 -->

The lockfile that counts is the resolved build tool's own:
`package-lock.json` or `npm-shrinkwrap.json` for npm, `yarn.lock` for
either Yarn, `pnpm-lock.yaml` for pnpm, and `bun.lock` or `bun.lockb`
for Bun. A pnpm project whose one lockfile is `package-lock.json` has
none.

A frozen install (`npm ci`, `yarn install --frozen-lockfile`,
`yarn install --immutable`, `pnpm install --frozen-lockfile` or
`bun install --frozen-lockfile`) reproduces the lockfile, so a
lockfile out of sync with `package.json` fails the build in every
workflow, `build-test.yaml` included. Update and commit the lockfile
to fix it.

With `lockfile_required: true`, a project without its lockfile fails
`node-metadata` with an error naming the file it expected, before
anything builds. Commit the lockfile, or set `lockfile_required:
false` on a legacy project that has none, which restores a resolving
install for it.

The check reads `path_prefix` and no directory above it, as
`node-build-action` does. A pnpm workspace member whose lockfile sits
at the workspace root must set `path_prefix` to that root, or set
`lockfile_required: false`.

## Node.js Version Selection

`node_version` sets the Node.js used across the pipeline. Empty (the
default) takes a plain `engines.node` from `package.json`, and falls
back to 22.

Two optional inputs narrow that for the jobs that run the **project's
own toolchain**, leaving everything else on `node_version`:

<!-- markdownlint-disable MD013 -->

| Input                | Applies to                              | Empty means            |
| -------------------- | --------------------------------------- | ---------------------- |
| `build_node_version` | the `build` job                         | follow `node_version`  |
| `test_node_version`  | the `tests` job (not in `merge.yaml`)   | follow `node_version`  |
| `test_node_versions` | one `tests` leg per version (likewise)  | one leg, as above      |

<!-- markdownlint-enable MD013 -->

Everything else stays on `node_version`, for two different reasons.
Packing and publishing consume the built artefact rather than
rebuilding it. The dependency audit never builds at all — it takes a
fresh checkout and reads the dependency tree. Neither needs a project
toolchain of its own.

> [!IMPORTANT]
> That is not the same as running no project code. Packing runs the
> project's packing hooks, such as npm's `prepack` and `prepare` (see
> [the note on attestation scope](#release-models)). Those hooks run
> under `node_version`, **not** `build_node_version`, so a project
> splitting the two must keep its packing hooks compatible with the
> newer toolchain. Hooks that need the legacy toolchain belong in the
> build script instead, where `build_node_version` applies.

### When you need this

A legacy dependency tree can cap the build below what the release
lane requires, leaving no single version that satisfies both.

For example, `node-sass 4.9.2` stops shipping prebuilt bindings after
Node 10, and falls back to a source compile that fails on newer
runners. Meanwhile `pack-release` uses `npm pack --pack-destination`,
which arrived in npm 7 (Node 15+); under npm 6 npm ignores the flag,
the tarball lands in the working directory and the job fails with
`Expected one tarball in pack-dist`.

Splitting the two lets such a project adopt these workflows:

```yaml
    with:
      # The pack/publish jobs stay on a modern toolchain
      node_version: '22'
      # ...while the project itself compiles on the version its
      # dependency tree supports
      build_node_version: '10'
      # Tests often run somewhere newer again
      test_node_version: '18'
```

The overrides accept the same forms as `node_version`, including
aliases such as `lts/*`, and share its character set — these values
reach `actions/setup-node` and the job summary.

### Testing across Node.js versions

A library supporting more than one Node.js major can test on each.
`test_node_versions` fans the `tests` job out, one leg per version:

```yaml
    with:
      test_node_versions: '["20", "22", "24"]'
```

- It takes a JSON array or a comma, space or newline separated list of
  up to 10 versions. Entries share the forms and character set of
  `node_version`, and the workflow drops duplicates. It rejects an
  empty entry, such as `""` or the field in `20,,22`.
- Set `test_node_version` or `test_node_versions`, not both: the
  workflow rejects the pair rather than pick one.
- Each leg checks out the source and installs dependencies afresh
  under its own Node.js before running `test_script`. It does not
  reuse the `build` job's toolchain (`build_node_version`).
- Legs run with `fail-fast: false`, so every version reports. Any
  failing leg fails the `tests` job, and with it the workflow (and, in
  `build-test-release.yaml`, the release). `test_permit_fail` applies
  to each leg.
- Build, audit, SBOM, pack and publish stay on a single version.
- Legs carry the version in their names, such as `Tests (Node 22)`:
  update any required status checks naming `Tests`. Likewise each leg's
  artefacts take a `-node-<version>` suffix, with `/` and `*` replaced
  by `_`: `node-test-results-node-22` from `test_artifact_path`, and
  `node-junit-node-22` and `node-coverage-node-22` from
  [test reporting](#test-results-and-coverage).

Left empty, the job runs once as before, keeping the `Tests` name and
the unsuffixed artefact names.

### End-of-life Node.js versions

The `node-metadata` job checks the resolved `node_version` and each
`test_node_versions` entry against the Node.js release schedule, and
names any version on a line past its end-of-life date:

```text
Node.js 18 reached end-of-life on 2025-04-30 (status extended);
move to a supported line
```

`node_eol_behaviour` sets what happens next:

- `warn` (the default) emits a warning annotation and the run carries
  on.
- `fail` emits an error and fails `node-metadata`, so nothing builds,
  tests or publishes.

Details:

- A line past its end-of-life date with commercial extended support,
  such as Node.js 18 or 16, counts as end-of-life.
- A supported line outside the default test matrix, such as an odd,
  non-LTS current line, gets a notice and never fails the job.
- The check covers plain versions (`22`, `22.11`, `22.11.0`). An alias
  such as `lts/*` names no fixed line, so it gets a notice instead.
  `build_node_version`, `test_node_version` and `oidc_node_version`
  are outside the check.
- The facts come from
  [supported-versions-action](https://github.com/lfreleng-actions/supported-versions-action),
  which reads `endoflife.date` and `actions/node-versions`, then falls
  back to its cache or embedded snapshot. If no facts are available
  at all, the job warns that it skipped the check and carries on, in
  either mode.
- The action builds its CLI with Go, so the job also reaches the Go
  toolchain and module proxy hosts. The organisation
  [egress allow-list](#egress-allow-list) already lists each host.
- The job summary lists each version checked, its status and where
  the facts came from, flagging a snapshot as possibly out of date.

## Publish Targets

Both publish workflows take the same target list.

In `merge.yaml` each lane needs **one** of its two forms. Leaving both
`snapshot_targets` and `snapshot_registry_url` empty fails the
workflow, and likewise for the release lane: both lanes always
resolve, so an empty configuration is a mistake rather than a way to
opt out of publishing. An empty array (`[]`) counts as a mistake too:
the resolver rejects it rather than falling back to the URL input.
Use `dry_run` to run the publish steps without uploading.

`build-test-release.yaml` differs, because publishing there is
opt-in. The targets resolve when `nexus_publish` is `true`, and
`publish_targets` or `registry_url` becomes required at that point.
Leave `nexus_publish` at `false` to skip publishing entirely.

One artefact can reach more than one registry. A matrix fans the list
out, so each registry publishes in parallel and fails on its own:

```yaml
    release_targets: |
      [
        {"name": "nexus",
         "registry_url": "https://nexus3.example.org/repository/npm.release/",
         "auth": "nexus"},
        {"name": "npmjs",
         "registry_url": "https://registry.npmjs.org/",
         "auth": "token",
         "credential_name": "example-npmjs-publish-token"}
      ]
```

The input is `publish_targets` in `build-test-release.yaml`, which has
a single publish lane, and `snapshot_targets` / `release_targets` in
`merge.yaml`, which has two. The entry format below is identical.

<!-- markdownlint-disable MD013 -->

| Field             | Required | Meaning                                                                          |
| ----------------- | -------- | -------------------------------------------------------------------------------- |
| `name`            | Yes      | Labels the matrix leg, so a failed check names the registry. Unique per list     |
| `registry_url`    | Yes      | Absolute `https` URL ending in `/`. Unique per list                              |
| `auth`            | Yes      | `nexus` (Basic auth), `token` (bearer token) or `oidc` (trusted publishing)      |
| `credential_name` | No       | 1Password item holding the credential; empty derives it from the repository name |

<!-- markdownlint-enable MD013 -->

`registry.npmjs.org` rejects Basic auth for publishing, so a target
aiming there needs `auth: token`.

Each leg loads its own credential, which is what lets one lane reach
registries with unrelated credentials. `credential_name` still passes
through the admin-managed `CREDENTIAL_LOAD_GRANTS` allow-list, so
naming an item here cannot widen what a repository may read.

`fail-fast` stays off. The legs are independent destinations for the
same artefact, and completing a partial publish is easier than
redoing a whole one.

A malformed list fails once in a `Resolve Targets` job before the
publish legs start, naming the offending entry. The resolver also
refuses duplicate names and duplicate registry URLs: two legs
publishing the same version to one registry cannot both succeed, and
the loser fails with `EPUBLISHCONFLICT` on a version that did publish.

### OIDC trusted publishing

`merge.yaml` release targets can publish to npmjs.org through
[npm trusted publishing](https://docs.npmjs.com/trusted-publishers)
with `"auth": "oidc"`. npm exchanges the job's GitHub OIDC token for
a short-lived publish token, so nothing stores an npm token, and npm
attaches provenance itself:

```yaml
    release_targets: |
      [
        {"name": "nexus",
         "registry_url": "https://nexus3.example.org/repository/npm.release/",
         "auth": "nexus"},
        {"name": "npmjs",
         "registry_url": "https://registry.npmjs.org/",
         "auth": "oidc"}
      ]
```

GitHub grants `id-token: write` per job, not per matrix leg, so OIDC
targets publish from a job of their own,
`release-publish-oidc`, the one publish job holding that grant, and
the Nexus and token legs in `release-publish` never receive it. The
OIDC job loads no 1Password credential and publishes the same
attested archive. A target with `auth: oidc` takes no
`credential_name`.

The snapshot lane and `build-test-release.yaml` reject `oidc`: npm
never overwrites a version, and every merge republishes the same
snapshot.

The calling repository has to meet npm's conditions too:

- **Grant `id-token: write` on the job that calls `merge.yaml`.**
  GitHub issues no token unless both the calling job and the called
  job allow it. The examples in `examples/merge/` already grant it
  for attestation and signing.
- **Register the trusted publisher against the calling workflow's
  filename**, such as `gerrit-merge.yaml` or `merge.yaml` in your
  repository's `.github/workflows/`, not this repository's
  `merge.yaml`. npm checks the workflow that started the run. If you
  set `release_environment`, give the same environment name in the
  trusted publisher, or leave that field empty.
- **Match `repository.url` in `package.json` to the GitHub
  repository** the run executes in, character for character. For a
  Gerrit project that is the GitHub mirror.
- **Expect no provenance from a private repository.** npm generates
  it for public repositories, and a private one still publishes.
- **Publish the first version another way.** A package has to exist
  on npmjs.org before it can have a trusted publisher.

The leg runs Node.js `oidc_node_version`, `24` by default. Trusted
publishing needs npm 11.5.2 or later and Node.js 22.14.0 or later.
No Node.js 22 release ships such an npm, and npm 11.5.1 fails a
restricted publish outright
([npm/cli#8467](https://github.com/npm/cli/pull/8467)).
node-publish-action checks the npm floor before publishing and fails
with the remedy otherwise. The leg publishes the packed tarball and
runs no project scripts, so this version need not match the
project's own. Without a token endpoint, the leg fails before
publishing and names the grant the caller is missing.

### Migrating from the single-URL inputs

`snapshot_registry_url`, `release_registry_url` and
`build-test-release.yaml`'s `registry_url` still work and resolve to a
one-element list using `nexus` auth, which is what they have always
meant. A run using them emits a deprecation notice. Supplying a
targets list makes the matching URL input inert.

## Credential Contract (Nexus publishing)

Nexus publishing uses the 1Password credential model through
`lfreleng-actions/credential-load-action`:

- `OP_SERVICE_ACCOUNT_TOKEN` (secret): a 1Password service-account
  token with read access to the per-organisation CI/CD vault.
- `VAULT_MAPPING_JSON` (secret): base64-encoded JSON that maps the
  organisation name (`github.repository_owner`) to the 1Password
  vault ID.
- `CREDENTIAL_LOAD_GRANTS` (repository/organisation **variable**,
  admin-managed): the grants list that authorises repositories to
  load credentials. The workflows wire it in at the workflow layer —
  composite actions cannot read variables — and it never appears as
  a caller-facing input.
- Credential naming: the 1Password credential takes the name of the
  GitHub repository, and the Nexus username defaults to the same
  name. For Gerrit projects the mapping replaces the path separator
  with a hyphen: Gerrit `ccsdk/app` maps to GitHub `ccsdk-app`.
  Use the `nexus_user` input to override the derived username.

### Gating the publish jobs behind an environment

The jobs that load these credentials can run behind a GitHub
deployment environment, so a caller can require reviewers, restrict
branches, or keep the secrets as environment secrets:

- `build-test-release.yaml`: `publish_environment` gates
  `nexus-publish`.
- `merge.yaml`: `snapshot_environment` gates `snapshot-publish` and
  `release_environment` gates `release-publish` and
  `release-publish-oidc`. They are separate
  because a reviewer suits a release, whereas on the snapshot, which
  publishes on every merge, one would hold every run.

The environment applies to the publish jobs and nothing else: the
build, the checks, attestation and signing run as before. Empty, the
default, runs the publish jobs without one. An environment secret
takes precedence over a secret of the same name that the caller
passes. GitHub creates a missing environment, unprotected, the first
time a job names it, so configure the environment before naming it.

## Rebuilding Committed Bundles

A JavaScript action that commits its built bundle goes stale whenever
Dependabot updates a bundled dependency: Dependabot changes
`package-lock.json` and never runs the build. `bundle-check.yaml`
catches that, and on a Dependabot pull request repairs it.

The `check` job, named `Committed bundle matches sources 📦`, checks
out the commit under test (a pull request's head commit, not its
merge commit), deletes the bundle directory, runs `npm ci` and the
`build_script`, then compares the bundle with `git status --porcelain`,
passing `--untracked-files=all` and `--ignored=traditional`.
A file the build adds, changes or no longer writes makes the bundle
stale, even when the build leaves old output in place or a
`.gitignore` covers the bundle directory, and the job fails, since
that commit's bundle is stale. So every file in the bundle directory
must come from the build. The job holds
`contents: read` and nothing else.

When the bundle is stale and these all hold, the job also uploads
the rebuilt files, with a manifest of the files to add or change, the
files to delete and the commit the build used:

- the event is `pull_request`;
- the pull request's author (`github.event.pull_request.user.login`,
  not `github.actor`) is `dependabot[bot]`;
- the head repository is the base repository, not a fork;
- `repair_enabled` is `true`;
- the run of rebuild commits this workflow made at the head of the
  branch (commits carrying a `Bundle-Rebuilt-Path` trailer, followed
  down the first parent) holds none for the same bundle directory. A
  bundle still stale after its own rebuild means the build is not
  deterministic: the job says so and the workflow does not rebuild
  again. A rebuild of another bundle the caller checks does not count,
  but neither does it hide an earlier rebuild of this one, so two
  non-deterministic bundles cannot repair each other in turn. The
  check fetches the last 50 commits; a run of rebuilds that fills
  them stops the repair too.

`createCommitOnBranch` takes no file mode, so the job uploads
nothing and fails asking for a rebuild by hand when a file to add or
change is executable, or was executable in the head commit: a commit
made through the API would leave that bundle stale.

The check job references no secret, `APP_PRIVATE_KEY` included.
GitHub sends a runner each secret its job references, and the build
runs dependency code that could read a secret off that runner, so
the check decides without knowing whether the caller passed a key.

The `repair` job then runs with `permissions: {}`, and alone reads
`APP_PRIVATE_KEY`. Its first step after hardening the runner checks
for the key: with none, and `dry_run` false, it prints a notice that
no rebuild follows, naming the Actions secret when Dependabot did not
trigger the run, and the job stops there without failing; the
uploaded artefact expires after a day. A key without an
`app_client_id` fails the job. The build ran
dependency code that could forge the check job's outputs, so the job
repeats each condition it can read itself: `repair_enabled`, the
event, the author and the head repository, and it derives the bundle
directory from `path_prefix` and `bundle_path` rather than from the
check's outputs. It checks nothing
out and runs nothing from the pull request: it downloads the
artefact and refuses it unless it names that bundle directory and
holds regular files alone, every
path inside the bundle directory, no symlinks and no `..`, at most
1000 changed paths, 10 MiB per file and 20 MiB in all, built from the
pull request's head commit. It then mints a token for the
`app_client_id` App with `actions/create-github-app-token`, scoped to
the calling repository with `contents: write` alone, and makes one
commit on the pull request branch through the GraphQL
`createCommitOnBranch` mutation. `expectedHeadOid` names the commit
the check built from, so GitHub refuses the commit if the branch has
moved. The commit reads:

```text
Build: Rebuild committed bundle

Dependabot updated a bundled dependency without rebuilding dist/.
This commit holds the output of 'npm run build' at <SHA>, made by
the node-workflows bundle check.

[dependabot skip]

Bundle-Rebuilt-From: <SHA>
Bundle-Rebuilt-Path: dist
Signed-off-by: <app-slug>[bot] <<id>+<app-slug>[bot]@users.noreply.github.com>
```

Why it works this way:

- **An App token, not `GITHUB_TOKEN`.** A push made with
  `GITHUB_TOKEN` starts no workflow runs, so the required checks would
  never report on the rebuild commit and the pull request would stay
  blocked.
- **An API commit.** GitHub signs commits made through the API, which
  a branch requiring signed commits needs; a `git push` from the
  runner would carry no signature.
- **`[dependabot skip]`.** Without it, Dependabot stops rebasing a
  pull request someone else has pushed to. With it, Dependabot may
  overwrite the commit when it rebases, and the workflow rebuilds
  again.
- **Two jobs.** The build runs code from the updated dependencies, so
  the job that builds never holds a write credential.
- **The loop ends by itself.** The rebuild commit triggers a new run;
  the bundle now matches, the check uploads nothing and `repair`
  skips.

`dry_run: true` runs everything but the token, the sign-off lookup
and the commit, and reports the commit it would make in the repair
job's log and summary. It needs no private key.

### Setting up a caller

`examples/bundle-check/github.yaml` is a complete caller. Before
relying on it:

- **Store the App's private key as both a Dependabot secret and an
  Actions secret, under the same name.** A run that Dependabot
  triggers reads Dependabot secrets, not Actions secrets, and no
  environment secrets. The run the App's rebuild commit triggers has
  the App as its actor, so it reads Actions secrets instead. The
  caller passes the secret (`LF_RELENG_BOT_PRIVATE_KEY` in the
  example) as `APP_PRIVATE_KEY`, and the same expression resolves in
  either run. A caller that checks one bundle can do without the
  Actions secret, since its follow-up run finds the bundle fresh.
  A caller that checks more than one needs both: the first rebuild
  commit moves the head, so the other bundle's repair fails on
  `expectedHeadOid` and falls to the follow-up run, which without an
  Actions secret does not repair and says why. Whichever run holds
  the key, repair applies to a same-repository Dependabot pull
  request alone.
  The App's client ID is not secret; the example reads it from the
  `LF_RELENG_BOT_CLIENT_ID` variable.
- **Install the App on the calling repository.** The workflow scopes
  the token to that repository, and minting it fails where the App
  has no installation.
- **Update the required check's name.** Called through a reusable
  workflow, the check reports as
  `<caller job name> / Committed bundle matches sources 📦`, such as
  `Bundle / Committed bundle matches sources 📦` in the example. A
  ruleset that requires the name of an older, inline check needs
  updating to match.
- **Approve after the rebuild lands.** Where the ruleset dismisses
  stale reviews, the rebuild commit dismisses an approval given
  before it.
- **Let the rebuild commit pass the DCO check and the organisation's
  required workflows.** The App's token starts them on the new
  commit. The commit carries a `Signed-off-by` trailer for the App's
  bot account, which is the commit's author, for a DCO check that
  needs one.

## Verifying Release Artefacts (Model A)

The attestation and the signature both come from jobs inside this
reusable workflow, so the Sigstore certificate behind each one names
the reusable workflow as the signer. The calling run's repository and
tag appear in the GitHub extensions of the certificate, not in its
identity:

<!-- markdownlint-disable MD013 -->

| Certificate field                             | Binds                                       | Value                                                                                                |
| --------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Subject Alternative Name (identity)           | This workflow, at the ref the caller pinned | `https://github.com/lfreleng-actions/node-workflows/.github/workflows/build-test-release.yaml@<ref>` |
| GitHub Workflow Repository                    | The calling repository                      | `<owner>/<repo>`                                                                                     |
| GitHub Workflow Ref and Source Repository Ref | The tag the caller ran on                   | `refs/tags/<tag>`                                                                                    |
| GitHub Workflow Trigger                       | The triggering event                        | `push`                                                                                               |

<!-- markdownlint-enable MD013 -->

`<ref>` is whatever follows `@` in the caller's `uses:` line,
typically a node-workflows commit SHA. Check the identity and the
extensions together: the identity alone accepts an artefact that any
project released through this workflow, and the extensions alone
accept one from any workflow that ran on that tag.

The extensions describe the calling run, not the checkout. The
`repository` and `ref` inputs can point the build at other source, so
the extensions identify the packaged source when the caller leaves
both inputs empty, as the examples do, and not otherwise.

Verify the SLSA build provenance attestation with GitHub CLI v2.102.0
or later; earlier releases matched `--signer-workflow` as a prefix
([GHSA-wjmr-j3rp-mh2g]) and `--source-ref` without regard to case
([GHSA-4mq3-hpgx-9cx8]). `--signer-workflow` is mandatory: without it
`gh` expects a signer in the project repository and rejects every
release:

<!-- markdownlint-disable MD013 -->

```shell
gh attestation verify <package>-<version>.tgz \
  --repo <owner>/<repo> \
  --signer-workflow lfreleng-actions/node-workflows/.github/workflows/build-test-release.yaml \
  --source-ref refs/tags/<tag>
```

<!-- markdownlint-enable MD013 -->

When `sbom_enabled` is on, the same job also attests the CycloneDX
SBOM against the same tarball. `gh` checks SLSA provenance unless told
otherwise, so name the CycloneDX predicate type to verify the SBOM
attestation instead:

<!-- markdownlint-disable MD013 -->

```shell
gh attestation verify <package>-<version>.tgz \
  --repo <owner>/<repo> \
  --signer-workflow lfreleng-actions/node-workflows/.github/workflows/build-test-release.yaml \
  --source-ref refs/tags/<tag> \
  --predicate-type https://cyclonedx.org/bom
```

<!-- markdownlint-enable MD013 -->

The SBOM describes the project's dependencies as `sbom-action`'s syft
backend resolves them from the lockfile, not the list of files inside
the tarball. The attestation states that this workflow produced this
SBOM for this release. npm records build provenance and has no
place for an SBOM, and adding one to the tarball would change the
attested bytes, so the attestation is what ties the SBOM to the
published package.

Any copy of the tarball verifies, the registry's included, since both
lanes publish the archive they attest. `npm pack <package>@<version>`
fetches the registry's copy.

Both `gh` commands verify a Model B release, with `merge.yaml` in place
of `build-test-release.yaml` in `--signer-workflow`, and
`--source-ref` set to the GitHub ref of the run that published it:
the pushed branch, or the ref a `workflow_dispatch` targeted.

Verify the Sigstore signature bundle with cosign v3 or later. The
workflow emits a v0.3 Sigstore bundle, which cosign v2.2 cannot read:

<!-- markdownlint-disable MD013 -->

```shell
cosign verify-blob \
  --bundle <package>-<version>.tgz.sigstore.json \
  --certificate-identity-regexp \
  '^https://github\.com/lfreleng-actions/node-workflows/\.github/workflows/build-test-release\.yaml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository <owner>/<repo> \
  --certificate-github-workflow-ref refs/tags/<tag> \
  --certificate-github-workflow-trigger push \
  <package>-<version>.tgz
```

<!-- markdownlint-enable MD013 -->

Both commands accept any revision of this workflow. To pin the
revision as well, take the commit SHA from the project's caller at the
release tag, add `--signer-digest <sha>` to the `gh` command, and
replace cosign's `--certificate-identity-regexp` with
`--certificate-identity` and the full SAN ending in `@<sha>`.

[GHSA-wjmr-j3rp-mh2g]: https://github.com/cli/cli/security/advisories/GHSA-wjmr-j3rp-mh2g
[GHSA-4mq3-hpgx-9cx8]: https://github.com/cli/cli/security/advisories/GHSA-4mq3-hpgx-9cx8

## Usage

### GitHub-native caller

<!-- markdownlint-disable MD013 -->

```yaml
jobs:
  build-test:
    permissions:
      contents: read
      pull-requests: read
    # yamllint disable-line rule:line-length
    uses: lfreleng-actions/node-workflows/.github/workflows/build-test.yaml@<SHA>  # vX.Y.Z
```

<!-- markdownlint-enable MD013 -->

Pin the `uses:` reference to the commit SHA of a node-workflows
release. Never use a mutable ref such as `@main`, which follows
whatever lands upstream without review. See `examples/build-test/`,
`examples/build-test-release/`, `examples/merge/` and
`examples/bundle-check/` for complete callers, including tag-push
release and push-to-main merge triggers.

### Gerrit-wrapped caller

For projects where Gerrit serves as the source of truth,
gerrit_to_platform dispatches caller workflows through
`workflow_dispatch` with nine `GERRIT_*` inputs. The naming contract
requires the verify caller filename to contain both `gerrit` and
`verify` (for example `gerrit-verify.yaml`) and the merge caller
filename to contain both `gerrit` and `merge` (for example
`gerrit-merge.yaml`). See the `gerrit.yaml` variants under
`examples/` for complete callers, including vote/comment plumbing.

## Test Results and Coverage

The `tests` job can summarise a run in its job summary and keep the
reports as artefacts. Both inputs take paths relative to
`path_prefix`, and both are off by default:

<!-- markdownlint-disable MD013 -->

| Input               | Points at                                                      | Job summary                                   | Artefact        |
| ------------------- | -------------------------------------------------------------- | --------------------------------------------- | --------------- |
| `junit_report_path` | A glob of JUnit XML files (`*` and `**` allowed)               | Test counts: passed, failed, errored, skipped | `node-junit`    |
| `coverage_path`     | `lcov.info`, `coverage-summary.json`, or a directory of either | Line, branch, function and statement coverage | `node-coverage` |

<!-- markdownlint-enable MD013 -->

Reporting never changes the job's result. The `Run tests` step alone
decides pass or fail, honouring `test_permit_fail`, and the reports
still render after a failing run, when they matter most. A report
that does not exist raises a warning, not an error: a suite that
crashes before writing one has already failed the job. The workflow
reports coverage but enforces no threshold.

[junit-test-report-action](https://github.com/lfreleng-actions/junit-test-report-action)
renders the JUnit counts. For coverage, the job reads the istanbul
`json-summary` format when `coverage-summary.json` exists, and
otherwise totals the `LF`/`LH`, `BRF`/`BRH` and `FNF`/`FNH` records of
`lcov.info`. `lcov.info` carries no statement count, so that row
needs `coverage-summary.json`. The `node-coverage` artefact holds
what `coverage_path` names: name the directory to keep the HTML
report beside `lcov.info` for a later Sonar or Codecov job. With
`test_node_versions` set, each leg suffixes these names as described
in [Testing across Node.js versions](#testing-across-nodejs-versions).
A run that calls the workflow more than once with these inputs set
needs a distinct `artifact_suffix` per call; see
[Calling a workflow more than once in a run](#calling-a-workflow-more-than-once-in-a-run).

The tests job runs `package.json` scripts by name, and accepts names
made of letters, digits, `-` and `_` (`test-ci`, not `test:ci`). Add
a script that writes the reports and select it with `test_script`:

```yaml
    with:
      test_script: 'test-ci'
      junit_report_path: 'junit.xml'
      coverage_path: 'coverage'
```

A `test-ci` script for each common runner, writing `junit.xml` and a
`coverage` directory:

<!-- markdownlint-disable MD013 -->

- Jest, with the `jest-junit` package:

  ```json
  "test-ci": "jest --ci --coverage --coverageReporters=lcov --coverageReporters=json-summary --reporters=default --reporters=jest-junit"
  ```

- Vitest, with `@vitest/coverage-v8`. Without `reportOnFailure`,
  Vitest writes no coverage for a failing run:

  ```json
  "test-ci": "vitest run --reporter=default --reporter=junit --outputFile.junit=junit.xml --coverage --coverage.reporter=lcov --coverage.reporter=json-summary --coverage.reportOnFailure"
  ```

- Mocha, with the `mocha-junit-reporter` and `c8` packages:

  ```json
  "test-ci": "c8 --reporter=lcov --reporter=json-summary mocha --reporter mocha-junit-reporter --reporter-options mochaFile=junit.xml"
  ```

- The Node.js test runner, with no packages. Its coverage is still
  experimental and writes `lcov.info` alone, and each
  `--test-reporter-destination` directory has to exist already, so
  this writes both reports to the project root; set
  `coverage_path: 'lcov.info'`:

  ```json
  "test-ci": "node --test --experimental-test-coverage --test-reporter=spec --test-reporter-destination=stdout --test-reporter=junit --test-reporter-destination=junit.xml --test-reporter=lcov --test-reporter-destination=lcov.info"
  ```

<!-- markdownlint-enable MD013 -->

> [!NOTE]
> junit-test-report-action counts `<testsuite>` elements. Node.js
> writes a top-level `test()` straight under `<testsuites>`, where
> the summary misses it: group tests in a `describe()` or `suite()`.

## Self-testing

`.github/workflows/testing.yaml` exercises `build-test.yaml` on pull
requests against pinned Node.js fixture repositories (a modern npm
project and a legacy ONAP project), and against the npm fixture's
pnpm, pnpm workspace, Yarn Berry, Yarn classic and Bun variants. The
`build-test-assert` job then checks what those runs produced, beyond
their passing verdicts. Each leg passes its name as
`artifact_suffix`, so the check knows whose artefact is whose:

- every leg uploads one SBOM, CycloneDX JSON listing at least one
  component (a variant leg's may list none, with a notice, since syft
  may not read every tool's lockfile); the `test-node-project` SBOM
  lists that package, `express` and its transitive dependency
  `body-parser`, all versioned, and no other leg's SBOM lists
  `test-node-project`;
- the leg that sets `test_artifact_path` fans its tests out over
  `test_node_versions`, and uploads one
  `node-test-results-node-<version>-test-node-project` artefact per
  version and no other `node-test-results` artefact;
- the audit and Grype jobs of every leg ran; a skipped job fails
  the check;
- every leg's lint job succeeded; the `test-node-project` leg, whose
  `.pre-commit-config.yaml` lists `eslint`, `prettier`, `tsc` and
  `gha-workflow-linter` under `ci.skip`, ran the linting action, and
  every other leg, which has no configuration, skipped it;
- every variant leg's build and tests jobs succeeded, and each
  variant but the pnpm workspace uploaded the `dist/` its build
  wrote as `node-build-output-<leg>`;
- each leg's Grype job downloaded, by the artefact ID its download
  step names, the SBOM its own leg uploaded, so legs that cross over
  fail the check;
- the `test-node-project` leg's Grype job kept its gate on, with the
  reason `the dependency-change signal was unavailable`: the leg runs
  the `dependencies-changed` gate against a fixture at a pinned
  commit, which detection cannot resolve.

Every leg also passes the [Egress allow-list](#egress-allow-list)
inputs in `block` mode: `lfreleng-actions//` as an unpinned
supplemental list and `github.com:443` inline. Neither grants
anything new, since the first resolves to the organisation list the
baseline loads and the second is already on it, so the legs prove the
workflow passes the inputs through.

Neither npm fixture emits `dist/`, so the check makes no claim about
their `node-build-output` artefact. The `lint` job in `testing.yaml`
covers the failing case: it runs the linting action at the commit
`build-test.yaml` pins, with `hooks: 'eslint'`, over two copies of the
npm fixture, and requires the copy with a seeded unused variable to
fail and the unmodified copy to pass. It also asserts the lint job's
wiring, inputs and configuration guard from the workflow file. The
`dependency-change-resolved` jobs cover the resolved side of the
`dependencies-changed` gate, which no fixture leg can reach: they run
detection and Grype at `build-test.yaml`'s pins over the pull
request's own merge commit, and require a `true` or `false` verdict to
reach Grype as the matching gate reason. The
`dependency-change-wiring` job holds `build-test.yaml` to the same
expressions and drives its ecosystems validation. The `gha-pin-policy`
hook checks pin agreement and the minimums in
[`.github/pin-policy.yaml`](.github/pin-policy.yaml). The
`grype-input-contract` job runs `tests/test-grype-validation.sh`,
which holds every lane's `gerrit-validate` to validating its Grype
inputs through `grype-scan-action`'s validation mode: one call for
validation and one for scanning, every key of the scan step's `with:`
block mirrored as the identical string, whatever the shape of its value,
except a fixed, named set (the SBOM, the artefact name, the token and
the dependency-change signal), nothing else, no shell check of an
input the action owns, and the lanes' declared defaults. It compares
values as the strings the YAML holds and evaluates no expression:
which values the action rejects is the action's own suite's concern.
A called workflow that fails marks the run red, so `testing.yaml`
calls no lane with a bad input; the script instead holds each lane to
the shape that fails fast at the first hop: `gerrit-validate` has no
`needs`, `if` or `continue-on-error`, the validator step has no
`continue-on-error`, every job that lists `gerrit-validate` in its
`needs` has an `if:` naming none of `always()`, `cancelled()` or
`failure()` (a substring test, so a validation failure skips it), and
every other job transitively needs one of those first-hop jobs. How a
downstream job guards on its own upstream is the workflows' existing
design, outside the check. It
then mutates a copy of a lane in each way the check must catch. The
release and merge workflows
need tag-push and merged-commit contexts (plus publish credentials),
so instantiating repositories exercise those through their own
release and merge cycles. `testing.yaml` still checks their package
manager handling from the workflow files: the `package-managers` job
asserts the `node-build-action` and `node-audit-action` wiring and
drives the snapshot specifier guard, and the `release-pack` job runs
the shared pack steps against the fixture's pnpm workspace member and
Yarn Berry variant.

The `node-eol-check` job holds the three lanes' end-of-life steps
identical, then runs them against facts the pinned
supported-versions-action reports in offline mode and a fixture
report. It covers `warn` and `fail`, a rejected behaviour, aliases,
duplicates, patch versions, a policy-excluded line, a line with no
facts, and missing or unreadable facts.

The `bundle-check` job runs `tests/test-bundle-check.sh`, which needs
no live Dependabot pull request. It lifts each step out of
`bundle-check.yaml` and drives it against a local npm project whose
build writes `dist/` and leaves old output in place: a fresh bundle
passes and a stale one names each file to add, change or delete, also
under a `.gitignore` that covers the bundle; each repair condition
(event, author, fork, the repair switch, and a run of rebuild commits
at the head that already rebuilt the bundle, as in an A/B/A loop)
gives the expected verdict; the repair job's key check stops without a
key, names the Actions secret in the run the App's rebuild push
triggers, and lets a dry run through; staging refuses a new executable
file and a change to a committed executable one; artefact validation
refuses a symlink, a path outside the bundle directory, an oversized
artefact, a build from another commit, and a bundle directory other
than the inputs name even when a forged check output agrees with it;
and the commit request the dry run reports carries the additions,
deletions, `expectedHeadOid` and message, and once applied leaves a
bundle the check passes. It also holds the workflow's permissions,
pins and dry-run steps to their design, checks that a forged repair
output cannot run the repair job with `repair_enabled` false, and
fails if any part of the check job references the `secrets` context.
Run it locally with `bash tests/test-bundle-check.sh`.
