# Comparing Runtime Ansible Configuration vs. Packer Golden AMI

## Introduction

This report compares configuring an `nginx` web server at runtime with Ansible against pre-baking that configuration into a Packer Golden AMI in AWS `us-east-1`. Both workflows share the same `webserver` Ansible role, dynamic EC2 inventory, and CI/CD pipeline so we can see how they behave across boot speed, deployment cadence, fleet patching, upstream package changes, and day-to-day operations.

## Connection Method & Justification (Task 4)

For the GitHub Actions deploy workflow, where Ansible runs right after `terraform apply`, we chose **Option A (`community.aws.aws_ssm` over SSM with S3 transfer)** rather than Option B (generating, importing, and cleaning up an ephemeral per-run SSH key pair).

We chose Option A because:

* **No inbound SSH exposure:** It requires zero inbound SSH access from the GitHub-hosted runner, avoiding any need to open SSH port 22 to `0.0.0.0/0`
* **Uses session-scoped AWS credentials:** It rides on the same short-lived AWS credentials the rest of the workflow already uses, plus an S3 bucket for file transfer
* **Avoids static secret risk:** It avoids storing a long-lived SSH private key in GitHub Secrets and avoids extra per-run SSH key lifecycle steps

## Comparison: Runtime Ansible vs. Packer Golden AMI

### Where the Time Moved (Not Vanished)

The **144-second** difference in boot-to-HTTP-200 time (**181 seconds** for runtime Ansible from `2026-11-28T00:19:07Z` to `2026-11-28T00:22:15Z` versus **37 seconds** for Golden AMI `ami-0ce6ddfd53d2e9485` from `2026-11-28T01:36:30Z` to `2026-11-28T01:37:07Z`) did not vanish, but rather it moved from **per-launch runtime work** to **upfront image build time**. In the runtime Ansible run, every new instance pays the setup cost after boot (waiting for SSM readiness, resolving dynamic inventory, transferring files via S3, installing packages, rendering the template, and starting `nginx`). With the Golden AMI, that setup work is paid once up front during the Packer build, so each new instance only has to boot the OS and start the already-installed service.

### Dozens of Deploys per Day vs. Once a Month

* **Team deploying dozens of times a day, I recommend Packer Golden AMI:** When a team ships dozens of times a day (often alongside autoscaling), baking changes into a Golden AMI via CI/CD gives fast, predictable **37-second** startups, produces a clear versioned image per release, and catches upstream package or repository issues during image creation rather than during live rollouts or scale-outs.
* **Team deploying once a month, I recommend Runtime Ansible:** When a team deploys only once a month (typically with longer-lived servers), running a heavy AMI bake-and-replace cycle for every monthly release adds extra pipeline and replacement steps for limited gain. Runtime Ansible (over `community.aws.aws_ssm`) lets the team apply updates directly to existing nodes on a monthly release while keeping port 22 closed and avoiding long-lived SSH keys in GitHub Secrets.

### How Long a Patch Takes to Reach a Running Fleet

* **Packer Golden AMI:** Any new instance launched after a fresh image build comes up already patched in a **37-second** boot, but **already-running instances stay on the old image** until you roll or replace them (or run a targeted SSM/Ansible hotfix). Reaching 100% of a running fleet depends on how fast you cycle nodes, not just how fast one box boots.
* **Runtime Ansible:** You can push a configuration or package change to existing instances in one Ansible run without building a new AMI first, while any new instance launched later still runs the full setup during startup.

### What Happens When Upstream Packages Change Under You

* **Packer Golden AMI:** If an upstream repository changes a package, introduces a dependency issue, or slows down, it happens during the Packer build. The image build fails before a bad AMI reaches production launches, and new instances can keep launching from the previous known-good AMI while you fix the issue.
* **Runtime Ansible:** Because packages and repository state are fetched live during configuration, an upstream package change or repository hiccup can alter or delay live deployments and scale-outs right when new instances are coming online.

### Autoscaling Group vs. A Handful of Long-Lived Boxes

* **Autoscaling group - Packer Golden AMI:** For an autoscaling group, I would pick the **Packer Golden AMI**. Scale-outs need fast, predictable **37-second** readiness and protection from live repository slowdowns or package changes when capacity needs to come up quickly.
* **A handful of long-lived boxes - Runtime Ansible:** For a handful of long-lived instances with less frequent changes, I would pick **runtime Ansible** (over `community.aws.aws_ssm`). Updating a small set of persistent servers in place avoids baking and cycling AMIs for every minor change, while keeping SSH port 22 closed and avoiding long-lived SSH keys in GitHub Secrets.

## Conclusion

In practice, I would use a **Packer Golden AMI pipeline** for high-frequency deployments, autoscaling groups, and environments where fast **37-second** startups and upfront protection against upstream package changes matter most, and **runtime Ansible over `community.aws.aws_ssm`** for monthly or infrequent releases, a handful of long-lived instances, or live operational tasks without opening SSH port 22 to `0.0.0.0/0` or storing long-lived SSH private keys in GitHub Secrets.
