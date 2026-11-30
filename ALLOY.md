# GPUI Alloy maintenance

Use the validated snapshot [gpui-alloy/20261003.2](https://github.com/AprilNEA/gpui-alloy/tree/gpui-alloy/20261003.2), which identifies S `9d59ea617d75d02e4645eefd22844235431138c8`. For Git dependencies and exports, pin that full commit SHA. The `main` branch also carries later documentation commits and acceptance records.

The 2026-11-30 synchronization moves U to Zed `a733bee2450c64be92a98624aab0211795ceb3ab` and carries GPUI-001 through GPUI-006 and GPUI-010 through GPUI-012, and adds GPUI-013. GPUI-007, GPUI-008, and GPUI-009 are not carried. The new S passed the standalone checks except one upstream release-mode failure; it has no snapshot tag until a consumer accepts it. See the [20261130 sync record](#20261130-sync-record).

GPUI-012 passed local standalone and consumer acceptance on 2026-10-04. The signed local snapshot tag `gpui-alloy/20261004.1` identifies S `1a77576c8ef715f2ceaece8af18017cb360434c9`. The new source, standalone, and consumer refs have not been pushed. The published release remains `gpui-alloy/20261003.2`.

## Repository roles

| Repository | Responsibility |
| --- | --- |
| [zed-industries/zed](https://github.com/zed-industries/zed) | Upstream GPUI development and PR review. |
| [AprilNEA/zed](https://github.com/AprilNEA/zed) | Full source history, independent patch branches, and the `downstream/gpui` integration branch. |
| [AprilNEA/gpui-alloy](https://github.com/AprilNEA/gpui-alloy) | Standalone GPUI workspace, exports, current maintenance policy, and acceptance records on `main`. |
| [AprilNEA/gpui-alloy-archive](https://github.com/AprilNEA/gpui-alloy-archive) | The earlier full-history Alloy repository, original refs, signed tags, and validation evidence. |

The standalone repository has an independent Git history. Do not copy the full source Git database, old refs, or old tags into this repository. Do not make an upstream or source integration commit a parent of a standalone commit.

The archive entry point is [main at `3ec8404e11262fb038e15b583724e2a35809dfae`](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/ALLOY.md). Preserve that archive commit and every archived object. Keep current maintenance records here instead of adding new archive commits.

Old commit and tag references must use the archive URL. In particular, use `https://github.com/AprilNEA/gpui-alloy-archive.git` for an old Git dependency pinned to D. Reusing the old repository name prevents reliance on rename redirects. Existing local vendor files remain valid until the consumer imports another snapshot.

The source notices that link to this document remain valid. Keep those notices unchanged when moving the source between repositories.

## Source contract: U → D → S → V

| Symbol | Meaning | Current value |
| --- | --- | --- |
| U | Fixed upstream baseline in the full source repository. | `a733bee2450c64be92a98624aab0211795ceb3ab` |
| D | Full source integration commit containing the downstream patches. | `586ca1f1bcfba933096515a63a8b408a4e392468`, local only. |
| S | Independently versioned standalone commit projected from D. | Recorded in the [20261130 sync record](#20261130-sync-record); local only. |
| V | Consumer commit that imports an export of S. | None yet. The previous V `dbc4f20bb1ccc851b1be48cbb2e0ff74415360c8` imports the GPUI-012 snapshot. |

U must be an ancestor of D in `AprilNEA/zed`. D → S is a source projection, not a Git ancestry relationship. S → V is a fixed Git tree export followed by a consumer import.

[ALLOY-SOURCE.json](ALLOY-SOURCE.json) identifies the source repository, U, D, and the original export record digest. The preserved [source export record](alloy-source/ALLOY-SNAPSHOT.json) has format 1 and SHA-256 `a8b922e9b2c5d0e6f2d61f0eb24f9a09f40df55bbd16105940751d4795eb4a23`.

Preserve these six provenance files in S and in every consumer export:

- `ALLOY-SOURCE.json`
- `alloy-source/ALLOY-SNAPSHOT.json`
- `alloy-source/Cargo.toml`
- `alloy-source/Cargo.lock`
- `alloy-source/.cargo/config.toml`
- `alloy-source/rust-toolchain.toml`

The four source control files and the original export record retain their original bytes. They describe D. The active standalone root configuration describes S.

An independent comparison against the actual fixed D must establish the D → S source relationship. A consistent JSON record alone does not prove that relationship. Record the path set, content, file modes, symlink targets, and permitted root configuration changes.

GPUI production files must match the recorded D projection. If a production file needs a change, make the change in a source topic branch first. Integrate a new D before importing the change into S. Do not maintain another implementation directly in the standalone repository or consumer vendor directory.

S cannot contain its own commit SHA. V cannot contain its own commit SHA. Record exact S, exact V, validation logs, and publication results in a later documentation commit. The snapshot tag must continue to identify the tested S, even when `main` advances to that documentation commit.

## Branch, record, and signing policy

Each potential upstream PR must have one independent topic branch in `AprilNEA/zed`. Each branch must address one problem. Keep Alloy tools, root maintenance documents, and unrelated patches out of upstream topic branches.

Use a stable `GPUI-NNN` identifier for each patch. Record the topic head, original source, base, dependencies, integrated commit, PR, checks, and retirement condition. Preserve the identifier across rebases. If a topic splits into independent problems, assign new identifiers and record the relationship.

Use `GPUI-Patch: GPUI-NNN` trailers for new downstream topic commits. GPUI-005 has a historical `Patch-ID` trailer; preserve that history. Upstream submission messages may follow the upstream convention without internal trailers.

A dependent topic may use another topic as its base. Record that dependency explicitly. Do not assume upstream maintainers accept stacked PRs. Rebase or separate the submission after checking the current upstream requirements.

Keep `local/*` branches for local-only changes or adaptations of existing PRs. A local adaptation does not update the original PR branch. Preserve the original PR branch until a deliberate PR update is ready.

Sign new authored commits and annotated snapshot, registry release, or archive tags. Preserve upstream commits, authorship, existing commit objects, and existing tag objects. Do not re-sign imported history. Before rewriting a working topic branch, preserve its old head with an archive reference and record the mapping.

Published snapshot and registry release tags are immutable. Never move a published tag to another commit or replace its tag object. If a correction is required, create a new snapshot number or registry version. The one-time signing conversion before the first remote publication does not authorize later history rewrites.

Create a snapshot tag only after both validation layers pass: the exact GPUI revision and the consumer using its exact export. Registry release tags also require the package and registry consumer checks in the version policy below. Verify the commit and tag signatures before publication. Confirm the remote object IDs after publication.

Keep licenses and attribution. Every modified Apache-2.0 file must carry a prominent modification notice. A repository-level notice alone is insufficient. Add new notices in the downstream integration when needed; keep existing notices through export.

## Crates.io version policy

The first non-prerelease registry version is `0.1.0`. Alloy owns this version series independently of Zed. The current validated delivery remains the Git snapshot above; this policy does not record a crates.io publication.

The reference is gpui-kit's [publishing script at `d89a9b2`](https://github.com/longbridge/gpui-kit/blob/d89a9b272292f30c724e7098a965287d6d912307/script/bump-gpui.ts). That script uses a shared `0.3.N` version, exact internal dependencies, a recorded Zed revision, and continuation of partially published versions. Alloy uses the following compatibility and artifact rules.

### Version selection

Use one `0.MINOR.PATCH` version for every Alloy package in a release. Freeze the package list and required registry dependency closure in a release manifest. Determine that list during packaging review; the 26 source crates do not automatically define the registry release list.

| Change | Required version |
| --- | --- |
| First non-prerelease release. | `0.1.0`. |
| Backward-compatible fix, feature, upstream synchronization, or packaging correction. | Increment `PATCH`, for example `0.1.0` to `0.1.1`. |
| Incompatible API, public dependency type, documented behavior contract, default feature set, or supported platform requirement. | Increment `MINOR` and reset `PATCH`, for example `0.1.3` to `0.2.0`. |
| Higher minimum supported Rust version, or compatibility that cannot be established. | Increment `MINOR` and reset `PATCH`. This is Alloy's conservative compatibility policy. |
| Maintenance documentation changes outside published packages. | No registry release. |

Judge upstream synchronizations by their effect on Alloy consumers. An upstream manifest version or commit date does not establish compatibility. Record the compatibility decision and affected APIs in the release notes.

Cargo treats `0.MINOR.*` as one compatible series. Preserve that contract within each series. See [Cargo version requirements](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#default-requirements).

When public candidate testing is needed, use `0.MINOR.PATCH-rc.N`, starting at `rc.1`. Candidate consumers must select the exact version with `=`, such as `=0.1.0-rc.1`. Select the final core version under the same compatibility rules. The non-prerelease release must pass its own package checks.

Do not encode dates or upstream versions in the registry version. Do not use `+alloy.N` as a release counter: registry version uniqueness ignores build metadata. Keep dates in snapshot tags and source SHAs in release metadata. See [Cargo version uniqueness](https://doc.rust-lang.org/cargo/reference/registry-index.html#version-uniqueness).

### Package family and provenance

Dependencies between Alloy packages in the release manifest must use the exact shared version, such as `=0.1.0`. Publish the complete family for each release, including packages whose implementation did not change. Keep third-party dependency versions independent of the Alloy version.

Exact internal requirements select the tested family. Conflicting exact requirements can prevent dependency resolution. Different `0.MINOR` series can coexist, but their public Rust types are not interchangeable. Do not claim that exact requirements eliminate all duplicate package identities.

Keep upstream package names and versions unchanged in S. Apply registry package names, versions, publish flags, and dependency metadata through a reproducible packaging projection. Record every changed manifest field. Preserve production implementation, resources, licenses, and the six provenance files. Implementation changes must still enter through a source topic branch and a new D.

A registry packaging projection may adapt a build script only to locate byte-identical build inputs inside its package. Record the exact adapter diff and input digests. Keep the original build script unchanged in S. Materialize package-external license links with the same license bytes. Omit development dependencies and source-only test, example, and benchmark targets from registry manifests; retain their sources and validation in S. Preserve public library features.

When a fixed external Git dependency differs from its registry release, publish the required fixed source as an additional Alloy package. Record its own repository, full revision, original package identity, and licenses. Include that package in the shared release version and exact internal dependency rules. An audited equivalent registry package may replace a Git dependency; record the source and dependency comparison. Root workspace patches do not propagate to registry consumers, so validate and record the resolved registry graph separately.

Use a signed annotated `vVERSION` tag for a registry release, including a candidate release. The tag must identify a signed release commit that fixes S and the packaging tool revision. Preserve `gpui-alloy/YYYYMMDD.N` tags as source snapshot identities; do not move or reuse a snapshot tag for a registry release.

Record U, D, S, the release commit, the packaging tool revision, the source-to-registry package name map, and the complete package list. Record each uploaded archive's SHA-256, compatibility decision, validation results, and final tag object in the release record. Add commit and tag identities in a later documentation commit, as required by the source contract.

### Publication and interrupted releases

1. Before the first upload, freeze the release manifest, source revision, packaging tool revision, and transformed package contents.
2. Validate the generated packages and a clean consumer against the generated package set. The existing source snapshot checks remain required.
3. Publish dependencies before their dependents. Record and preserve each package archive and its SHA-256 before uploading that archive.
4. After an interruption, compare each already published package's registry checksum with the frozen archive record. Resume only the missing packages from the same frozen release. The highest registry version alone does not authorize continuation.
5. If any package needs different contents, mark the release incomplete and select a new version under the compatibility rules. Publish the complete family under the new version. Preserve the partial publication record; yanking a package does not free its version number.
6. After all packages are available, validate a clean consumer that resolves the Alloy family from crates.io without local path, Git, or workspace patch overrides. Record the resolved package identities and platform scope. The vendor-only source verifier cannot establish registry acceptance.
7. After all checks pass, create the signed registry release tag and mark the release complete. Preserve published package versions and tags permanently.

## Prepare a registry release

The registry projector reads a fixed S and the audited dependency mappings. The output directory must not exist. Provide local Git checkouts for the external sources in `extra-members.json`; keep each recorded repository URL and full revision unchanged.

```sh
python3 script/gpui_registry.py \
  --revision 9d59ea617d75d02e4645eefd22844235431138c8 \
  --version 0.1.0 \
  --git-overrides docs/releases/0.1.0/git-overrides.json \
  --registry-overrides docs/releases/0.1.0/registry-overrides.json \
  --extra-members docs/releases/0.1.0/extra-members.json \
  --output /new/registry-workspace
```

The `0.1.0` candidate contains 31 packages: the 26 standalone crates and fixed `async-tar`, `reqwest`, `font-kit`, `smol`, and `async-process` sources. The additional packages preserve fixed forks and the dependency path required by `util`. See the [dependency audit](docs/releases/0.1.0/dependency-audit.json), [process dependency audit](docs/releases/0.1.0/process-dependency-audit.json), [Git mappings](docs/releases/0.1.0/git-overrides.json), [registry mappings](docs/releases/0.1.0/registry-overrides.json), and [projection record](docs/releases/0.1.0/projection.json).

The [first preflight](docs/releases/0.1.0/preflight-1.log) exposed the required `async-process::Child::adopt_raw_pid` API. The registry projection preserves the source patch through the Alloy `smol` dependency. The `async-task`, `calloop`, and `windows-capture` root patches remain omitted; the registry graph requires separate compilation and consumer acceptance.

The projector preserves original Rust library names and dependency aliases. Consumer manifests must use aliases such as `gpui = { package = "gpui-alloy", version = "=0.1.0" }`. Package names alone do not make separately resolved GPUI types interchangeable.

The projection record includes all manifest diffs, source and generated file inventories, license link materializations, build input copies, and dependency order. Every generated package also contains `ALLOY-REGISTRY-SOURCE.json` with its own source identity and generator digests. A projection record does not establish publication or consumer acceptance.

Run Cargo package checks and validate the generated package set before uploading. Keep build output outside the generated workspace. After publication, validate the registry consumer under the publication procedure above. Record archive checksums and results with the release; do not infer acceptance from the projector's unit tests.

Generate a workspace lockfile with Cargo before the first package validation. Preserve the lockfile with the release records. Use `--locked` for package and publish commands. For the frozen `0.1.0` candidate, copy [registry.Cargo.lock](docs/releases/0.1.0/registry.Cargo.lock) into the generated workspace before running those commands. See the [release record](docs/releases/0.1.0/README.md) and [archive checksums](docs/releases/0.1.0/archives.json) for the validated inputs.

Cargo rebuilds archives during publication. Keep the generated workspace, lockfile, Cargo version, and configuration fixed. Compare registry checksums with the frozen archive record after each successful upload. If publication stops, determine the remaining package set from the release manifest and confirmed registry checksums. Exclude confirmed uploads when resuming `cargo publish --workspace`; include the package that failed unless its upload is confirmed.

## Verify a registry consumer

After all release archives are published, run the registry verifier with Cargo available:

```sh
python3 script/gpui_registry_consumer.py \
  --consumer /path/to/consumer \
  --projection docs/releases/0.1.0/projection.json \
  --archives docs/releases/0.1.0/archives.json \
  --target aarch64-apple-darwin
```

Create `archives.json` from the frozen uploaded archives. Each `packages` entry must contain `name`, `version`, and `sha256`. The manifest must contain exactly the complete release family.

The verifier obtains fresh locked Cargo metadata with all consumer features enabled. Every reachable Alloy package must have one identity, the exact release version, a crates.io source, and the recorded archive checksum. The verifier rejects reachable original package names from the release manifest and unrecorded `gpui-alloy-*` packages. The output records input digests, the target, and the checked package identities. Run the consumer's formatter, linter, and behavior tests after this identity check.

## Current patch ledger

AprilNEA maintains all thirteen patches. D contains ten topics: GPUI-001 through GPUI-006 and GPUI-010 through GPUI-013. The table lists the topic heads rebased onto the current U. These heads are local until an explicit push; the published branches in `AprilNEA/zed` still point at the 2026-10-03 heads, which the earlier acceptance record links.

GPUI-007, GPUI-008, and GPUI-009 remain at their 2026-10-03 heads on the previous U and are not in D. Upstream rewrote scene batching between the two baselines ([#65814](https://github.com/zed-industries/zed/pull/65814), [#66810](https://github.com/zed-industries/zed/pull/66810), [#66811](https://github.com/zed-industries/zed/pull/66811), [#67311](https://github.com/zed-industries/zed/pull/67311)). GPUI-007 must be redesigned on the new draw-order model before GPUI-008 and GPUI-009 can follow. Consumers that need these materials stay on the previous snapshot.

Unless a dependency is listed, each topic is based on U. GPUI-005 does not depend on GPUI-003. GPUI-010 contains the native popup adaptation and a later hidden-popup lifecycle fix.

| Patch | Source branch | Signed topic head | Dependency |
| --- | --- | --- | --- |
| GPUI-001 | `fix/gpui-cancel-pending-activation` | `ecd0a170145b9b9481015e5a5c8c5e65bd40ba42` | None. |
| GPUI-002 | `fix/gpui-interceptor-propagation` | `d1b471d47a922d6c060548803aecc095bdf791d5` | None. |
| GPUI-003 | `test/gpui-accessibility-window` | `9475165f87fde04af2946ef9c6924763aee793a1` | None. |
| GPUI-004 | `fix/gpui-spring-clock` | `eda586163221070da11fe58111145a5b0fd29d21` | None. |
| GPUI-005 | `feat/gpui-inert` | `ea1ee1d96e733ef1b6af141095a7a020eee59694` | None. |
| GPUI-006 | `feat/gpui-autoscroll-on-focus` | `c83ef4ddfe31ad0093640965703bcecfcc2ef0be` | GPUI-005. |
| GPUI-007 | `feat/gpui-ordered-backdrop` | `1f55d0eaf4b55a88316ee1b4fb30bdb9a564e5d0`; previous U, not in D. | None. |
| GPUI-008 | `feat/gpui-continuous-quad` | `91f103447160b013c67e74f60204f1dadd039b74`; previous U, not in D. | GPUI-007. |
| GPUI-009 | `local/gpui-inactive-clear` | `271ec2547b5f81740cd1f1855ec647e50b98a852`; previous U, not in D. | GPUI-008, including GPUI-007. |
| GPUI-010 | `local/gpui-010-native-popup` | `55681707aebe7b25b49ac5def83ed7378770f465` | None. |
| GPUI-011 | `local/gpui-011-popup-decorations` | `1a4de687f39a50e9d63e1d9c42fd81d35dc1741d` | None. |
| GPUI-012 | `fix/gpui-accessibility-focus-forwarding` | `fbda46eb567246237b231d9471bca40004aa987b` | None. |
| GPUI-013 | `local/gpui-013-variable-font-weight` | `2fc16c433246e38c539eb57f318d57c5cec35edf` | None. |

The local full source integration branch is `downstream/gpui` at D. Its published head remains the previous D until an explicit push. The [archived signing map](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/signing-map.json) maps original topic commits and integration commits to their signed objects.

| Patch | Behavior | Upstream route | Regression source |
| --- | --- | --- | --- |
| GPUI-001 | Cancel pending keyboard and pointer activation when click handlers disappear. | One fix PR; not submitted. | [div tests](crates/gpui/src/elements/div.rs). |
| GPUI-002 | Honor interceptor propagation before raw capture and bubble handlers. | One fix PR; not submitted. | [key dispatch tests](crates/gpui/src/key_dispatch.rs). |
| GPUI-003 | Expose test-window accessibility actions and activation. | One test-support PR; not submitted. | [test window](crates/gpui/src/platform/test/window.rs). |
| GPUI-004 | Use the scheduler clock for Spring animation. | One fix PR; not submitted. | [animation tests](crates/gpui/src/elements/animation.rs). |
| GPUI-005 | Preserve painting while excluding an inert subtree from input, focus, platform text input, and accessibility. | Discuss the API before a PR. | [inert tests](crates/gpui/src/elements/inert.rs), [input tests](crates/gpui/src/input.rs). |
| GPUI-006 | Reveal focused descendants with scoped, nested scroll offsets. | Discuss the API and GPUI-005 dependency before a PR. | [focus scrolling tests](crates/gpui/src/elements/div/scroll_focus_tests.rs). |
| GPUI-007 | Preserve backdrop ordering and render backdrop effects in Metal. | Discuss the platform contract and cost before a PR. | [scene tests](crates/gpui/tests/ordered_backdrop.rs), [backdrop](crates/gpui_apple/tests/backdrop.rs), [numeric](crates/gpui_apple/tests/numeric_reference.rs), [optical](crates/gpui_apple/tests/optical_reference.rs). |
| GPUI-008 | Render continuous rounded quads. | Discuss the drawing API and GPUI-007 dependency before a PR. | [continuous corners](crates/gpui_apple/tests/continuous_corners.rs). |
| GPUI-009 | Render inactive Clear with public ColorSync conversion. | Local-only. | [Clear](crates/gpui_apple/tests/clear.rs), [color management](crates/gpui_apple/tests/color_management.rs). |
| GPUI-010 | Add native anchored popups and correct hidden-popup lifecycle handling. | Existing [PR #64353](https://github.com/zed-industries/zed/pull/64353); the local lifecycle fix has not updated that PR. | [native popup](crates/gpui_macos/tests/native_popup.rs), [popup example](crates/gpui/examples/popup.rs). |
| GPUI-011 | Remove native decoration from untitled popup windows. | Existing [PR #64430](https://github.com/zed-industries/zed/pull/64430). | [popup decorations](crates/gpui_macos/tests/popup_decorations.rs). |
| GPUI-012 | Forward native accessibility focus to the content view's focused control. | One fix PR; not submitted. | [accessibility focus](crates/gpui_macos/tests/accessibility_focus.rs). |
| GPUI-013 | Render and lay out Linux variable fonts at the requested weight. | Adopts open [PR #62832](https://github.com/zed-industries/zed/pull/62832) by Ravi Arnan; the local follow-up that shapes at the instance weight is not in that PR. | [cosmic text tests](crates/gpui_wgpu/src/cosmic_text_system.rs). |

Both existing PRs were open at the 2026-10-03 source audit. Recheck their current base, review, and CI status before an update. The migration must preserve these original PR refs:

| Patch | Original branch in `AprilNEA/zed` | Original PR head |
| --- | --- | --- |
| GPUI-010 | `feat/macos-anchored-popup` | `619d4b2b3da3040e61c027a394aa5417123e92d0` |
| GPUI-011 | `fix/macos-popup-decorations` | `22df6ff9402b46943d5948e767b4c7ad493d69c3` |

The original creation base for both PRs is `70a74b8725fa39a4aa81eab4479f9055aa0d7078`. The GPUI-010 migration used the later PR base `6872711ff860c18e3d44a0171105273b6717ee15` to calculate its adaptation. Do not substitute that later base for the creation base.

The [fixed archive ledger](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/ALLOY.md) retains original Cupertino source commits, integration mappings, and migration decisions. The [topic check record](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/topic-checks.md) retains the original commands. Those checks describe source topics, not the new standalone S.

## Standalone workspace projection

S contains 26 complete crate directories, `assets/fonts`, and the root licenses. On the current U, the export closure adds `bench_metrics` and `gpui_ios` and no longer reaches `util` or `path`. The 20261130 source audit compared 423 production, resource, and license entries against D. All blob IDs and Git modes matched, including 27 symlinks. No selected file was missing or extra.

The original export inventory contains 436 entries. That inventory also includes the generated root manifest and README, plus four preserved source controls. Keep the original inventory intact. Record standalone root changes separately.

The standalone workspace preserves the source resolver, workspace package values, workspace lints, and 147 inherited dependency definitions. The root configuration has these deliberate changes:

- Limit workspace members to the 26 required crates. Keep `tooling/perf` because `util_macros` requires that crate.
- Keep only the five reachable crates.io patches listed below. Drop each source patch that Cargo reports as unused in this workspace.
- Keep the base development profile, its build override, and the base release profile. Omit Zed package overrides and the custom `dbg` and `release-fast` profiles.
- Keep Rust `1.100.0`, the minimal toolchain profile, rustfmt, and Clippy. Omit editor components and additional compilation targets.
- Keep shared Rust flags, `tokio_unstable`, Windows `windows_slim_errors`, and the upstream `MACOSX_DEPLOYMENT_TARGET = 12.0`.
- Omit Zed command aliases, LiveKit static CRT flags, and the Linux libwebrtc linker setting.
- Keep [rustfmt.toml](rustfmt.toml), [clippy.toml](clippy.toml), [ruff.toml](ruff.toml), and the existing check scripts. The Clippy script has no shear, typo, or protobuf checks.

| Root patch | Resolved version | Fixed Git commit |
| --- | --- | --- |
| `async-process` | `2.5.0` | `0b6d6713570af61806e1e5cb40e0f757cb93fd9d` |
| `async-task` | `4.7.1` | `41fd3359c75e221bd8b187a8ee361aa309c1714c` |
| `calloop` | `0.14.3` | `3759371fee14c40066d64777e2a36b6ffcc22590` |
| `windows-capture` | `1.4.3` | `f0d6c1b6691db75461b732f6d5ff56eed002eeb9` |
| `khronos-egl` | `6.0.0` | `42214b36347b108fd9630ca6254b96dde59e04fe` |

The 20261130 lockfile starts from the preserved source lockfile and is pruned with `cargo update --workspace`. It retains 832 of the source's 1,813 packages. Every retained entry has the same name, version, source, and checksum as the source lockfile, and Cargo added or updated no package. This is dependency pruning, not an identical full dependency graph.

The audited root `Cargo.lock` has SHA-256 `f92455bfff57ac124d37c7763b8c80e7b23d5f8566c8bc8d5a42c32bce8c91ef`. The preserved source lockfile has SHA-256 `cc92f0f922f30b1f0754f6e66d605f0e4d41f8deb1634c2c5e05b4094894f059`.

The evidence directory is [docs/validation/20261003-standalone](docs/validation/20261003-standalone/). The [projection report](docs/validation/20261003-standalone/source-projection-review.md) and [structured comparison](docs/validation/20261003-standalone/source-projection-review.json) bind the source comparison to exact S. The `fixed_git_verification` record reads committed tree and blob objects. The record confirms that S has no parents, that the selected source matches D, and that the audited root configuration matches S.

## Export a fixed standalone commit

Use Python 3.12 or later and Git. Use the exporter version stored in the selected S. Pass a full 40-character commit SHA to `--revision`; do not pass a moving branch or tag name.

```sh
python3 script/gpui_snapshot.py export \
  --repo /path/to/gpui-alloy \
  --revision FULL_S_SHA \
  --snapshot /new/vendor
```

The destination must not exist. Review the generated snapshot before replacing a consumer vendor directory. Keep build output outside the snapshot.

The standalone CLI accepts `--revision` without `--upstream`. The exporter reads committed Git tree and blob objects. Dirty worktree files, Git replacements, and local archive attributes do not change the export.

The exporter includes all required path dependencies, including optional, build, development, and target dependencies. The package-path mapping must match the preserved source export. Complete crate directories, fonts, licenses, and provenance files retain their Git modes and safe relative symlinks.

The generated consumer workspace keeps the resolver, workspace package values, used inherited dependencies, and lints. The standalone root patches, profiles, lockfile, Cargo configuration, and toolchain are not automatically applied to the consumer. The consumer root and lockfile control external dependency resolution. Matching source files do not imply identical builds.

The generated format 2 `ALLOY-SNAPSHOT.json` identifies S, its source record, the exporter digest, package paths, and file inventory. The inventory excludes the outer record itself.

## Verify the consumer

```sh
python3 script/gpui_snapshot.py verify-consumer \
  --repo /path/to/gpui-alloy \
  --revision FULL_S_SHA \
  --snapshot /path/to/consumer/vendor \
  --consumer /path/to/consumer \
  --target aarch64-apple-darwin
```

First, the checker reconstructs the expected export from S. The checker compares every file, mode, symlink target, and export record. Missing, extra, or modified files fail verification.

Next, the checker runs fresh `cargo metadata --format-version 1 --locked --all-features` in the consumer. `--target` selects Cargo's `--filter-platform`; omit the option to inspect all target dependencies. Saved metadata is not accepted as current evidence.

GPUI must be reachable from the consumer workspace. Every reachable exported package name must resolve to one package identity, with no registry or Git source, at its exact canonical vendor manifest path. This strict collision policy also applies to shared names such as `util`, `path`, and `collections`. A target-filtered graph need not reach every exported crate.

The source check detects stale vendor files, mixed GPUI copies, changed files, and wrong dependency paths. The source check does not replace compilation or behavior tests. Run the consumer's formatter, linter, and relevant tests after the source check.

Old format 1 snapshots require the archived exporter and a full source checkout containing U and D. Do not point an old source check at the new standalone Git repository. The old snapshot `gpui-alloy/20261003.1` remains in the archive with tag object `87e974154254c5e92ef3e37a0612ea9e3db0f34f`, which resolves to D.

## Synchronization and release procedure

1. Select a full upstream commit U in the source repository. Record upstream changes that affect retained patches.
2. Compare each patch with U. If U provides the required behavior, stop applying the duplicate patch and run its regression checks. Do not revert equivalent upstream behavior merely because a PR merged.
3. Preserve old topic heads before a rewrite. Update each affected topic on its independent branch, with explicit bases and dependencies.
4. Run relevant topic checks. Record failures and platform limits without weakening assertions.
5. Integrate the selected topics into a new D on `downstream/gpui`. Preserve authorship, patch mappings, licenses, and required per-file modification notices.
6. Run the source integration checks. Preserve a reproducible source export from fixed U and D using the source exporter recorded with that integration.
7. Import the selected crate and resource projection into the standalone repository. Update `ALLOY-SOURCE.json` and the original source export record together.
8. Compare the imported payload directly with D. Record permitted root configuration changes and dependency identities separately.
9. Run the standalone checks below. Create signed S with the reviewed source, configuration, tools, and documents.
10. Export exact S into a new directory. Verify the consumer source paths and run the consumer checks against that export.
11. Commit only the intended consumer import as signed V. Record U, D, S, export digests, commands, and results in the import documentation.
12. After both validation layers pass, create a signed annotated snapshot tag that identifies S. Use a new `gpui-alloy/YYYYMMDD.N` name.
13. Publish only the intended source refs, standalone refs, tag, and consumer ref. Verify remote object IDs, signatures, and repository visibility.
14. Add exact S, V, tag object, logs, and publication results in a later documentation commit on `main`.

If S changes after export or validation, repeat the affected checks and regenerate the export. Do not transfer a passing result to a different commit without evidence that binds the tested tree and configuration.

If the consumer worktree contains unrelated edits, validate clean V separately before creating the release tag. Preserve the unrelated edits and their index state.

For rollback, select a previously validated immutable S and re-import its export in a new consumer commit. Preserve the failed release record. Do not move an old tag or erase published history.

Retire GPUI-001 through GPUI-006 when a new U supplies their required behavior. Submit GPUI-007 and GPUI-008 only after agreement on their platform contracts. Reassess GPUI-009 when Cupertino no longer needs the effect or upstream supplies an equivalent supported capability. Retire GPUI-010 and GPUI-011 only when the new U includes all required local behavior, including the later lifecycle correction.

## Validation commands and limits

Run the existing macOS suite from the standalone root:

```sh
./script/check
```

[script/check](script/check) runs workspace formatting, workspace Clippy, the four GPUI library suites, three native window harnesses, and the popup example. The GPUI-007 through GPUI-009 scene, Metal, and compiled-shader checks left the script with those patches. The native harnesses require a macOS desktop session and Apple Metal.

The library suite uses one test thread. A historical parallel profiler failure remains in the [archive failure log](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/gpui-parallel-failure.txt). Do not describe the default parallel suite as passing.

For Python tool changes, run these commands with Cargo available:

```sh
ruff format --check script/gpui_snapshot.py script/test_gpui_snapshot.py script/gpui_registry.py script/test_gpui_registry.py script/gpui_registry_consumer.py script/test_gpui_registry_consumer.py
ruff check script/gpui_snapshot.py script/test_gpui_snapshot.py script/gpui_registry.py script/test_gpui_registry.py script/gpui_registry_consumer.py script/test_gpui_registry_consumer.py
python3 -B -m unittest discover -s script -p 'test_gpui_*.py' -v
```

The original signed D passed 491 library tests, 5 scene tests, 17 Metal tests, 1 popup example test, 3 compiled-shader tests, and 2 native harnesses. The [signed source log](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/gpui-signed.txt) records those results. The [signed consumer log](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/consumer-signed.txt) records the earlier Cupertino import. Those results are historical evidence, not acceptance of S.

The validated source environment was Rust and Cargo `1.98.1`, `aarch64-apple-darwin`, macOS `26.4`, and Xcode `26.6`. Linux, Windows, and Web source remain in the projection. This migration does not establish compilation or behavior on those platforms.

The downstream rendering effects are limited to supported opaque SDR macOS window content. Inactive Clear requires an Apple GPU, Metal 3.1, and a supported parametric RGB profile through public ColorSync. The WGPU path rejects unsupported materials.

No acceptance claim covers HDR/EDR, active Clear, transparent desktop sampling, mixed-DPI multi-monitor behavior, live cross-display migration, or complete VoiceOver and IME behavior. The hidden-popup regression exercises application deactivation. The external mouse callback uses the same state condition but has no separate synthesized external-application event check.

## 20261003.2 acceptance record

The standalone checks passed for the source and configuration committed in S. `./script/check` completed with exit status 0. The suite passed 517 tests and 2 native harnesses: 491 library tests, 5 scene tests, 17 Metal tests, 1 popup example test, and 3 compiled-shader tests. Workspace formatting and Clippy passed. Ruff and all 4 Python regression tests passed.

The clean consumer checkout at V passed source verification for 18 resolved packages on `aarch64-apple-darwin`. Consumer formatting, Clippy, and all 64 tests passed. The original consumer worktree also completed `devenv test` with exit status 0. The worktree log reports completion without a test count; the clean checkout log provides the 64-test result.

The consumer import preserved unrelated staged work. The non-vendor staged diff retained SHA-256 `866e25b09971ab69601bd8e6bf2a2fc8ce76bf4524a41e82f64c0b22d1e17619`. Existing Cocoa dependency deprecation warnings and the `block` future-incompatibility warning remain in the logs. No new lint suppression was added.

| Record | Fixed value or evidence |
| --- | --- |
| Source U | `4c841aaf1c4fa613e89a5d77096523d0ff593b56`. |
| Source D | `d21987f81a013ec67945892506bcc6aae8a2db0f`; tree `fbb778e445fcd9d4d9bc5d6150fa570f6a743485`. |
| Standalone S | `9d59ea617d75d02e4645eefd22844235431138c8`; tree `329c974731e4f75fa6f45868bbf0fdb1c59976a5`. |
| Snapshot tag | `gpui-alloy/20261003.2`; annotated tag object `ac8aa77ee84b5ff5482ac6302dd58e9ad72ca8bc`, which resolves to S. |
| Consumer V | `3208e4fb8e751b6619e5b25997893618011b2809` in `AprilNEA/gpui-cupertino`. |
| Previous consumer import | `ea9cc093403f45a26f32d0ae415007fef95e3b09`. |
| D → S projection | Passed against fixed Git objects. [Report](docs/validation/20261003-standalone/source-projection-review.md), [JSON](docs/validation/20261003-standalone/source-projection-review.json). |
| Standalone checks | Formatting, Clippy, 517 tests, and 2 native harnesses passed. [Log](docs/validation/20261003-standalone/standalone-check.log). |
| Python checks | Ruff and 4 regression tests passed. [Log](docs/validation/20261003-standalone/python-check.log). |
| Consumer source check | Fixed S and 18 resolved packages verified. [Log](docs/validation/20261003-standalone/consumer-source.log). |
| Clean V checks | Source verification, formatting, Clippy, and 64 tests passed. [Log](docs/validation/20261003-standalone/consumer-clean-check.log). |
| Original consumer worktree | `devenv test` completed with exit status 0. [Log](docs/validation/20261003-standalone/consumer-check.log). |
| Signatures and remote publication | Object IDs, signature results, repository state, and published refs are recorded in [publication.json](docs/validation/20261003-standalone/publication.json). |

The format 2 consumer export contains 26 packages and 438 inventory entries. The outer record excludes itself from that inventory. The export record SHA-256 is `e1cf291d98001e41b5cac87c8d81f832ac533b504a0cf33ca9b32265764ce34b`. The exporter SHA-256 is `9a82458aa24bedaaf9f592f57d2f956e612dfab1dc31265190e7624bebb69d45`.

The source fork now has the eleven topic branches and `downstream/gpui` at the recorded heads. The source fork's existing `main` and two PR branches remain unchanged. The renamed archive has `archived = true`; all original 15 branch heads and 19 annotated tag objects remain unchanged.

The new standalone repository is public. Its initial published `main` identifies S, and its published snapshot tag matches the tag object above. GitHub Actions is disabled. Consumer V is published on `AprilNEA/gpui-cupertino:feat/component-library`. GitHub reports valid signatures for S, V, and the snapshot tag. The source projection audit confirms that no standalone ref reaches U or D. Later documentation commits retain that independent history and do not move the snapshot tag.

The earlier publication evidence remains at the [fixed archive publication record](https://github.com/AprilNEA/gpui-alloy-archive/blob/3ec8404e11262fb038e15b583724e2a35809dfae/alloy-validation/20261003/publication.json). Preserve that record independently of this release.

The standalone checkout is `/Users/Xuan/Developer/AprilNEA/gpui-alloy`. The full-history checkout is `/Users/Xuan/Developer/AprilNEA/gpui-alloy-archive`. All six linked source worktrees retain their commit identities after repair. See the [local layout record](docs/validation/20261003-standalone/local-layout.json).

## GPUI-012 focus forwarding

GPUI-012 forwards `GPUIWindow` and `GPUIPanel` accessibility focus queries to the content view's AccessKit adapter. The internal `GPUIView` remains the native first responder. This change uses the existing AccessKit helper and adds no public API or dependency.

| Record | Value |
| --- | --- |
| Source branch | `AprilNEA/zed:fix/gpui-accessibility-focus-forwarding`, local only. |
| Base U | `4c841aaf1c4fa613e89a5d77096523d0ff593b56`. |
| Signed topic | `c13304e585f6442da5b22cf45198c16fa6aa2185`; trailer `GPUI-Patch: GPUI-012`. |
| Dependencies | None. |
| Signed integration D | `f7ecd66e516734656bf72e2b6f876ec6d977c633`. |
| Previous D | `d21987f81a013ec67945892506bcc6aae8a2db0f`. |
| Signed standalone S | `1a77576c8ef715f2ceaece8af18017cb360434c9`; tree `a4fb97f52dc3adfe339a831e3cbeb54c72fc1b5d`. |
| Signed consumer V | `dbc4f20bb1ccc851b1be48cbb2e0ff74415360c8` in `AprilNEA/gpui-cupertino`. |
| Local snapshot tag | `gpui-alloy/20261004.1`; signed annotated tag object `4828bdf0bc29923eca37962ebeecd4c94301e78e`, which resolves to S. Not published. |
| Source export digest | `a8b922e9b2c5d0e6f2d61f0eb24f9a09f40df55bbd16105940751d4795eb4a23`. |
| Consumer export digest | `cd26e4f2f16dc9ed9e01e8dbb195407aa6c75f7dcbf2a784f7772cb357f2401c`; format 2, 26 packages and 439 inventory entries. |
| Upstream PR | Not submitted. |
| Retirement condition | Retire the patch when a new U supplies equivalent window and panel forwarding and passes the same lifecycle regression. |

The original native regression fails when the window returns its own accessibility object instead of the focused input. The same assertion passes with the forwarding helper. The regression also checks adapter installation and removal, no focused control, and an unfocused host. Both native window classes stay hidden and non-key.

Source integration checks passed: formatting, strict Clippy, 424 GPUI library tests, 23 macOS library tests, and three explicit native harnesses. The native harnesses are `accessibility_focus`, `native_popup`, and `popup_decorations`. The standalone check script now includes the new explicit target because `test = false` excludes the harness from default test selection.

The first integration native run used a stale build-script executable from the U checkout's shared target cache. The generated shader omitted the continuous corner functions. Standard `cargo clean -p gpui_apple --release` rebuilt the script and shader; the unchanged checks then passed. No shader source, assertion, feature, or system setting changed. The failed run remains in [the initial native log](docs/validation/20261003-focus/integration-initial-native-failure.log.gz). Rebuilt results are recorded in [the library log](docs/validation/20261003-focus/integration-lib.log.gz) and [the native log](docs/validation/20261003-focus/integration-native.log.gz).

The projection audit compares 431 payload entries against D: 404 ordinary files and 27 symbolic links. Path sets, bytes, modes, link targets, source controls, and provenance match. The standalone root build configuration and lockfile remain unchanged. The [staged audit](docs/validation/20261003-focus/source-projection-staged.json) preceded the S commit. The [fixed-S audit](docs/validation/20261003-focus/source-projection-fixed.json) repeats the exact comparisons and confirms that S has neither U nor D in its ancestor history.

The standalone `./script/check` passed with exit status 0: formatting, strict Clippy, 517 tests, and three native harnesses. The decompressed [standalone log](docs/validation/20261003-focus/standalone-check.log.gz) has SHA-256 `5f3ab9038f4e27357f61ac7fd45cdb5bf8417966b4563380331c404487f80ad3`. The standalone run did not reproduce the integration run's startup delays.

Consumer acceptance passed on 2026-10-04. The [source check](docs/validation/20261003-focus/consumer-source.log.gz) verified exact S and 18 resolved packages with all consumer features, `--locked`, and target `aarch64-apple-darwin`. Consumer [`devenv test`](docs/validation/20261003-focus/consumer-check.log.gz) and the [`components` example build](docs/validation/20261003-focus/consumer-build.log.gz) both completed with exit status 0.

CUA inspected the running native application's `focusedUIElement` through the following sequence. Each row links the accessibility text and screenshot from the same observation.

| Interaction | Observed result | Evidence |
| --- | --- | --- |
| Focus the main input. | `Display name` is the focused text field. | [Text](docs/validation/20261003-focus/focus-fixed-input.txt), [image](docs/validation/20261003-focus/focus-fixed-input.png). |
| Open the Popover. | `Profile note` is the focused text field. | [Text](docs/validation/20261003-focus/focus-fixed-open.txt), [image](docs/validation/20261003-focus/focus-fixed-open.png). |
| Enter `Native focus` and press Escape. | The Popover closes and focus returns to the `Edit note…` trigger. | [Text](docs/validation/20261003-focus/focus-fixed-escape.txt), [image](docs/validation/20261003-focus/focus-fixed-escape.png). |
| Reopen the Popover. | `Profile note` receives focus and retains `Native focus`. | [Text](docs/validation/20261003-focus/focus-fixed-reopen.txt), [image](docs/validation/20261003-focus/focus-fixed-reopen.png). |
| Press Tab. | Focus moves to `Done`. | [Text](docs/validation/20261003-focus/focus-fixed-tab.txt), [image](docs/validation/20261003-focus/focus-fixed-tab.png). |
| Activate `Done`. | The Popover closes and focus returns to the `Edit note…` trigger. | [Text](docs/validation/20261003-focus/focus-fixed-done.txt), [image](docs/validation/20261003-focus/focus-fixed-done.png). |

The [binary digest](docs/validation/20261003-focus/focus-fixed-binary.sha256) identifies the inspected `components` executable. The example exited after acceptance. Complete VoiceOver behavior, Chinese IME, host focus immediately after a cold launch, and frame budget acceptance remain unverified.

The topic, D, S, V, and local snapshot tag contain embedded SSH signatures. The user waived local trust verification for this work. No new source, standalone, or consumer ref has been pushed. The local tag does not change the published `gpui-alloy/20261003.2` release or its dependency revision.

## 20261130 sync record

| Record | Value |
| --- | --- |
| U | `a733bee2450c64be92a98624aab0211795ceb3ab`, Zed `main` on 2026-11-30. |
| Previous D | `f7ecd66e516734656bf72e2b6f876ec6d977c633`; previous published `downstream/gpui` head `d21987f81a013ec67945892506bcc6aae8a2db0f`. |
| D | `586ca1f1bcfba933096515a63a8b408a4e392468` on `chore/gpui-sync-20261130`, local only. |
| D construction | Topics cherry-picked with `-x` onto U, a regenerated notice commit for the 24 modified crate files, and a `-s ours` merge of the published `downstream/gpui`. The merge keeps the previous integration reachable so `downstream/gpui` can fast-forward; its tree equals the first parent. |
| Source export digest | `7e9a8c92d81a0a9961a9ec40f0595ab66fc66c4bca6e29a30a04ece789b44d83`. |
| Projection audit | 423 payload entries, including 27 symlinks, match D by path, Git mode, and blob ID. |
| Snapshot tag | None. Create `gpui-alloy/20261130.N` after a consumer accepts an export of S. |

### Topic adaptations

- GPUI-005: removed the manual `IntoElement` implementation for `Inert`. Upstream added a blanket implementation for every `Element`.
- GPUI-006: kept upstream's per-frame layout cache invalidation beside the focus generation capture, and renamed the test's `ScrollWheelEvent` to `ScrollEvent`.
- GPUI-002: moved the regression test beside upstream's new input-preference tests. Upstream added an `input_preference` argument to `finish_dispatch_key_event`; intercepted keys still return before it.
- GPUI-010: rewrote the window integration for upstream's objc2 migration. Window state is now `Rc`, so the popup holds `rc::Weak` references; popup ivars use `ClassBuilder` and are read through `AnyObject`. The native harness now waits up to four executor turns for the parent's native close, which upstream runs on a later turn than window removal. The leak assertion is unchanged.
- GPUI-011: switched to objc2's `NSWindowStyleMask::Borderless` and `setHasShadow:` message.
- GPUI-013: new. The topic cherry-picks [PR #62832](https://github.com/zed-industries/zed/pull/62832) head `522b0e2ac290da1f6e101f09eae3bb6958940b15` with authorship preserved, onto U. A follow-up commit shapes the primary span at the loaded instance's weight: the PR rasterizes the requested weight but still shapes at the face's default weight, so bold variable text was drawn at regular advances. The added layout test expects 64.0px at wght 100 and 89.6px at wght 900 for `AAAA` from the test font's documented advances, and failed with 71.68px for both before the follow-up. With Inter's variable font at 32px, `Hamburgefonstiv` measures 260.19px at 400 and 272.41px at 700, and the bold `H` rasterizes with 54% more ink. Retire GPUI-013 when U contains equivalent behavior, including layout at the requested weight.
- GPUI-012: the source topic was recreated in `AprilNEA/zed`, because the previous topic never left the local source repository. The `CStr` class name is converted to `&str` for AccessKit, and the harness sets the new `use_display_p3` field.

### Validation

Environment: macOS 27.2 (`arm64`), Xcode 27.3, Rust and Cargo 1.100.0; see [environment.txt](docs/validation/20261130-sync/environment.txt) and [the standalone run environment](docs/validation/20261130-sync/environment-standalone.txt). Linux checks ran in an x86-64 Linux orb with the same toolchain.

| Layer | Result | Evidence |
| --- | --- | --- |
| D on Linux | On final D: GPUI, WGPU, and Linux Clippy with `-D warnings` passed; 50 `gpui_wgpu` and 527 `gpui` library tests passed, the latter with one test thread. | [log](docs/validation/20261130-sync/integration-linux.log.gz) |
| D on macOS | GPUI, Apple, and macOS Clippy passed; 650 library tests passed on D `da2b109d23`. On D `93978b6f37`, which differs from final D only by GPUI-013 in `gpui_wgpu` and its notices, `gpui_macos` Clippy, 29 library tests, the `native_popup`, `popup_decorations`, and `accessibility_focus` harnesses, and the popup example passed. Without the GPUI-012 forwarding call, the `accessibility_focus` harness fails on the new U. | [library log](docs/validation/20261130-sync/integration-macos-lib.log.gz), [native log](docs/validation/20261130-sync/integration-macos-native.log.gz) |
| S, `./script/check` | Formatting and strict Clippy passed. The release library suite failed one test, `bounds_tree::tests::test_scaled_pixels_edge_values`. | [log](docs/validation/20261130-sync/standalone-check.log.gz) |
| U, that test | The same test fails on unpatched U in release mode on macOS arm64 and passes in debug. Upstream added it in [#67443](https://github.com/zed-industries/zed/pull/67443); no newer upstream commit changes it. | [log](docs/validation/20261130-sync/upstream-bounds-tree-release.log.gz) |
| S, remaining steps | With only that test skipped, 694 release library tests, including 47 `gpui_wgpu` tests,, all three native harnesses, and the popup example passed. This diagnostic does not change `script/check`. | [log](docs/validation/20261130-sync/standalone-check-skip-upstream-bounds-tree.log.gz) |

The S check therefore does not exit with status 0. Accept S with this recorded upstream failure, or wait for an upstream fix. Do not weaken or skip the test in `script/check`.

### Not done

- No consumer has imported this S. Cupertino stays on the previous snapshot because it needs GPUI-007 through GPUI-009.
- The registry projector and its release inputs target the 0.1.x package family. The next registry release must update them for the new package set. Dropping the GPUI-007 through GPUI-009 public APIs requires version `0.2.0` under the version policy.

### Publication

On 2026-11-30, signed annotated archive tags for the previous topic heads were pushed to `AprilNEA/zed` before any branch moved. Remote tag object IDs matched the local tags, and each tag resolves to the recorded previous head.

| Archive tag | Previous head |
| --- | --- |
| `archive/gpui-001/20261130-1` | `9710df14519e1fedee1bdd8d16d57e712bcfb23c` |
| `archive/gpui-002/20261130-1` | `98c107d7bcc00df80a64ca68385aaf332943a99a` |
| `archive/gpui-003/20261130-1` | `0f31f3c56aa6cad679d2de3c36ec838d09610ea9` |
| `archive/gpui-004/20261130-1` | `a1ab296fcd88f01900cc616d2b934564c95bf8c3` |
| `archive/gpui-005/20261130-1` | `d09c26a6bf798eccc23e277450e1e8614f088a50` |
| `archive/gpui-006/20261130-1` | `445e4f9af7b6da4b3dcd52db4e0374a7a8a9942d` |
| `archive/gpui-010/20261130-1` | `459b3648bf99f6cc5cd149a6d3e695bb476f3fec` |
| `archive/gpui-011/20261130-1` | `02c9bcf88b50768302b3ba95ca1cc8f52d345576` |

One atomic push then moved the eight topic branches to the heads in the patch ledger, each with an explicit `--force-with-lease` on its previous head. The same push fast-forwarded `downstream/gpui` from `d21987f81a013ec67945892506bcc6aae8a2db0f` to D, and created `fix/gpui-accessibility-focus-forwarding`, `local/gpui-013-variable-font-weight`, and `chore/gpui-sync-20261130`. `chore/sync-20261130` in this repository carries S `9ca63224fd16565789a518f8fd53ff49b9eb8f9e` and the record commit `8c2588526f`. A fresh `git ls-remote` matched every pushed ref.

The publication did not change `main`, `feat/release-0.1.1`, any existing tag, the GPUI-007 through GPUI-009 topics, or the original PR branches. The original GPUI-011 PR branch `fix/macos-popup-decorations` now points at `daf4b7d7bd`, not the `22df6ff9402b46943d5948e767b4c7ad493d69c3` recorded on 2026-10-03; it was updated outside this sync. Recheck PR #64430 before updating it.
