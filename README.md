# certanix-schemas

**This repository is the canonical host for `https://schema.certanix.eu/`.** GitHub Pages serves this tree from
`main` at the repository root, so a file at `v2/evidence-context.jsonld` here *is* the URL
`https://schema.certanix.eu/v2/evidence-context.jsonld`. The content is **generated**, never hand-written:
`tools/build_schemas_repo.py` in `certanix-beta` emits it from the platform's own models.

## One schema per signed type, at schema 2.0

From release 1.0, every Certanix signed type has one schema, at `v2/<type>-2.0.schema.json`:
the evidence pack, the Liability Defence File, the delta report and the delta refusal, the
EU Control and Origin Attestation, the bill-of-materials record, the supplier submission
record and the self-evidence record. A document at 2.0 is signed with SLH-DSA (FIPS 205),
names the key it is signed with inside its signed bytes (`signing_key`: the algorithm, the
NIST OID and the SHA-256 of the key's SubjectPublicKeyInfo), and carries the raw signature
in `signature.value`. Three companion schemas that packs bind by sha256 are served at v2
with their content unchanged: `audio-replay-trace-1.0`, `embodied-trace-1.0` and
`parameter-coverage-map-1.0`.

A pack at 2.0 names `https://schema.certanix.eu/v2/evidence-context.jsonld` as its JSON-LD context. That context keeps
every term of the earlier context with the same meaning, and adds the terms of 2.0.
The term identifiers keep the v1 namespace (`https://schema.certanix.eu/v1/evidence#`) as names, and nothing fetches them.

## Where the earlier schemas are

Until release 1.0 this site served the `v1/` tree, and this README said those files would
stay served. At release 1.0 the `v1/` tree and the notes on it left the site. Every byte
of them remains in this repository: at the tag `v1-published-2026-09-07`, at the tag
`v1-archive` (the tree as it stood on the day it left), and in the digests of
[CHANGELOG.md](CHANGELOG.md), which keeps every earlier entry unchanged. Earlier Certanix
demonstrations were signed with ECDSA P-256 against those schemas; certanix-verify releases
before 1.0.0 verify them and remain on PyPI.

The device-manifest schemas in `manifest/v1/` stay served: a device manifest is not a
signed type but the description of a vehicle that its maker writes and
`certanix-manifest validate` checks, so it carries no signature and the change of
signature at release 1.0 does not touch it.

## Offline verification does not fetch anything from here

**A Certanix document verifies locally, with no network, and this repository is not on the
trust path.** The `@context` URI inside a pack is a vocabulary for JSON-LD readers; no
verifier dereferences it when a signature is checked. A dead or unreachable link here means
a vocabulary could not be fetched, not that a signature failed.

## Published paths are write-once

Once a file is published at a path in `v2/`, its bytes never change. A correction is a new
path, never a new digest at an old one. The one exception is `v2/evidence-context.jsonld`, which is
additive only: terms may be added, never removed and never redefined.

## What is served

| File | URL | sha256 |
|---|---|---|
| `manifest/v1/device-manifest-1.1.schema.json` | https://schema.certanix.eu/manifest/v1/device-manifest-1.1.schema.json | `c198fd743c6368bb...` |
| `manifest/v1/device-manifest.schema.json` | https://schema.certanix.eu/manifest/v1/device-manifest.schema.json | `93ffd1da02a9d917...` |
| `references/ai-act-annex-iv.md` | https://schema.certanix.eu/references/ai-act-annex-iv.md | `a3a25ca9cb160071...` |
| `references/regulation-clauses.html` | https://schema.certanix.eu/references/regulation-clauses.html | `3ba62f7c6cb812ee...` |
| `references/regulation-clauses.md` | https://schema.certanix.eu/references/regulation-clauses.md | `c1e12037753c158a...` |
| `v2/attestation-2.0.schema.json` | https://schema.certanix.eu/v2/attestation-2.0.schema.json | `904d7d736e7c1fd0...` |
| `v2/audio-replay-trace-1.0.schema.json` | https://schema.certanix.eu/v2/audio-replay-trace-1.0.schema.json | `03474a492545a51b...` |
| `v2/bom-record-2.0.schema.json` | https://schema.certanix.eu/v2/bom-record-2.0.schema.json | `817718b2ba18f759...` |
| `v2/delta-refusal-2.0.schema.json` | https://schema.certanix.eu/v2/delta-refusal-2.0.schema.json | `8be4c86dd5233b80...` |
| `v2/delta-report-2.0.schema.json` | https://schema.certanix.eu/v2/delta-report-2.0.schema.json | `0a63bd1f5b231e27...` |
| `v2/embodied-trace-1.0.schema.json` | https://schema.certanix.eu/v2/embodied-trace-1.0.schema.json | `12257bed016b06be...` |
| `v2/evidence-context.jsonld` | https://schema.certanix.eu/v2/evidence-context.jsonld | `08546f30f42a869e...` |
| `v2/ldf-2.0.schema.json` | https://schema.certanix.eu/v2/ldf-2.0.schema.json | `494d135cd46956e2...` |
| `v2/pack-2.0.schema.json` | https://schema.certanix.eu/v2/pack-2.0.schema.json | `adaa9cccd58e0bc6...` |
| `v2/parameter-coverage-map-1.0.schema.json` | https://schema.certanix.eu/v2/parameter-coverage-map-1.0.schema.json | `b88945a2442488d3...` |
| `v2/self-evidence-2.0.schema.json` | https://schema.certanix.eu/v2/self-evidence-2.0.schema.json | `1d8ea0231e006d5f...` |
| `v2/submission-record-2.0.schema.json` | https://schema.certanix.eu/v2/submission-record-2.0.schema.json | `ba5685a934dc0050...` |

`CNAME` makes the site answer on `schema.certanix.eu`, the host named inside signed bytes.
`.nojekyll` makes GitHub Pages serve the tree as it is.

---
Structural validity only: a document that satisfies a schema here is well-shaped, not
signed, not verified, and not gate-admitted.
