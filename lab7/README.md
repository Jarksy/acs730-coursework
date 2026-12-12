# Lab 7 — Kubernetes Deployment and CI/CD on kind

## Pinned Tool Versions

This lab uses pinned versions of **kubectl v1.31.1**, **kind v0.24.0**, and **kubeconform v0.8.0** so local commands and CI checks behave consistently. Pinning avoids version-skew warnings or unexpected API behavior between `kubectl` and the kind node image, and keeps `kubeconform -strict` aligned across local checks and GitHub Actions.

## Why kind on EC2 Instead of EKS

Running a kind cluster inside Docker on the EC2 workstation fits the $50 AWS Learner Lab budget much better than running Amazon EKS. An EKS control plane bills per hour continuously even when nothing is running, whereas kind runs inside containers on an EC2 instance already used for the lab. Choosing kind is a deliberate cost decision rather than a permissions block, since `eks:CreateCluster` is actually permitted in this account.

## Label Selectors and What Breaks on Mismatch

A Deployment's `selector.matchLabels` determines which Pods belong to that Deployment so its ReplicaSet can manage replicas, while a Service's `selector` independently matches Pod labels to populate its Endpoints. Neither selector is inherited from the other, and a mismatch can keep a Deployment creating Pods endlessly or leave a Service's Endpoints as `<none>` so requests fail or hang.

## Recreating Everything from Scratch

Running `lab7/scripts/create-cluster.sh` rebuilds the `acs730` cluster and application resources from scratch using `lab7/kind-cluster.yaml` and the manifests under `lab7/k8s/`. The script applies `lab7/k8s/namespace.yaml` on its own first before applying the rest of the folder because `kubectl apply -f` reads files in alphabetical order and would otherwise try to create namespaced resources before the `lab7` namespace exists.

## Image Tags and `kind load`

Manifests and deployments use explicit tags such as `v1` and commit-based `sha-...` tags rather than `latest` so rollouts target a specific build and rollbacks have a clear revision to return to. Because kind nodes run inside Docker containers with their own image store separate from the host Docker daemon, `kind load docker-image` is required to load built images into the cluster, and without it Pods get stuck in `ErrImagePull` or `ImagePullBackOff`.

## Why the Service Uses `NodePort`

The `acs730-lab4` Service uses `type: NodePort` on port `30080` so traffic can reach the application through the port mapping configured in `lab7/kind-cluster.yaml` (`127.0.0.1:30080`). On kind, setting `type: LoadBalancer` does not provision a cloud load balancer because kind has no cloud provider controller, leaving `EXTERNAL-IP` as `<pending>` indefinitely with no error.

## Scaling Demonstration (`week09-scaling.txt`)

In `week09-scaling.txt`, the `acs730-lab4` Deployment starts at `2/2` READY with two `1/1` `Running` Pods (`2cbtd` and `ndz8z`) and scales up to `4/4` READY with two existing Pods (`5m32s`) plus two newly created Pods (`3s`, `r4cwg` and `wbhjr`). Deleting Pods also demonstrated self-healing because the ReplicaSet immediately recreated replacement Pods to match the declared replica count until scaled back to `2`.

## Why a GitHub-Hosted Runner Cannot Reach the Cluster

A GitHub-hosted runner cannot deploy to the kind cluster because of network reachability, not missing permissions. The kind API server is bound to `127.0.0.1` inside Docker on the EC2 workstation behind a security group with no public address, DNS name, or inbound route from GitHub's cloud runners, so no token or secret can reach it. By contrast, `lab7-ci.yml` runs safely on `ubuntu-latest` because it only checks out files and validates manifests with `kubeconform`.

## Self-Hosted Runner Security Risk, Mitigations, and Residual Risk

A self-hosted runner executes workflow commands from the triggering commit directly on the workstation as `ec2-user` with access to Docker, the `LabRole` instance profile, and kubeconfig, meaning a workflow triggered on a `pull_request` from a public fork could run untrusted code on the machine. To mitigate this, `lab7-deploy.yml` triggers only on `push` to `main` (never `pull_request`), fork PR workflows require approval for all external contributors, the deployer uses a namespace-scoped `Role` instead of `cluster-admin`, and the runner is stopped and deregistered after use. Even with these mitigations, the residual risk is that anyone who can push to `main` or compromise credentials can still run arbitrary code on the workstation as `ec2-user` with Docker and instance-profile access, which is effectively root on that machine, and using an ephemeral runner or a dedicated non-workstation runner machine is the control that reduces that risk.

## ServiceAccount Permissions, Rollout Gate, and Rollback Summary

In `week10-auth-can-i.txt`, the `lab7-deployer` ServiceAccount in namespace `lab7` is scoped by a namespace `Role` that allows patching deployments (`can patch deployments in lab7:  yes`) while disallowing deleting deployments (`can delete deployments in lab7: no`), reading secrets, creating namespaces, or deleting nodes. The deployer can update ConfigMaps for configuration changes without being able to read Secrets, and Pods still receive `APP_TOKEN` because `secretKeyRef` values are resolved by the kubelet on the node rather than read by the deployer identity. In `lab7-deploy.yml`, `kubectl rollout status` is its own step so a stalled rollout exits non-zero and fails the job; without it, `kubectl set image` would return success immediately and report a green deploy even if Pods never became Ready. During the rollback exercise (`week10-rollout-undo.txt`), a broken `/not-a-real-path` readiness probe kept new Pods from becoming ready and failed the rollout gate, `kubectl rollout undo` reverted the Deployment across revisions `2, 4, 5, 6, 7` back to `2/2` READY `1/1` `Running` Pods (`krt45` and `lr9cv`) with `/healthz` restored (relying on `replicasets` read permissions), and a commit to `main` was still required because `rollout undo` changes the cluster rather than the repository.

## Experiments

### Experiment 2: Ask kind for a Load Balancer

I expected switching the Service to `type: LoadBalancer` on kind would probably leave `EXTERNAL-IP` as `<pending>` without showing an error, though a local controller or event note could occasionally appear. When I applied the change and checked `kubectl -n lab7 get svc`, `kubectl -n lab7 describe svc`, and `kubectl -n lab7 get events`, `EXTERNAL-IP` stayed `<pending>` because kind lacks a cloud provider load-balancer controller, whereas EKS would provision a real cloud load balancer; I then reverted the Service back to `NodePort`.

### Experiment 4: Change a ConfigMap and Watch Nothing Happen

I predicted that changing `LOG_LEVEL` to `debug` in `lab7/k8s/configmap.yaml` and applying it would leave existing Pods showing `info` at first because environment variables from a ConfigMap are set when a container starts. Running `kubectl -n lab7 exec deploy/acs730-lab4 -- printenv LOG_LEVEL` still showed `info` until `kubectl -n lab7 rollout restart deployment/acs730-lab4` recreated the Pods with the new debug value. This shows a pipeline can report success while running Pods still hold old settings, so I changed `LOG_LEVEL` back to `info` afterward.
