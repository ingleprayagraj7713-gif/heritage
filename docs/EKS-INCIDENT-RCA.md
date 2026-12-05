# EKS frontend outage RCA

## Summary

On 2026-12-05, the frontend in the `heritage` namespace was unavailable.
The EKS control plane and both `t3.medium` worker nodes were healthy; the
backend was running, but no frontend replicas were Ready.

## Evidence

- The frontend manifest and Deployment requested 4 replicas, but reported
  0 available.
- Its live image reference omitted a tag (therefore Kubernetes used `latest`),
  rather than the tested `:test` image.
- The live and local frontend specs used the readiness path `/wrong-path`,
  `Recreate` strategy, and no explicit resource requests or limits.
- Frontend container logs reported `exec format error`.
- The live readiness probe targeted `/wrong-path` and received HTTP 404;
  the application's home page at `/` is the valid readiness endpoint.
- The namespace CPU-limit quota was fully consumed (`4/4` CPU). Events showed
  the ReplicaSet unable to create more pods because the quota was exceeded.
- The checked-in frontend Deployment uses 2 replicas, an explicit `:test`
  image, and `/` for readiness.

## Root cause

The frontend configuration was misconfigured in both the cluster and local
manifest: it used a mutable, untagged image reference, an invalid readiness
path, and four replicas. The container logged `exec format error`; the mutable
image tag prevents reliable attribution to a specific historical image
manifest. The increased replica count, combined with backend replicas, also
exhausted the namespace CPU-limit quota and prevented replacement pods from
being created. The available history does not identify what introduced these
configuration changes.

## Remediation

- Re-published the frontend image as a multi-platform `:test` image for
  `linux/amd64` EKS nodes and `linux/arm64` Apple Silicon.
- Restore the Deployment from `deploy/` so it uses the explicit image tag,
  correct readiness path, and intended replica count.
- Use a rolling strategy with no surge pod and at most one unavailable replica
  to avoid requiring extra CPU quota during an update.
- Keep the namespace quota and restore the frontend to the manifest's replica
  count rather than raising the quota to accommodate unintended replicas.
- Removed a Dockerfile copy of `frontend/public`; that directory does not exist
  in this project and the copy prevented rebuilding the image.

## Verification

- Backend Deployment: 2/2 Ready; `/health` returned `{"status":"ok"}`.
- Frontend Deployment: 2/2 Ready, with zero restarts on the new pods.
- Frontend and `/api/places`: both returned HTTP 200 through the public
  load balancer.
- CPU quota: 3/4 CPU limits in use after remediation.
- Corrected `:test` image manifest includes `linux/amd64` and `linux/arm64`.
