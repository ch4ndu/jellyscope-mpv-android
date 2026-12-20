# Prepare and publish the native bundle

Prepared version: `0.42.0-jellyscope.1`
Proposed tag: `v0.42.0-jellyscope.1`
Proposed title: `mpv 0.42.0 - JellyScope native bundle 1`

All 0.41.0 releases stay immutable. The local candidate updates mpv, libplacebo
and FFmpeg. Build, source binding, device checks and publication are separate.
These instructions authorize no Git or publication action.

## Assets and source binding

Prepare new ignored paths; never overwrite an existing asset:

```text
dist/releases/v0.42.0-jellyscope.1/
  libmpv-native-0.42.0-jellyscope.1.aar
  libmpv-native-0.42.0-jellyscope.1-sources.tar.gz
  libmpv-native-0.42.0-jellyscope.1-notices.zip
  RELEASE-NOTES.md
```

Build and package using [BUILD.md](docs/BUILD.md). The AAR replaces 24 entries;
verify the 26 retained provider entries and imports against that retained graph.
Describe common AudioTrack/SPDIF changes and ARM32-only ImageReader/crop patches
in release notes, with actual build/device evidence and remaining limits.

Inspect the prior 0.41.0-jellyscope.3 source inventory and links before
reusing unchanged component and toolchain materials. Replace the upstream mpv,
FFmpeg and libplacebo archives, including libplacebo submodules, from the
recorded commits. Update the source index, original notices and build records.
Preserve a second set for the unchanged provider x86 libraries. Include mpv
0.41.0, FFmpeg 8.1, libplacebo 7.360.1, its submodules and original notices.
Map both sets in the source index and verify against the provider recipe.
Exclude previous build outputs and stale qualification claims.

After an explicitly authorized native source commit, replace staged `repository/`
with that exact committed tree:

```bash
mkdir <empty-repository-dir>
git archive <actual-commit> | tar -x -C <empty-repository-dir>
```

For each ABI, copy the same fresh build's `mpv-modified-source.tar.gz` unchanged
into `builds/<abi>/`, together with crossfile, Meson options, applied series,
FFmpeg config/components/muxer-list and source-revision records. Compare every
hash recorded in the AAR's per-ABI `bundle.json` to those source-offer files.
Do not recreate the per-ABI mpv archives or use historical candidate outputs.
The committed repository supplies the exact modified FFmpeg recipe and pins.

Check staged inventory, paths/links, notices, privacy, source coverage and
repository/tree identity before sealing. Only the outer archive is manually
created:

```bash
tar -czf <new-sources.tar.gz> -C <staging-parent> <source-root>
tar -tzf <new-sources.tar.gz>
```

Assemble a fresh notice root from license texts and complete original
component/provider notices, for this candidate. From its parent:

```bash
zip -r <absolute-new-notices.zip> <notice-root>
unzip -Z1 <absolute-new-notices.zip>
```

Compare inventories to the component/source record. Missing source, unsafe
members, mismatched hashes or incomplete notices block the asset gate.
Automatic GitHub repository archives omit ignored source materials and do not
replace the attached source offer. Keep outer asset hashes in ignored evidence,
not tracked records. Exclude logs, APKs, credentials, private paths, caches and
generated binaries from source/notice delivery.

## Action checkpoints

1. Finish fresh native/static/package checks, integrated review and Shield/TiVo
   qualification before publication. For the v0.42.0-jellyscope.1 pre-release
   only, the owner waived physical checks until after publication. Lead the
   release notes with that gap. Keep device checks mandatory for promotion
   and subsequent versions. Verify public resolution after publication.
2. Present the exact reviewed diff/tree and proposed commit/tag for explicit
   local Git authorization. Commit source, refresh source/AAR/notice assets and
   app metadata against the real commit, then verify bindings. Create the tag
   last. Any tracked native edit after committing requires a new commit and
   refreshed repository snapshot/assets before tagging. Never put a commit's
   own hash into that commit's tracked records.
3. Present the actual commit/tag, three complete asset inventories, release
   notes and qualification for separate push/publication authorization. Push
   that commit/tag and create its immutable pre-release only when authorized.
   Leave the stable/latest designation off; never replace published assets or tags.
4. Confirm anonymous AAR/source/notice access and ordinary app resolution of
   `0.42.0-jellyscope.1` without local init overrides. Verify ordinary stripped APK/native
   identity, the final app matrix, and bounded original-asset device smoke.
   Publication alone does not prove ordinary clone/release behavior.

The app adoption updates native pin/source/notice metadata together, preserving
its JNI bridge and ABI/API policy. [DISTRIBUTION.md](docs/DISTRIBUTION.md) owns
consumer wiring. No app version bump, release or Git action follows from native
preparation. Reconcile partial/ambiguous remote actions before retrying.
