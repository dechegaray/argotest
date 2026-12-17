# argotest

Argo CD source for the Hub change management demo (`cluster/local/argocd-demo`
in the hub repository). Argo CD in the `argocd-cluster` kind cluster syncs:

- `apps/webapp`: the `checkout` WebApp, a Crossplane composite
- `apps/storefront`: an nginx Deployment and Service

Change them through pull requests: when Argo CD deploys the merge commit, Hub
records the pull request's author, approvers and merger on the change.
