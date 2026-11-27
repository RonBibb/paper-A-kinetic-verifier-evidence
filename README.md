# Paper A: kinetic-verifier qualification evidence

Historical positive-run records, nine rejection controls, source/input freezes and recovery/provenance receipts for the portable exact-Fraction saved-cell verifier. This is an evidence archive, not a standalone execution bundle.

## Provenance

Extracted byte-for-byte from public Paper A pipeline commit `389325c97e63b1497cd6a96278dbf79d7de44b3b`, path `data/processed/kinetic-verifier`. SOURCE_MANIFEST.json contains the Linux-computed pre-move hashes and sizes of all 124 original files. No recorded claims, failures, platform disclosures or source/input bindings were rewritten.

The original 27 October 2026 qualification ran on the recorded macOS/Python platform. The relocation integrity check on Linux is not a Linux scientific recertification. Read `kinetic-verifier/20261027_portable_v1/QUALIFICATION_REPORT.md` and `QUALIFICATION_PLATFORM.json` for the actual scope.

## Reproduction dependencies

Use the public pipeline https://github.com/RonBibb/persistence-of-a-certified-scalar-instability-under-dynamical-interface-matter-pipeline and its `docs/kinetic-verifier/README.md`. The exporter and launcher remain under pipeline/src; the underlying execution closure remains in `data/raw/neutral-certificates/kinetic/`. This archive alone cannot regenerate the numerical results.

The guide specifies Python 3.10+, standard library, and a POSIX platform with SIGALRM; its frozen bundle manifest and recorded input identities must be honored. Run new computations on Linux in new output directories without overwriting these historical receipts. Original relative and absolute provenance references are retained as recorded; use the pipeline guide for current navigation.

## Integration

The pipeline pins this repository at `datasets/kinetic-verifier-evidence`. Initialize with:

```sh
git submodule update --init datasets/kinetic-verifier-evidence
```

The former `data/processed/kinetic-verifier` path is a relative compatibility symlink. Published Git history is unchanged. Migration verifies identities, not a new scientific result.
