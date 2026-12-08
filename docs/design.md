# OHIF-AI Design Review

## Scope

This review covers the source layout, Docker composition, request routing, persistence, and dependency boundaries visible in the current repository. It is an assessment of the system as implemented, not a judgment on OHIF, MONAI Label, SAM, or Orthanc individually.

The current architecture is documented in [architecture.md](architecture.md).

## Current Design

OHIF-AI is a single repository containing vendored copies of OHIF Viewer, MONAI Label, SAM2, and SAM3. Docker Compose builds two local images and runs Orthanc from a third-party image:

- `ohif_viewer`: builds the vendored OHIF source and packages the result with Nginx.
- `monai_server`: packages MONAI Label, SAM2, SAM3, custom applications, inference code, model weights, and GPU configuration.
- `orthanc`: provides the local PACS and DICOMweb source.

Nginx in `ohif_viewer` is also the public API gateway. It serves the SPA, proxies `/pacs/` to Orthanc, and proxies `/monai/` to MONAI Label.

## What Works

This design has useful properties for a research prototype:

- One `git clone` produces a complete, reproducible source snapshot.
- The local checkout can be modified and rebuilt without coordinating several repositories.
- Docker gives the browser, PACS, and inference components a common startup model.
- The OHIF container provides a single public entry point for the SPA and backend requests.
- Orthanc and MONAI persist selected state through bind-mounted host directories.
- OHIF and MONAI rebuilds can be selected independently by `start.sh`.

These benefits explain why the arrangement can be productive for a demo or a small research team. They do not remove the costs described below.

## Criticism of the Current Design

### 1. Upstream projects are vendored into an application repository

`Viewers/`, `monai-label/`, `sam2/`, and `sam3/` contain substantial upstream projects, but the repository has no submodule metadata and no separate, pinned dependency mechanism. Local modifications and upstream code share the same tree.

Consequences:

- Upstream security and feature updates are difficult to apply selectively.
- Reviewing a local change requires distinguishing project code from copied upstream code.
- Repository size, search results, CI work, and tooling complexity grow for every vendored project.
- Each project must either track an undocumented upstream revision or risk losing that revision's provenance.

### 2. Project extensions are implemented by patching framework internals

The OHIF Docker build copies local files over selected installed dependencies, including Cornerstone, dcmjs, and VTK artifacts. This is effective for immediate fixes, but it ties the application to specific package layouts and generated dependency files.

Consequences:

- Upstream package updates can silently invalidate overrides.
- The patch inventory is not a normal source dependency and can be difficult to audit.
- Replacing files inside `node_modules` bypasses the extension points of the libraries being modified.
- Similar fixes in source and generated files can drift apart.

### 3. Build, runtime configuration, and application configuration are coupled

Runtime Nginx configuration is bind-mounted from inside the vendored OHIF source tree. The backend image builds from the repository root because it needs MONAI, SAM2, and SAM3 together. `start.sh` also mixes model download, change detection, image building, and stack startup.

Consequences:

- Build contexts are larger than their component boundaries.
- Small source changes can rebuild broad images.
- Operational configuration is not separated from application source ownership.
- Troubleshooting requires understanding shell scripts, Dockerfiles, Compose, and source trees together.

### 4. The backend is a GPU application and orchestration hub in one process

The `monai_server` combines MONAI Label, multiple segmentation backends, session state, model loading, DICOM access, report generation, cloud credentials, and optional VLM routing.

Consequences:

- A failure in one model can affect unrelated workflows in the same process.
- Model memory, request concurrency, and API behavior are governed by one service lifecycle.
- Independent scaling is impossible: a report-only workload still starts the segmentation stack.
- Testing each model or provider in isolation is more difficult than testing a small service boundary.

A combined service is still reasonable when GPU capacity and the small deployment justify it. The concern is that these responsibilities are not represented as internal modules or stable interfaces, so future separation becomes expensive.

### 5. Compose dependencies do not fully describe readiness or runtime ownership

`monai_server` declares a dependency on `ohif_viewer`, but Nginx depends on MONAI at request time through its proxy configuration. MONAI itself does not require the OHIF container; it directly requires Orthanc and, depending on workflow, a VLM endpoint.

The declared `depends_on` relationship is therefore misleading and only controls container startup order. It does not establish service health or readiness.

### 6. Public exposure and authentication are inconsistent

All three services publish host ports. Nginx CORS responses allow all origins in both proxy locations, while basic authentication is present only as commented configuration. Orthanc and MONAI are therefore reachable directly on their published ports, bypassing the intended Nginx entry point.

Consequences:

- Security policy is split across Compose, Nginx, Orthanc, and application code.
- Local convenience can accidentally become an internet-facing deployment.
- A caller may bypass rate limiting, authentication, or future auditing added only to Nginx.

### 7. Persistent data uses loosely governed bind mounts

Predictions, caches, model weights, applications, Orthanc data, and logs are stored in source-tree-adjacent directories. These mounts are convenient, but ownership, backups, retention, schema migrations, and sensitive clinical data handling are not represented as explicit infrastructure concerns.

### 8. The diagram and naming model can create false services

The runtime has three containers. SAM2, SAM3, local VLMs, and model providers are implementations or external dependencies, not separate Compose services. Showing them as independent services implies network, deployment, and scaling behavior that does not exist.

## Next Dependency and GPU Validation Step

The MONAI Label implementation and the Node.js dependencies have been upgraded. The source and dependency changes are now part of the next integration candidate, but the GPU-related behavior has not yet been verified on a machine with a CUDA-enabled NVIDIA GPU.

Before this upgrade is considered complete, validate the full stack on supported GPU hardware:

- Confirm the NVIDIA container runtime detects the expected GPU and the MONAI container receives the configured CUDA devices.
- Confirm PyTorch and the upgraded MONAI Label environment recognize CUDA and select a compatible GPU device.
- Build and start the complete Docker Compose stack from clean images.
- Verify OHIF-to-MONAI inference through Nginx, including a representative request for each supported segmentation model.
- Verify GPU model loading, memory allocation, repeated inference, session cleanup, and restart behavior.
- Verify report generation for the local GPU-backed VLM path as well as any configured external providers.
- Record the tested driver, CUDA, container runtime, GPU model, and dependency versions in the release notes.

Until these checks pass, the upgrades should be treated as source-level and build-time complete, not as GPU-runtime verified.

## Proposed Refactor

```mermaid
flowchart LR
    browser[Browser]

    subgraph app_repo[OHIF-AI application repository]
        extension[OHIF extensions and patches]
        backend[Application orchestration and inference adapter]
        config[Deployment configuration]
    end

    subgraph pinned_deps[Pinned dependencies or upstream forks]
        ohif[OHIF Viewer]
        monai[MONAI Label]
        models[SAM model packages]
    end

    subgraph runtime[Runtime]
        gateway[Web gateway]
        viewer[OHIF build artifact]
        api[AI API service]
        engines[Model engine workers]
        pacs[Orthanc or external DICOMweb server]
    end

    extension --> ohif
    backend --> monai
    backend --> models
    ohif --> viewer
    viewer --> gateway
    backend --> api
    monai --> api
    models --> engines
    api --> engines
    config --> gateway
    config --> api
    config --> engines

    browser --> gateway
    gateway -->|/| viewer
    gateway -->|/pacs| pacs
    gateway -->|/api| api
    api -->|DICOMweb| pacs
    engines --> gpu[GPU resources]
    api --> vlm[Provider or vLLM endpoint]

    classDef own fill:#e9f3ff,stroke:#2563a6,color:#13283f
    classDef external fill:#fff5d6,stroke:#9b6b00,color:#332400
    classDef runtime fill:#eaf7ef,stroke:#2d7a45,color:#17321f
    class extension,backend,config own
    class ohif,monai,models,pacs,vlm external
    class gateway,viewer,api,engines,gpu runtime
```

### Stage 1: Establish dependency provenance

- Record the exact upstream repository and revision for OHIF, MONAI Label, SAM2, and SAM3.
- Keep only application-owned modifications in reviewable patch sets.
- Add a documented mechanism for rebasing those patches onto a newer upstream version.
- Version third-party model and container images with explicit digests or immutable releases where possible.

A future repository may use submodules, a fork-and-overlay setup, package dependencies, or pinned source archives. The essential property is that upstream ownership and local ownership are explicit; submodules alone are not an architecture improvement.

### Stage 2: Move custom behavior behind supported boundaries

- Isolate OHIF-specific behavior into first-party modes, extensions, services, commands, and UI components.
- Replace Docker-time `node_modules` replacement files with upstreamable patches or supported library extension points.
- Preserve each unavoidable patch in a named, test-covered patch directory with its affected upstream version.
- Keep only a thin Nginx recipe and OHIF application configuration in the deployment repository.

### Stage 3: Modularize the backend before splitting processes

Inside MONAI first, define explicit modules for:

- DICOM study loading and caching.
- Model registry and model loading.
- Segmentation session state.
- Inference request validation.
- Report generation and VLM provider selection.
- Provider authentication and retry policy.

Expose a stable internal contract between the HTTP layer and these modules. Add tests at that contract boundary so services can later be separated without changing behavior.

### Stage 4: Correct the Compose topology

- Remove `monai_server`'s dependency on `ohif_viewer`.
- Add health checks for Orthanc and MONAI; gate startup on readiness where needed.
- Keep only the gateway port published by default.
- Do not publish MONAI or Orthanc directly unless an operator explicitly enables a development profile.
- Move Nginx runtime configuration and Compose profiles outside the vendored viewer source.
- Separate immutable build inputs from runtime data, and define backup and retention policy for persistent DICOM and predictions.

### Stage 5: Split services only when operational evidence supports it

After contracts and observability exist, consider separating report generation, segmentation workers, or model families when one of these conditions appears:

- Different workloads require different GPU allocation or scaling.
- Report-generation providers should be upgraded independently of segmentation.
- One model family materially destabilizes other requests.
- Multi-tenant isolation or workload queues require process boundaries.

The first refactor should preserve the current three-container deployment where possible. Prematurely turning each model and provider into a service would add networking, deployment, and observability costs without solving the immediate maintainability problem.

## Recommended Near-Term Outcome

The highest-value end state for the next increment is not a large microservice migration. It is:

1. Explicit provenance for all vendored upstream source.
2. A small application-owned OHIF extension layer instead of broad source modification.
3. A documented and tested backend module boundary inside MONAI.
4. One externally exposed gateway with other ports internal by default.
5. Compose health checks and accurate dependency relationships.
6. Persistent-volume and security requirements documented separately from development convenience.

This preserves the useful single-repository development workflow while making the system upgradeable, reviewable, and safe to deploy.
