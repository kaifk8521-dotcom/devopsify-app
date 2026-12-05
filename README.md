# DevOpsify App: DevSecOps on GitHub Actions + ArgoCD + minikube

[![DevSecOps](https://github.com/kaifk8521-dotcom/devopsify-app/actions/workflows/devsecops.yaml/badge.svg?branch=main)](https://github.com/kaifk8521-dotcom/devopsify-app/actions/workflows/devsecops.yaml)

A small Node.js app with a complete, security-gated delivery pipeline. Every change is scanned for secrets, vulnerable dependencies, insecure Dockerfile and Kubernetes settings, and known CVEs in the image. Only if every gate passes is the image built, pushed, signed, and rolled out by ArgoCD to a local minikube cluster.

## Architecture

```mermaid
flowchart LR
    A[git push / pull request<br/>to main] --> G

    subgraph G[Security and quality gates - run in parallel]
        direction TB
        G1[Gitleaks<br/>secret scanning]
        G2[npm audit +<br/>Dependency Review]
        G3[Hadolint<br/>Dockerfile lint]
        G4[Trivy<br/>image CVE scan]
        G5[Trivy config<br/>K8s manifests]
        G6[Lint + tests<br/>+ CodeQL]
    end

    G -->|push to main only,<br/>all gates green| B[Build, push, sign<br/>GHCR + Cosign<br/>SBOM + provenance]
    B --> C[GitOps bump<br/>bot commits new tag<br/>to k8s/deployment.yaml]
    C --> D[ArgoCD<br/>auto-sync + self-heal]
    D --> E[minikube<br/>hardened pods]
```

Pull requests run the gates only. Build, sign and deploy run on a push to `main`, and only if every gate passed.

## What the pipeline checks

| Stage | Tool | Catches | Blocks release |
|---|---|---|---|
| Secret scanning | Gitleaks (full git history) | Committed tokens and keys | Yes |
| Dependency audit | `npm audit` (high and above, prod deps) | Vulnerable npm packages | Yes |
| Dependency review | GitHub Dependency Review (PRs) | Vulnerable packages and **vulnerable GitHub Actions** introduced by a change | Yes |
| Dockerfile lint | Hadolint | Dockerfile bad practices | Yes |
| Image scan | Trivy | Fixable HIGH/CRITICAL CVEs in OS packages and libraries | Yes |
| Manifest scan | Trivy config | Insecure Kubernetes settings in `k8s/` | Yes |
| Lint and tests | npm | Style problems and failing tests | Yes |
| SAST | CodeQL (GitHub default setup) | Insecure code patterns, including in the workflows themselves | Reported in the Security tab |
| Quality gate (optional) | SonarQube Cloud | Code smells, bugs, hotspots | Yes, once `SONAR_TOKEN` is set |
| Signing | Cosign (keyless, GitHub OIDC) | Unverifiable or tampered images | n/a |
| Supply chain metadata | SBOM + build provenance attached to the image | Unknown image contents | n/a |

Scan results are also uploaded as SARIF, so findings show up under **Security → Code scanning**.

## Repository layout

```
src/ test/                       Node.js app + tests
Dockerfile                       multi-stage, non-root, npm removed from the runtime image
k8s/                             namespace, deployment, service, ingress
argocd/application.yaml          ArgoCD Application (auto-sync, self-heal, prune)
sonar-project.properties         SonarQube configuration (optional gate)
.github/workflows/
  devsecops.yaml                 orchestrator: triggers, job order, permissions
  code-quality.yml               lint
  secret-scanning.yml            Gitleaks
  dependency-scan.yml            npm audit + Dependency Review
  docker-scans.yml               Hadolint, Trivy image scan, Trivy manifest scan
  sonar-scan.yml                 SonarQube scan + quality gate (skips until configured)
  code-tests.yml                 unit tests
  docker-push.yml                build, push to GHCR, Cosign signature
  gitops-bump.yml                commits the new image tag to k8s/deployment.yaml
```

Each concern lives in its own reusable workflow (`on: workflow_call`). `devsecops.yaml` calls them and decides the order. `docker-push` waits for every gate, and `gitops-bump` waits for `docker-push`.

## Security hardening

**Image (`Dockerfile`)**
- Multi-stage build, production dependencies only, runs as the non-root `node` user.
- `apk upgrade` patches OS packages at build time.
- npm, npx, corepack and yarn are removed from the runtime stage. The app only needs `node`, and these tools carried most of the scanner findings.

**Kubernetes (`k8s/deployment.yaml`)**
- `runAsNonRoot`, explicit numeric UID/GID `1000`, `seccompProfile: RuntimeDefault`
- `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, all Linux capabilities dropped
- `automountServiceAccountToken: false`
- CPU and memory requests and limits, readiness and liveness probes
- A small `emptyDir` mounted at `/tmp`, since the root filesystem is read-only

**Pipeline**
- Least-privilege `permissions:` at the top of every workflow, widened per job only where needed.
- Image is built and scanned **before** it is pushed, and the push is gated on every other check.
- Bot commits use `[skip ci]`, and the workflow ignores `k8s/**` and `**.md`, so the manifest bump can't trigger a loop.

## Quick start

### 1. Run locally (optional)

```bash
npm install && npm test && npm start     # http://localhost:3000
docker build -t devopsify-app . && docker run -p 3000:3000 devopsify-app
```

### 2. Push to GitHub and configure the repo

```bash
git init && git add . && git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/<you>/devopsify-app.git
git push -u origin main
```

In the repository settings:

1. **Actions → General → Workflow permissions:** Read and write (needed for the manifest bump commit).
2. **Code security:** enable Dependency graph, Dependabot alerts, Secret scanning with push protection, and CodeQL default setup.
3. After the first successful run on `main`, open your profile → **Packages → devopsify-app → Package settings → Change visibility → Public**, so minikube can pull without credentials.
4. *(Optional)* Add the repository secret `SONAR_TOKEN` to turn on the SonarQube gate. Without it the job skips cleanly. Set `sonar.organization` and `sonar.projectKey` in `sonar-project.properties`, and add `SONAR_HOST_URL` only for self-hosted SonarQube.

If you fork this repo, replace the username `kaifk8521-dotcom` in `k8s/deployment.yaml` and `argocd/application.yaml`:

```bash
grep -rl kaifk8521-dotcom . | xargs sed -i 's/kaifk8521-dotcom/<your-github-username>/g'
```

(on macOS use `sed -i ''`)

### 3. Start minikube

```bash
minikube start --driver=docker
minikube addons enable ingress
```

### 4. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server

# admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# UI at https://localhost:8080  (user: admin)
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

### 5. Deploy the app via GitOps

```bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get applications
kubectl -n devopsify get pods,svc,ingress
```

### 6. Access the app

```bash
echo "127.0.0.1 devopsify.local" | sudo tee -a /etc/hosts
minikube tunnel            # keep running
# open http://devopsify.local
```

(Alternative without ingress: `kubectl -n devopsify port-forward svc/devopsify-app 8081:80`.)

## Day-to-day workflow

1. Create a branch, change code, push, and open a pull request into `main`.
2. The gates run on the PR. Read any failure in the **Checks** box, fix it on the same branch, and push again.
3. When everything is green, merge. The pipeline builds the image, signs it, and commits `ci: deploy <sha>` to `k8s/deployment.yaml`.
4. ArgoCD detects that commit and rolls out the new pods. The version shown in the app is the new commit SHA.

## Verify the image signature

```bash
cosign verify ghcr.io/kaifk8521-dotcom/devopsify-app:<sha> \
  --certificate-identity-regexp "https://github.com/kaifk8521-dotcom/devopsify-app/.github/workflows/.*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Lessons learned

Problems hit while building this, and what fixed them:

| Symptom | Cause | Fix |
|---|---|---|
| `Invalid workflow file ... nested job 'gitleaks' is requesting 'pull-requests: read'` | Two reusable workflows had swapped contents, and a called workflow can't have more permissions than its caller grants | Restored the files and set `permissions:` per job in the orchestrator |
| CodeQL upload fails: "advanced configurations cannot be processed when the default setup is enabled" | GitHub's default CodeQL setup and a workflow-defined CodeQL job can't coexist | Kept the default setup, removed the duplicate job |
| `Unable to resolve action aquasecurity/trivy-action@0.28.0` | Old tags were removed after a supply-chain compromise of the action | Moved to `v0.36.0`; plan to pin actions by commit SHA |
| Dependency Review fails on `sonarqube-scan-action` (GHSA-5xq9-5g24-4g6f, argument injection) | Pipeline itself used a vulnerable action version | Upgraded to the patched `v6` |
| Trivy image gate failed with 47 fixable HIGH/CRITICAL findings | The app's dependencies were clean. Findings were in the base image: 14 Alpine packages and 33 in npm's bundled libraries | `apk upgrade`, and removed npm, yarn and corepack from the runtime stage |
| Trivy table output missing from the log | SARIF format writes to a file and prints nothing | Split into a SARIF report step plus a table-format gate step |
| Hadolint rejects `apk upgrade` (DL3017) | Rule flags upgrades inside Dockerfiles | Added a targeted `# hadolint ignore=DL3017` with a comment explaining why |

## Roadmap

- Pin every GitHub Action to a full commit SHA and let Dependabot keep the pins current
- Add `.github/dependabot.yml` for `github-actions`, `npm` and `docker`
- Protect `main` with a ruleset (required PRs and status checks, bot allowed to bypass for the manifest bump), or move manifests to a separate GitOps repository
- Move from Node 20 (end of life) to Node 22 or 24
- Enforce signatures in the cluster with Kyverno or the Sigstore policy-controller
- Add a DAST stage (OWASP ZAP baseline) against a deployed instance
