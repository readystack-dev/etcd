# etcd v3.7.4 — ReadyStack release `v3.7.4-CE-ubuntu24.04-r5`

Generated 2026-12-24 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/etcd:v3.7.4-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:3c5ea4288f33fcf5bb0f1ec03d4efb4810f73587c64b47aaeb02713ab0a56c78` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:2b5dde37de81aeb6d814331617fd0c3f76bd8a5efcf084b62ecc15f2e74cf80c` [`TARGET_DIGEST.txt`].
- **Upstream:** etcd v3.7.4 built from source at `v3.7.4` of https://github.com/etcd-io/etcd — upstream notes: https://github.com/etcd-io/etcd/releases/tag/v3.7.4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `etcd`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.7.4-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v3.7.4); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` raised from upstream's `v0.62.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `go.opentelemetry.io/otel` at least `v1.43.0`: not raised, upstream already pins `v1.45.0` (shipped: `v1.45.0`)
  - `go.opentelemetry.io/otel/sdk` at least `v1.43.0`: not raised, upstream already pins `v1.45.0` (shipped: `v1.45.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.83.2` (shipped: `v1.83.2`)
- etcd v3.7.4 is unchanged from the release this supersedes (v3.7.4-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.13 to 2.39-0ubuntu8.14 (CVE-2026-146837, UBUNTU-CVE-2026-146837, UBUNTU-CVE-2026-146838, UBUNTU-CVE-2026-148716, ...). Settings, ports and data volumes are those of v3.7.4-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-24)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `etcd` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/etcd:v3.7.4-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Client traffic on port 2379 is plain HTTP without TLS: passwords and data cross the network in clear text. Keep the port on a private network, or configure TLS with --cert-file/--key-file and https:// URLs.
- **Before exposing this service:** /metrics on port 2379 answers without credentials, and --listen-metrics-urls does not change that (it adds a second address that also serves /metrics); /livez, /readyz, /debug/vars (etcd's full command line, raft status and memory statistics) and `etcdctl auth status` need no credentials either. Keep port 2379 on a private network if that matters to you.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:2b5dde37de81aeb6d814331617fd0c3f76bd8a5efcf084b62ecc15f2e74cf80c`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /health` (200), `GET /version` (200), `GET /metrics` (200); the suite checks nothing else.

## Known issues

- **medium** (upstream): etcd serves /metrics on the client port without authentication, and --listen-metrics-urls does not move it off that port (https://github.com/etcd-io/etcd/issues/20580) [`RSD-etcd-f6d9ae99a2`] (carried from `v3.7.2-CE-ubuntu24.04-r1`, recorded there as `RSD-etcd-a36504ed8d`)

## Defects fixed

- 6 problems found before release and fixed before it shipped (6 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/etcd:v3.7.4-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

