# Companion validation

## Fresh GKE walkthrough: December 7, 2026

The complete Learning Path request passed on a newly provisioned GKE Arm cluster, using runtime source commit [`65b24eda61d6d6c1e04ef78cd2c46bc7a0609b32`](https://github.com/ranimandepudi/axion-agent-studio/tree/65b24eda61d6d6c1e04ef78cd2c46bc7a0609b32). No application code changes or test-fixture substitutions were needed. This document is a later documentation-only record; the image builds and runtime tests used that exact source commit.

### Environment and provenance

| Component | Observed configuration |
| --- | --- |
| Cluster | GKE Standard `1.36.4-gke.2377003`, Dataplane V2, Workload Identity Federation |
| Nodes | Linux `arm64`, Container-Optimized OS, kernel `6.12.110+`, containerd `2.2.7` |
| Capacity | One regular C4A 2-vCPU system node, one C4A 16-vCPU gVisor worker node, one regular N4A 2-vCPU manager node, one N4A 8-vCPU gVisor validator node; 100 GiB Hyperdisk Balanced boot disks |
| Agent Sandbox | Official v1.0.9 controller and `agents.x-k8s.io/v1beta1` CRD; controller on the regular Arm system node |
| Hosted planning | `gemini-3.8-flash`, Vertex AI `global`; actual in-cluster request using the manager's workload identity |
| Local inference | `gemma-4-E4B-it-Q4_0`, llama.cpp b11580 / `4413a1924`, Linux aarch64; four threads, 8192 context, one slot, zero GPU layers |
| Application runtime | Python `3.12.16`; dependency versions and resolved container image IDs retained with the test evidence |

The controller image was pinned to `registry.k8s.io/agent-sandbox/agent-sandbox-controller@sha256:ef1a1a3076afc996e711c44b388fbb7ffb7cd6858953d7e685166b299d77bd38`. Its official release Deployment needed the Arm architecture selector/toleration and the dedicated system-pool selector on this all-Arm cluster.

Model bytes matched the exact size, revision and SHA-256 in `MODEL_SOURCES.md`. The three images were rebuilt and uploaded to a temporary private registry. Their manifests and configuration blobs verified `linux/arm64`, and actual Pods ran the pinned images:

| Image | Recorded manifest digest |
| --- | --- |
| Worker | `sha256:f173243738f684e3049bc2929977d38f8423858e83e34a7537ae729f1edaa885` |
| Studio | `sha256:2572261224714adbc1971489582d44700943ae6ac0dbfc07baa45dc7ed701899` |
| Model storage | `sha256:933d40c6353693f2c5619f3e78ef5488f98c0caa65f0344f24a81ee8af7105d8` |

These digests identify test outputs, not public image download locations. Learners build images in their own registry. The build used the documented Dockerfiles, model downloader/staging helper and Buildx `linux/arm64` build/push commands on Google Cloud Build (Docker 20.10.24, Buildx v0.23.0). Local Docker Desktop execution was blocked by the workstation's organization sign-in policy, so local daemon setup and registry authentication were not retested. No policy was bypassed. Transitive Python dependencies can still resolve differently on later builds.

### Results

| Check | Recorded result |
| --- | --- |
| Fresh source and model | Exact detached source commit; model size and SHA-256 passed |
| GKE deployment | Server-side dry-run passed; manager rollout and all four Sandboxes/five Pods Ready; zero container restarts in the captured runtime audit |
| Real workflow | Hosted planning, parallel backend/frontend Gemma generation, then QA generation, independent validation and accepted preview all passed |
| Exact Learning Path request | 15% discount at original subtotal $80; free shipping at original subtotal $120; otherwise $7.99 for nonempty carts; integer cents with discount rounded down |
| Acceptance | All 14 result groups passed: 12 monetary cases, checkout integration contract and supplemental QA group; the QA group executed two generated tests |
| Independent API evidence | 66 verifier assertions passed, including HTTP/polling checks, policy, artifacts, worker ordering and before/after quotes; these are not 66 separate business-rule tests |
| Interactive browser | Mixed products, two/three/four totes, empty cart and reset all displayed correct original subtotal, savings, promotion status, delivery and total after quantity changes |
| Placement and measurements | All three workers shared the C4A node; manager and validator used their separate N4A nodes; 116 telemetry records (29 collection rows per role, six distinct CPU timestamps per role) retained with source/timestamps |
| Isolated validator probes | Three equivalent Linux runtime cases passed: accepted code/tests, excessive-output rejection and stopping nonterminating code; not a rerun of the original pytest suite |
| Worker boundary probes | UID 10001, no mounted Kubernetes token, root-path write denied; bounded metadata/public HTTPS connection probes timed out; Pod specs independently confirmed read-only root filesystems and gVisor |
| Workstation checks | Python 3.12.13: 411 passed, three Linux-only skips, 15 subtests passed; Node.js 22.23.5: syntax check and 76 tests passed |
| Cleanup | Passed: run evidence exported; dedicated namespace and observer permissions removed; temporary cluster, four nodes, disks, network, image repository and build bucket removed; existing demo resources and shared permissions preserved |

The browser's $121.00 mixed basket changed from $128.99 to $102.85, including $18.15 savings and free shipping. Two totes totaled $71.99; three totaled $89.59; four totaled $108.80; an empty basket remained zero. Monetary acceptance cases also checked one cent below, exactly at and one cent above both thresholds, multiple items/quantities and rounding.

The live run took 147.89 seconds in this environment. This is one observed run, not a performance comparison, latency guarantee or reliability study. CPU percentages use declared Pod limits (6.5 cores per worker, 1 core for the manager), not VM capacities. Collection rows can repeat an underlying measurement; missing measurements must not be treated as zero. Validator and remote Gemini CPU are outside this sampled series. Isolation observations are bounded checks, not an exhaustive security audit. The prepared-shop workflow remains a teaching sample, not a general-purpose production coding service. Team/maintainer review and publication approval remain separate.

Cleanup followed explicit authorization and verified resource identities before deletion. The temporary management-connection timeout resolved before the application cleanup; all deletion and post-cleanup checks passed. The bucket's existing seven-day soft-delete retention was preserved. Retained storage and ordinary build/log records may remain billable until expiration; this does not assert zero remaining cloud charges.

Private deployment details, credentials, raw cloud inventories and generated run artifacts are excluded from this repository. The source and model/dependency licenses remain unchanged.

## Historical local validation: November 9, 2026

The checks below predate the fresh GKE walkthrough. They cover local Linux Arm64 containers and application contracts, not the December cloud run.

| Check | Environment | Recorded result |
| --- | --- | --- |
| Application, worker, validator, helper, and manifest tests | Local Linux `aarch64` container, Python 3.12.16 | 414 passed; 15 subtests passed; one deprecation warning |
| Same Python suite on the workstation | macOS Arm64, Python 3.12.13 | 411 passed; three Linux-only validator tests skipped; 15 subtests passed; one deprecation warning |
| Frontend tests | Local Linux container, Node.js 22 | 76 passed; no failures or skips |
| Worker image build | Docker Buildx, `linux/arm64` | Passed; local image loaded |
| Studio image build | Docker Buildx, `linux/arm64` | Passed; local image loaded |
| Worker and studio Python/application imports | Local Linux `aarch64` containers, Python 3.12.16 | Passed; resolved dependency versions recorded |
| Portable configuration, both manifest phases, digest requirements, model-byte rejection, and telemetry address handling | Included in the Python suites | Passed with synthetic project/network fixtures |
| Model-storage image, registry upload, live model inference, GKE admission/deployment, checkout interaction, telemetry, and cloud cleanup | Fresh tutorial environment | Not run |

The Linux and macOS suites overlap; do not add their totals as unique tests. Unit tests use controlled fixtures and HTTP doubles. The warning concerns the existing Starlette/HTTPX test-client interface and did not fail the suite. The Linux tests ran locally in Docker, not on Google Axion or under GKE gVisor.

The builds resolved the Python base to `python:3.12-slim-bookworm@sha256:935c3c5b12357a7e10caa9c1e6ca5692344d97cf229832ef584be2cec9fc03df`. Both Dockerfiles pin that same digest, and both were rebuilt after pinning. The final local build outputs are:

| Image | Image index digest |
| --- | --- |
| Worker | `sha256:c975f50b6f81b7ef67050dcc026e21d5ef296497cf8a8f1666d7987050f03936` |
| Studio | `sha256:58c04c005793d3e22718a72c76e1ed8ab282759e069ef8cd7b871ab35ab301d8` |

These local image names/digests are validation records, not public image download locations. Build your own images, inspect their architecture, and pin the resulting registry digests. A fresh build can resolve different transitive Python dependencies.

The source release includes the repository's sample-code and documentation licenses plus separate dependency/model notices. It excludes credentials, private deployment configuration, recorded application runs, model weights, dependency binaries, caches, and workstation paths. Model weights and the llama.cpp server image are obtained separately under their upstream terms.

The historical local results do not replace the fresh GKE evidence above. Preserve failed or skipped checks and build-host differences alongside passes when reviewing or reproducing this Learning Path.
