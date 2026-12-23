# Maintenance

## How to update supported Kubernetes

Cattage supports the three latest Kubernetes versions.
If a new Kubernetes is released, please update the following files.

- Update Kubernetes version in `e2e/Makefile`, `.github/workflows/ci.yaml` and `cluster.yaml`.
- Update `ENVTEST_K8S_VERSION` in `Makefile` to the same minor version as `k8s.io/*` in `go.mod`.
- Update `ENVTEST_INDEX_COMMIT` in `Makefile` to a [controller-tools commit](https://github.com/kubernetes-sigs/controller-tools/commits/main/envtest-releases.yaml) whose `envtest-releases.yaml` contains that version.
- Update kubectl version in `aqua.yaml`.
- Update `k8s.io/*` and `sigs.k8s.io/controller-runtime` packages version in `go.mod`.

If Kubernetes or controller-runtime API has changed, please fix the relevant source code.

## How to update supported Argo CD

Cattage supports one Argo CD version.
When a new version of Argo CD is released, follow the steps below:

- Update the Argo CD version in `aqua.yaml` by running `aqua update argocd@${VERSION}`
- Update the checksums in `aqua-checksums.json` by running `aqua update-checksum`

If Argo CD API has changed, please fix the relevant source code.

## How to update dependencies

Renovate will create PRs that update dependencies when you [trigger the workflow with `workflow_dispatch`](https://github.com/cybozu-go/cattage/actions/workflows/renovate.yaml).
However, Argo CD is not subject to Renovate. Also, Kubernetes is only updated with patched versions.
