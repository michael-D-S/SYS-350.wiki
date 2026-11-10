# SYS-350 Enrichment: Terraform CI/CD with Dockur VMs
 
**Student identifier:** msargent (Student A, ports 3000–3012)
**Host:** cncs206 (shared with atolbert)
**Repository (private, branch `cicd-enterprise`):** https://github.com/michael-D-S/sys350-cicd-enterprise/tree/cicd-enterprise
 
---
 
## Overview
 
This lab takes the Enterprise Build from Module 5 and runs it through a full CI/CD pipeline on GitHub Actions: **lint → validate → plan → policy → gated apply → smoke tests**. The Windows VMs are no longer libvirt domains built from 40–50 GB golden images. They are **dockur** containers (`dockurr/windows`, `VERSION=11` and `VERSION=2025`) that download and install Windows themselves on first boot, running QEMU inside the container with the host's `/dev/kvm`.
 
Because a GitHub-hosted runner has no `/dev/kvm`, the work splits into two lanes:
 
| Job | Runs on | What it does | When |
|-----|---------|-------------|------|
| `check` | GitHub-hosted (`ubuntu-latest`) | fmt, init, validate, plan, plan → JSON, policy tests | every push and pull request |
| `services-test` | GitHub-hosted | applies gitea + apache as `ci-*`, smoke-tests them, destroys them | every push and pull request |
| `approve` | GitHub-hosted | opens an issue and waits for my `approve` comment (see Changes) | pushes only |
| `deploy` | **self-hosted runner on cncs206** (`[self-hosted, local]`) | plan, apply the dockur stack, smoke-test the guests and services | pushes only, after approval |
 
Unlike the floci labs, nothing is destroyed at the end of a run. The two Windows containers, gitea, and apache persist on cncs206 between pushes.
 
**Environment:** Terraform 1.17.0 (pinned in the workflow), `kreuzwerker/docker ~> 3.0`, GitHub Actions runner 2.338.2, `gh` CLI, `dockurr/windows`, `gitea/gitea`, `httpd`.
 
---
 
## Key Concepts
 
- **Self-hosted runner:** a process on cncs206, registered to my repo, that polls GitHub for jobs whose `runs-on` labels it carries (`self-hosted`, `local`). It runs steps with my user's access to Docker and `/dev/kvm`, which is why it belongs only on a **private** repo.
- **`runs-on` is a label match:** `[self-hosted, local]` goes to any online runner carrying both labels. With no such runner online, the job queues forever.
- **Two lanes:** gitea and apache need no virtualization, so they are tested on throwaway GitHub-hosted runners (`ci/github-services.tfvars`, `student_name = "ci"`, `vms = {}`). Only the Windows VMs need cncs206.
- **Policy as a contract:** `terraform show -json tfplan > plan.json` turns the saved plan into JSON, and `policies/check.sh` (bash + jq) checks every planned container against `service-images.yaml`: KVM and TUN devices plus `NET_ADMIN` on the Windows containers, the right Windows edition, RAM and CPU floors, published RDP and viewer ports, and no `/dev/kvm` on the services.
- **Smoke tests by health, not just ports:** `tests/smoke.sh` checks each container is stable for 60 s, curls gitea and apache, and for Windows sends a real RDP negotiation request. A guest still installing passes; only a crash loop or a logged `No bootable option` fails.
- **Persistent state on the runner:** the deploy job checks out with `clean: false`, so `terraform.tfstate` survives in the runner's workspace between runs. That is why a no-change push plans **No changes**.
- **Gating on the event:** `if: github.event_name == 'push'` keeps pull requests away from the approval gate and from cncs206.
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| Ports 3000–3005 assumed free | Destroyed my Module 5 stack first (`terraform destroy` in `~/enterprise-build`, 22 resources) | Module 5's containers and networks used the same names (`msargent-gitea`, `msargent-devops-net`) and ports 3000–3008. Module 5 had already been graded |
| `bind_ip` default `0.0.0.0` | `bind_ip = "127.0.0.1"` in `terraform.tfvars` | The lab's own advice for a shared host: RDP and the viewer stay off the network and are reached through an SSH tunnel |
| Service containers have no `depends_on` | Added `depends_on = [docker_network.segment]` to `docker_container.service` | Guarantees the networks exist before a container tries to join one, especially on the fresh services-test runner |
| Lab edits `README.md` for the PR | The PR **adds** `README.md` | The lab does not copy README.md into this repo, so there was nothing to edit |
| `environment: enterprise-build` with a required reviewer as the approval gate | Kept the environment line, and added an **`approve` job** using `trstringer/manual-approval@v1` that `deploy` needs | Creating the reviewer rule failed with **HTTP 422: "Failed to create the environment protection rule. Please ensure the billing plan supports the required reviewers protection rule."** GitHub's docs: on Free, Pro, and Team plans, required reviewers are only available for public repositories. The lab also requires the repo to stay private because of the self-hosted runner, so I replaced the gate instead of making the repo public |
| PDF code blocks | Copied from the HTML version of the lab | The PDF cuts off long lines |
 
The approval job:
 
```yaml
  approve:
    # DEVIATION: environment required reviewers need GitHub Enterprise on a
    # private repo (API: HTTP 422 "billing plan"). This job is the human gate
    # instead: it opens an issue and waits for an "approve" comment.
    needs: [check, services-test]
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: Wait for manual approval
        uses: trstringer/manual-approval@v1
        with:
          secret: ${{ github.TOKEN }}
          approvers: michael-D-S
          minimum-approvals: 1
          issue-title: "Approve deploy of ${{ github.sha }} to cncs206"
          issue-body: "Comment approve to let the deploy job apply on the self-hosted runner, or deny to stop it."
 
  deploy:
    needs: [check, services-test, approve]
```
 
---
 
## Steps
 
### 1. Prepare the host
 
Destroyed the Module 5 stack and confirmed my whole port range was free:
 
```bash
cd ~/enterprise-build && sudo -v && terraform destroy
docker ps -a --format "{{.Names}}  {{.Ports}}" | grep msargent
ss -ltn | grep -E ":30(0[0-9]|1[0-2]) "
df -h /
```
 
```text
Destroy complete! Resources: 22 destroyed.
msargent-web-server  0.0.0.0:8080->80/tcp
/dev/mapper/ubuntu--vg-ubuntu--lv  467G  162G  286G  37% /
```
 
Only my Module 2 web server (port 8080, outside my range) remained, nothing listened on 3000–3012, and 286 GB was free.
 
### 2. Lesson 2: Lab project, private repo, first workflow
 
Installed and authenticated the GitHub CLI (`gh auth login`, GitHub.com, SSH, browser device flow), then created the lab project from copies of the Module 5 files:
 
```bash
mkdir ~/cicd-enterprise-build
cp ~/enterprise-build/main.tf ~/enterprise-build/terraform.tfvars ~/cicd-enterprise-build/
cd ~/cicd-enterprise-build
```
 
`main.tf` was reworked for dockur: the libvirt and tls providers, the Ubuntu VM, cloud-init, the libvirt network, and the image copies were removed; the `vms` variable now takes `os` (`win11` or `win2025`), `rdp_port`, and `viewer_port`, with validations that each VM's ports are distinct; and `docker_volume.win_storage` plus `docker_container.windows` (with `/dev/kvm`, `/dev/net/tun`, `CAP_NET_ADMIN`, and RDP and viewer ports) replaced the libvirt domains. `.gitignore` lets `terraform.tfvars` into Git, since the runner needs it and it holds no secrets.
 
```hcl
student_name = "msargent"
networks     = ["devops", "internal", "web"]
bind_ip      = "127.0.0.1"
 
services = {
  "gitea"  = { image = "gitea/gitea", network = "devops", ports = [{ internal = 3000, external = 3000 }] }
  "apache" = { image = "httpd",       network = "web",    ports = [{ internal = 80,   external = 3001 }] }
}
 
vms = {
  "msargent-win11"   = { os = "win11",   rdp_port = 3002, viewer_port = 3003 }
  "msargent-win2025" = { os = "win2025", rdp_port = 3004, viewer_port = 3005 }
}
```
 
`terraform fmt -check`, `init`, and `validate` all passed locally. Then:
 
```bash
git init -b main
git add main.tf terraform.tfvars .gitignore
git commit -m "Lab config: dockur stack"
gh repo create sys350-cicd-enterprise --private --source=. --push
git checkout -b cicd-enterprise
```
 
The first workflow (`check` job: checkout, setup-terraform 1.17.0 with `terraform_wrapper: false`, fmt, init, validate) went green on its first push.
 
### 3. Beat 1: Formatting
 
Removed the spaces around `=` and the indentation on the `name` line in `docker_network.segment`.
 
**Screenshot 1: Red Check formatting step**
 
<img width="1257" height="591" alt="SYS-350 Week 11 #1" src="https://github.com/user-attachments/assets/cc0eac78-49cd-4c6d-a8a0-beeca72f8506" />

 
*What to look for:* **Check formatting** failed on `main.tf` with exit code 3, `terraform fmt -check`'s code for "files need formatting." Initialize and Validate were skipped. Fixed with `terraform fmt` and a new push.
 
### 4. Beat 2: Undeclared variable
 
Changed `var.student_name` to `var.student_nam` in the network name.
 
**Screenshot 2: Red Validate configuration step**
 
<img width="1259" height="643" alt="SYS-350 Week 11 #2" src="https://github.com/user-attachments/assets/5307775a-c7e5-4a6e-a9ff-6a959bc4c0f1" />

 
*What to look for:* formatting **passed** (the line was still clean), and **Validate configuration** failed with `Reference to undeclared input variable` and Terraform's suggestion `Did you mean "student_name"?`, naming the file and line in `docker_network.segment`.
 
### 5. Beat 3: Nothing happens
 
Pushed an empty commit to `main`, then checked the run list.
 
**Screenshot 3: No run for the push to main**
 
<img width="1258" height="539" alt="SYS-350 Week 11 #3" src="https://github.com/user-attachments/assets/dd396196-f4fe-4d9f-82bd-f8523158a7b8" />

 
*What to look for:* the run list ends at "Fix variable name" on `cicd-enterprise`, with **no run** for "Does this trigger anything?". The push filter only watches `cicd-enterprise`, so a push to `main` creates no run at all, not even a red one.
 
### 6. Lesson 3: Self-hosted runner
 
```bash
cd ~/cicd-enterprise-build
REPO_URL=$(gh repo view --json url --jq .url)
RUNNER_TOKEN=$(gh api --method POST repos/{owner}/{repo}/actions/runners/registration-token --jq .token)
mkdir -p ~/actions-runner && cd ~/actions-runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
tar xzf actions-runner-linux-x64.tar.gz
./config.sh --url "$REPO_URL" --token "$RUNNER_TOKEN" --labels local
sudo ./svc.sh install
sudo ./svc.sh start
```
 
```text
Active: active (running)
2.338.2
cncs206  online  self-hosted,Linux,X64,local
```
 
The runner runs as a systemd service under my user, at version 2.338.2 (above the 2.327.1 minimum the lab gives for Node 24 actions).
 
**Screenshot 4: The runner registered and idle**
 
<img width="1256" height="524" alt="SYS-350 Week 11 #4" src="https://github.com/user-attachments/assets/53fcb900-a0d0-4b54-a4eb-9d5c06b95cb6" />

 
*What to look for:* Settings → Actions → Runners lists **cncs206** as **Idle**, with the labels `self-hosted`, `Linux`, `X64`, and **`local`**, the label the deploy job's `runs-on` matches.
 
### 7. Lesson 4: Plan and policy tests
 
Added `service-images.yaml` (the contract), `policies/check.sh`, and three steps to the `check` job: Plan (`terraform plan -out=tfplan` plus `terraform show -json tfplan > plan.json`), Upload plan artifact, and Policy tests.
 
**Screenshot 5: Green policy tests**
 
<img width="515" height="308" alt="SYS-350 Week 11 #5" src="https://github.com/user-attachments/assets/72ec197b-7ef6-4a3e-a248-fa7f05895b6a" />

 
*What to look for:* all five checks print `OK` for `msargent-win11`, `msargent-win2025`, `msargent-gitea`, and `msargent-apache` (devices and `NET_ADMIN`, `VERSION` matching the manifest, RAM and CPU floors, the 3389/tcp, 3389/udp, and 8006/tcp channels, and no `/dev/kvm` on the services), ending with **All policy checks passed.**
 
### 8. Beat 5: The broken config
 
One commit with three faults, none of them syntax errors:
 
1. Deleted the `/dev/kvm` `devices` block from `docker_container.windows`
2. Changed the win2025 profile to `version = "10"`
3. Set `memory_mb = 2048` on `msargent-win11` in tfvars
`terraform fmt -check` and `terraform validate` both passed locally before the push.
 
**Screenshot 6: The broken-config run, caught by policy**
 
<img width="491" height="317" alt="SYS-350 Week 11 #6" src="https://github.com/user-attachments/assets/62542893-0a75-45df-a9a7-f2e87ec2b976" />

 
*What to look for:* Format, Init, Validate, and **Plan all passed**, and **Policy tests** failed with `4 policy violation(s). Failing.`: `missing: /dev/kvm` on **both** Windows containers (the devices block belongs to the shared resource), `planned VERSION=10 but manifest win2025 is version: 2025`, and `msargent-win11: RAM_SIZE=2G (floor 4G)`. The checks that still passed print `OK`, so each violation names exactly what broke the contract.
 
Reverted with `git revert --no-edit HEAD`, which keeps the broken commit in history.
 
### 9. Lesson 5: Services lane, deploy, and smoke tests
 
Added `tests/smoke.sh`, `ci/github-services.tfvars`, the `services-test` job, and the `deploy` job (`runs-on: [self-hosted, local]`, `environment: enterprise-build`, checkout with `clean: false`, plan, apply, smoke, and evidence collection on failure).
 
**Screenshot 7: The first full deploy**
 
<img width="1256" height="666" alt="SYS-350 Week 11 #7" src="https://github.com/user-attachments/assets/4f62ceb3-c1d9-408a-af26-4a03864a844b" />

 
*What to look for:* run #8 with **check (10 s)**, **services-test (3 m 25 s)**, and **deploy (5 m 17 s)** all green. Deploy ran on cncs206 and created the 3 networks, 2 storage volumes, both Windows containers, gitea, and apache. The total of 8 m 49 s is the three jobs back to back with **no time waiting for approval**, which is how I found that the environment had no reviewer rule (see Troubleshooting).
 
After adding the `approve` job, run #9 opened an approval issue, waited for my comment, and then deployed.
 
**Screenshot 8: Smoke tests on the self-hosted runner**
 
<img width="1253" height="668" alt="SYS-350 Week 11 #8" src="https://github.com/user-attachments/assets/42791c4f-2ffd-4bcb-adaf-96f3560dbf6d" />

 
*What to look for:* the deploy job's **Smoke tests** step with an `== smoke:` section for each container: every one `stable for 60s`, gitea and apache answering on `127.0.0.1:3000` and `127.0.0.1:3001`, the Windows guests passing as a healthy first-boot install (or answering RDP once installed), and **All smoke tests passed.** This run's Plan reported **No changes**, because the stack was already running and the state persisted in the runner's workspace.
 
**Screenshot 9: The approval**
 
<img width="1254" height="662" alt="SYS-350 Week 11 #9" src="https://github.com/user-attachments/assets/6c30612d-5e6f-4c22-a4c1-41ffead18cf5" />

 
*What to look for:* the issue the `approve` job opened, "Approve deploy of f784463... to cncs206": `github-actions` notes the workflow is pending manual review with a link to the run, lists **@michael-D-S** as the required approver, then my **`approve`** comment, after which the issue closed and the deploy job started. Run #9 took 12 m 9 s instead of 8 m 49 s, and the difference is the time the gate held the deploy.
 
### 10. Lesson 6: Pull request
 
```bash
git checkout -b tidy-readme
# README.md added
git commit -m "Add a README"
git push -u origin tidy-readme
gh pr create --base cicd-enterprise --head tidy-readme --title "Add a README" --body "Lesson 6: PR gating test"
```
 
**Screenshot 10: The pull request run**
 
<img width="1259" height="660" alt="SYS-350 Week 11 #10" src="https://github.com/user-attachments/assets/b231c678-ec2a-4d97-ba41-e05034bbe84f" />

 
*What to look for:* run #10, **on: pull_request**, with **check** and **services-test** green and **approve** and **deploy** **skipped**. The PR was formatted, validated, planned, policy-tested, and its services lane ran, but `github.event_name` was `pull_request`, so nothing reached the approval issue or cncs206.
 
### 11. Beat 4: Queued forever
 
Stopped the runner service, merged the PR (a push to `cicd-enterprise`), and approved the new issue.
 
```bash
cd ~/actions-runner && sudo ./svc.sh stop
cd ~/cicd-enterprise-build && gh pr merge tidy-readme --merge
```
 
**Screenshot 11: Deploy waiting for a runner**
 
<img width="1271" height="635" alt="SYS-350 Week 11 #11" src="https://github.com/user-attachments/assets/e9510be1-e7cb-4f15-aba1-3a6dfbcaf87a" />

 
*What to look for:* the deploy job at **"Waiting for a runner to pick up this job..."** with no step logs, while check, services-test, and approve had already finished on GitHub's runners. The workflow was valid and approved; no online runner matched `[self-hosted, local]`. After `sudo ./svc.sh start`, the runner picked the job up and it finished green with **No changes**, since the PR only added a README.
 
### 12. Sabotage lab
 
**Fault:** added `stop_grace_period = 120`, an argument that does not exist on `docker_container`, to `docker_container.windows`.
**Prediction:** caught at **Apply**.
 
**Screenshot 12: Where the fault was actually caught**
 
<img width="1255" height="626" alt="SYS-350 Week 11 #12" src="https://github.com/user-attachments/assets/5efc398a-9108-46fb-a8c2-f942f834549d" />

 
*What to look for:* in the `check` job, **Check formatting** failed on `main.tf` with exit code 3, and Initialize, Validate, Plan, Upload plan artifact, and Policy tests were all skipped. The longer argument name broke the `=` alignment of its block, so `terraform fmt` rejected the layout before Validate could reject the argument. In the `services-test` job, which has no format step, **Apply test services** failed on the unsupported argument. `approve` and `deploy` were skipped, so nothing reached cncs206.
 
**Screenshot 13: The fix run**
 
<img width="1269" height="662" alt="SYS-350 Week 11 #13" src="https://github.com/user-attachments/assets/9aa3b5b7-6418-406e-8bbe-49010b313e54" />

 
*What to look for:* run #13, "Fix sabotage: remove stop_grace_period," with **check (11 s)**, **services-test (3 m 28 s)**, **approve (30 s)**, and **deploy (6 m 15 s)** all green. The 30-second approve job is the time between the issue opening and my `approve` comment.
 
---
 
## Final Workflow
 
The final `.github/workflows/cicd.yml` is in the repository. Its shape:
 
```text
on: push / pull_request to cicd-enterprise
env: TF_VAR_student_name = msargent
 
check          (ubuntu-latest)        fmt -> init -> validate -> plan + plan.json -> upload artifact -> policy tests
services-test  (ubuntu-latest)        init -> apply ci/github-services.tfvars -> smoke (services) -> destroy
approve        (ubuntu-latest)        needs check + services-test, push only, waits for an "approve" issue comment
deploy         ([self-hosted, local]) needs check + services-test + approve, push only:
                                      checkout (clean: false) -> init -> plan -> apply -> smoke (all)
```
 
---
 
## Project Files
 
| File | Purpose |
|------|---------|
| `main.tf` | Docker provider, variables with port validations, OS profiles, networks, gitea and apache, dockur volumes and Windows containers, outputs |
| `terraform.tfvars` | My services, VMs, ports 3000–3005, and `bind_ip = "127.0.0.1"` |
| `.github/workflows/cicd.yml` | The four-job pipeline |
| `service-images.yaml` | The contract the policy stage checks the plan against |
| `policies/check.sh` | Five bash + jq checks over `plan.json` |
| `tests/smoke.sh` | Stability, HTTP, and RDP-handshake smoke tests, with `all`, `vms`, or `services` modes |
| `ci/github-services.tfvars` | The `ci-` services lane for GitHub-hosted runners (`vms = {}`) |
| `README.md` | Added by the Lesson 6 pull request |
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| Lab's ports and names collided with Module 5 | Module 5's stack already used ports 3000–3008 and the `msargent-gitea` / `msargent-*-net` names. Destroyed it after it was graded, which also freed the RAM and about 136 GB of disk |
| PDF code lines cut off | Used the HTML version of the lab for every file |
| `gh auth login` never finished | Pressing Ctrl+C after "Failed opening a web browser" cancelled it. On a server with no browser, the login waits; entering the one-time code at github.com/login/device on another computer completes it |
| Runner showed `offline` right after starting | The API was queried 110 ms after the service started. It showed `online` a few seconds later |
| Deploy ran without stopping for approval | `gh api .../environments/enterprise-build` showed `"rules": []`. Re-running the PUT returned **HTTP 422: "Please ensure the billing plan supports the required reviewers protection rule."** Required reviewers on private repos need GitHub Enterprise; when the workflow ran, GitHub had auto-created the environment with no rules. Added the `approve` job with `trstringer/manual-approval@v1` |
| Run #9 still "in progress" long after approving | Not stuck: the deploy job's smoke tests watch each of the four containers for 60 s. It finished green in 12 m 9 s |
| `actions/upload-artifact@v4` "Node.js 20 is deprecated" warning | A GitHub notice that the action is forced onto Node 24. Harmless; kept the lab's `@v4` |
 
---
 
## What the Sabotage Taught Me
 
For my sabotage I added `stop_grace_period = 120` to the Windows container, which is an argument that `docker_container` does not support, and I predicted the pipeline would catch it at the Apply step. I was only partially correct. In the main `check` job, the error never made it to Apply: the **Check formatting** step flagged it first, because the new line broke the formatting of the block, and every step after it was skipped. My prediction only came true in the `services-test` job, which has no format step, so its **Apply test services** step was where the bad argument failed. This taught me that the pipeline catches syntax errors in a push well before anything is applied, since the format and validate stages run first and stop the job, and that the earliest check is usually the one that catches a mistake. Because both jobs failed, the approval and deploy jobs never ran, so the broken config never reached cncs206.
 
---
 
## Reflection
 
- The policy stage was the most valuable layer. The broken config passed format, validate, and plan, yet would have produced Windows guests with no hardware acceleration, the wrong edition, and too little RAM. Only a check that knows what the manifest promised could see that.
- Hitting the GitHub plan limit was a real-world lesson: a security requirement (private repo for a self-hosted runner) and a feature (required reviewers) conflicted on my plan. Reading the API's 422 error and GitHub's docs led to a replacement gate rather than weakening the security rule.
- A self-hosted runner is effectively my login on a shared server. Keeping the repo private, binding ports to 127.0.0.1, and prefixing every resource kept my pipeline from touching my partner's work.
- "Queued forever" and "no run at all" look similar but mean different things: one is a missing runner, the other a branch filter. Knowing which part of the system decides each one made them quick to diagnose.
- Persistent state on one runner works for a class, but a second runner would plan against an empty state and try to recreate everything. A remote backend with locking is the production answer.
---
 
## References
 
- GitHub. "Deployments and environments." https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- GitHub Community. "Required reviewers for environments option not available for my org which is a team account." https://github.com/orgs/community/discussions/170307
- GitHub. "About self-hosted runners." https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners
- GitHub. "Workflow syntax for GitHub Actions." https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
- GitHub. "GitHub CLI manual." https://cli.github.com/manual/
- trstringer. "manual-approval." https://github.com/trstringer/manual-approval
- dockur. "dockur/windows." https://github.com/dockur/windows
- HashiCorp. "hashicorp/setup-terraform." https://github.com/hashicorp/setup-terraform
- HashiCorp. "terraform show -json." https://developer.hashicorp.com/terraform/cli/commands/show
- Terraform Registry. "kreuzwerker/docker Provider." https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs
- jq. "jq Manual." https://jqlang.org/manual/
---
 
Tech Journal formatted with the assistance of Claude.ai
