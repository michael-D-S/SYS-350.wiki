# SYS-350 Module 9: Terraform CI/CD on GitHub Actions
 
**Student identifier:** msargent
**Repository (branch `cicd-floci`):** https://github.com/michael-D-S/SYS-350/tree/cicd-floci
**Lab folder:** [`cicd-lab/`](https://github.com/michael-D-S/SYS-350/tree/cicd-floci/cicd-lab) · **Workflow:** [`.github/workflows/cicd.yml`](https://github.com/michael-D-S/SYS-350/blob/cicd-floci/.github/workflows/cicd.yml)
 
---
 
## Overview
 
This lab moves Terraform from my terminal into a **GitHub Actions pipeline**. Every push to the `cicd-floci` branch starts a fresh Ubuntu VM on GitHub's servers, which checks formatting, validates, starts **floci** (the local AWS emulator) inside the job, plans, applies, verifies the deployment, and destroys it again. A pull request into `cicd-floci` runs the same checks and plan but deploys nothing.
 
The Terraform deploys three things against floci: an S3 bucket serving a two-page static site, a DynamoDB table, and a Lambda function with its IAM role.
 
The pipeline was built one step at a time, and five of the runs failed **on purpose** ("beats") so I could practice reading a red log.
 
| Lesson | What I did | Result |
|--------|-----------|--------|
| 2 | Created the `cicd-floci` branch and the Terraform project | Pushed, no workflow yet |
| 3 | Added the workflow (fmt + validate), tested the branch filter | Green; Beat 1 (formatting) and Beat 2 (undeclared variable) red |
| 4 | Started floci in the job and added Plan | Green; Beat 3 (missing `skip_` flag) red |
| 5 | Added Apply, Verify, and Destroy | Beat 4 (step order) and Beat 5 (missing `env:`) red, then fully green |
| 6 | Pull request from `update-greeting` into `cicd-floci`, then merged | PR run planned only; merge run deployed |
 
---
 
## Key Concepts
 
- **Workflow anatomy:** `on:` lists the trigger events, `jobs:` holds the jobs, `runs-on: ubuntu-latest` picks a fresh GitHub-hosted VM, and `steps:` run in order. A step either `uses:` a published action (checkout, setup-terraform) or `run:`s a shell command.
- **Branch filters:** `push.branches: [cicd-floci]` matches the branch being pushed to, and `pull_request.branches: [cicd-floci]` matches the branch a PR *merges into*. A push to any other branch starts no run at all.
- **floci inside the job:** floci starts as a `docker run` step, not a `services:` container, because service containers cannot mount `/var/run/docker.sock`, which floci's Lambda service needs. A health-wait loop turns startup time into a clear pass or fail.
- **Saved plans:** `terraform plan -out=tfplan` writes the plan to a file, and `terraform apply tfplan` applies exactly that plan.
- **Conditional steps:** `if: github.event_name == 'push'` makes Apply, Verify, and Destroy run on pushes only. On a pull request they are skipped, not failed.
- **Job-level `env:`:** each `run:` step is a new shell, so an `export` in one step is gone by the next. The `env:` block sets the credentials and `TF_VAR_student_name` for every step.
- **`TF_VAR_` variables:** `TF_VAR_student_name` supplies Terraform's `student_name` input *and* the shell variable used in the verify URL.
- **Ephemeral runners:** state lives on the runner's disk and disappears with the VM. That works because plan, apply, and destroy all happen in one job. Real pipelines use a remote state backend.
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| Project files at the repo root | Project files in `cicd-lab/`; workflow at `.github/workflows/cicd.yml` in the repo root | My repo's root is my home folder on cncs206, and the repo already holds other labs. `terraform fmt -check -recursive` at the root would also have checked every other lab's Terraform files |
| Steps run from the repo root | Added `defaults: run: working-directory: cicd-lab` to the job | Makes every `run:` step (fmt, init, validate, zip, plan, apply, verify, destroy) execute inside the lab folder. GitHub only reads workflows from `.github/workflows/` at the repo root, so that file stays at the root |
| `git add .` | Added each file by exact path | `.` at my repo root would include my SSH keys and other home-folder files |
| Lock file committed normally | `git add -f cicd-lab/.terraform.lock.hcl` | An older rule in my repo ignores lock files. The lab recommends committing it so every CI run uses the same provider version |
 
Everything else (the Terraform, the site and Lambda files, every workflow step, the triggers, and the `env:` values) is exactly as the lab gives it.
 
---
 
## Steps
 
### 1. Lesson 2: Branch and Terraform project
 
```bash
cd ~
git checkout main && git pull
git checkout -b cicd-floci
mkdir -p cicd-lab/site cicd-lab/lambda && cd cicd-lab
# main.tf, site/index.html, site/error.html, lambda/lambda_function.py, .gitignore
terraform fmt -check -recursive && echo "FORMAT OK"
terraform init -input=false
cd ~
git add cicd-lab/main.tf cicd-lab/.gitignore cicd-lab/site/index.html cicd-lab/site/error.html cicd-lab/lambda/lambda_function.py
git add -f cicd-lab/.terraform.lock.hcl
git commit -m "Terraform project: S3 site, DynamoDB, Lambda"
git push -u origin cicd-floci
```
 
`main.tf` points the AWS provider's `s3`, `dynamodb`, `lambda`, and `iam` endpoints at `http://localhost:4566` with dummy `test` credentials, the three `skip_` flags, and `s3_use_path_style = true`. Every resource name starts with `${var.student_name}-`, and `student_name` is validated against `^[a-z]{2,10}$`. `.gitignore` keeps `.terraform/`, state, `lambda.zip`, and `*.tfvars` out of git. There is no `lambda.zip` in the repo on purpose: CI builds it.
 
### 2. Lesson 3: First workflow and the branch filter
 
The first workflow had five steps: check out, set up Terraform, check formatting, initialize, and validate. It went green on its first push.
 
Then I tested the branch filter with two empty commits:
 
```bash
git checkout main
git commit --allow-empty -m "Does this trigger anything?"
git push origin main
git checkout cicd-floci
git commit --allow-empty -m "Now on the lab branch"
git push origin cicd-floci
```
 
**Screenshot 1: The branch filter in action**
 
<img width="1260" height="550" alt="SYS-350 Week 11 #1" src="https://github.com/user-attachments/assets/a2669fce-9588-41f7-b8a3-34736f1e9093" />

 
*What to look for:* two green runs, both on `cicd-floci`, and **no run** for "Does this trigger anything?", even though that commit was pushed to `main`. The push trigger only watches `cicd-floci`, so a push anywhere else starts nothing: not red, not green, just no run.
 
### 3. Beat 1: Formatting
 
I changed `bucket = "${var.student_name}-course-website"` to `bucket="${var.student_name}-course-website"` with no indent, then pushed.
 
**Screenshot 2: Red Check formatting step**
 
<img width="1261" height="660" alt="SYS-350 Week 11 #2" src="https://github.com/user-attachments/assets/a0ac8471-da15-4b89-b97b-cd3ae8965864" />

 
*What to look for:* the **Check formatting** step expanded, showing `terraform fmt -check -recursive` and then `main.tf`, the file that is not formatted. `Terraform exited with code 3` is `fmt -check`'s way of saying "files need formatting." Initialize and Validate show as skipped, because a job stops at its first failed step.
 
Fixed by running `terraform fmt` in `cicd-lab/` and pushing. The next run was green.
 
### 4. Beat 2: Undeclared variable
 
I changed one `var.student_name` to `var.student_nam` and pushed.
 
**Screenshot 3: Red Validate configuration step**
 
<img width="1259" height="685" alt="SYS-350 Week 11 #3" src="https://github.com/user-attachments/assets/0306b083-88a8-4789-95fe-c3bd5f35211a" />

 
*What to look for:* Check formatting **passed** this time (the syntax is still clean), and **Validate configuration** failed with `Reference to undeclared input variable`, pointing at **main.tf line 48** in `aws_s3_bucket.website`, with Terraform suggesting `Did you mean "student_name"?`.
 
Fixed the name and pushed. Green.
 
### 5. Lesson 4: floci in the pipeline and Plan
 
Added two steps after Validate: **Start floci** (`docker run` with the Docker socket mounted, then a 30-try health loop against `/_floci/health`) and **Plan** (`terraform plan -no-color -input=false -out=tfplan`). The run went green with `floci is healthy` and a plan of 9 resources to add.
 
### 6. Beat 3: Missing skip flag
 
I deleted `skip_requesting_account_id = true` from the provider block and pushed.
 
**Screenshot 4: Red Plan step with the STS error**
 
<img width="1265" height="690" alt="SYS-350 Week 11 #4" src="https://github.com/user-attachments/assets/74e8d107-5c72-47b7-86ce-28850e26264b" />

 
*What to look for:* everything through Start floci passed, and **Plan** failed with `Retrieving AWS account details: AWS account ID not previously found`. The three nested errors show where each lookup went: `iam:GetUser` returned a **404** from floci (because `iam` is in my endpoints), but **`STS: GetCallerIdentity` returned 403 `InvalidClientTokenId`**, because `sts` is *not* in my endpoints, so that call left floci and went to **real AWS**, which rejected the fake `test` key. The error points at the provider block on main.tf line 12.
 
Restored the line and pushed. Green.
 
### 7. Beat 4: Step ordering
 
Added the lab's four steps in the lab's draft order: **Apply**, then **Build Lambda package**, then **Verify S3 website** and **Verify DynamoDB and Lambda**.
 
**Screenshot 5: Red Apply step, missing lambda.zip**
 
<img width="1252" height="684" alt="SYS-350 Week 11 #5" src="https://github.com/user-attachments/assets/51c12b65-1ea8-4b96-91a1-9e7e094c61e6" />

 
*What to look for:* **Plan passed**, and **Apply** got partway: the IAM role, DynamoDB table, S3 bucket, versioning, website configuration, and both S3 objects were all created. Then `aws_lambda_function.api` (main.tf line 108) failed with `Error: reading ZIP file (./lambda.zip): open ./lambda.zip: no such file or directory`. Below it, **Build Lambda package** shows as skipped: the step that would have created the zip was scheduled *after* Apply and never ran. The Lambda resource has no `source_hash`, so at plan time `filename` is just a string, and the provider only opens the zip during apply.
 
Fixed by moving **Build Lambda package** above **Start floci**, so the zip exists before Plan and Apply need it.
 
### 8. Beat 5: Missing env block
 
With the order fixed, the run got past Apply and failed at verification.
 
**Screenshot 6: Red Verify S3 website step**
 
<img width="1256" height="686" alt="SYS-350 Week 11 #6" src="https://github.com/user-attachments/assets/8ef3db14-ec44-45f6-ab7b-1022e06fd0fd" />

 
*What to look for:* **Apply passed** and **Verify S3 website** failed with only `Process completed with exit code 1`. Nothing set `TF_VAR_student_name`, so Terraform fell back to the variable's default (`student`) and created `student-course-website`, but the shell had no default: the curl URL expanded to `http://localhost:4566/-course-website/index.html`, floci returned 404, and `curl -f` turned that into a failure. The next step would also have failed with `Unable to locate credentials`, because the AWS CLI reads credentials from the environment, not from `main.tf`.
 
Fixed by adding the job-level `env:` block (dummy AWS credentials, region, and `TF_VAR_student_name: student`), and added the final **Destroy** step in the same push.
 
### 9. The full green run
 
**Screenshot 7: Fully green run, all steps through Destroy**
 
<img width="1263" height="691" alt="SYS-350 Week 11 #7" src="https://github.com/user-attachments/assets/d023dbb1-bffa-4fdd-b2a7-48f6483adc8f" />

 
*What to look for:* run **#12** with every step green in 51 seconds: formatting, init, and validate, the Lambda package built before anything needs it, floci healthy, Plan writing `tfplan`, Apply consuming it, both Verify steps passing (the page contains `Hello from S3`, and the CLI lists the table and the function), and **Destroy** removing everything, on a VM that no longer exists a minute later.
 
### 10. Lesson 6: Pull request and merge
 
```bash
git checkout cicd-floci
git checkout -b update-greeting
# Changed only the <p> under the <h1> in site/index.html
git add cicd-lab/site/index.html
git commit -m "Reword the index page paragraph"
git push -u origin update-greeting
```
 
Opened pull request **#1** with **base `cicd-floci` ← compare `update-greeting`**. GitHub defaulted the base to `main`, which would have started no run, because the `pull_request` filter reads the target branch.
 
**Screenshot 8: The pull request run, plan only**
 
<img width="1265" height="691" alt="SYS-350 Week 11 #8" src="https://github.com/user-attachments/assets/858330be-7c21-4cef-8d1e-b05f3ccbb6e3" />

 
*What to look for:* run **#13** ("Back to pull request #1") with everything through **Plan** green, and **Apply, Verify S3 website, Verify DynamoDB and Lambda, and Destroy skipped** (grey icons, 0s). The event was `pull_request`, so `if: github.event_name == 'push'` was false. The change was checked and planned against a live floci, but nothing was deployed.
 
Merging the PR is a push to `cicd-floci`, which started a new run.
 
**Screenshot 9: The merge run, fully deployed**
 
<img width="1254" height="689" alt="SYS-350 Week 11 #9" src="https://github.com/user-attachments/assets/334b1cf2-de80-4f0d-a925-20885a07aec4" />

 
*What to look for:* run **#14**, "Merge pull request #1 from michael-D-S/update-greeting," green through **Destroy** in 57 seconds. This time Apply, both Verify steps, and Destroy ran, deploying the edited page. That's the gate working: plan on the PR, deploy on the merge.
 
---
 
## Final Workflow
 
```yaml
name: Terraform CI/CD
 
on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]
 
jobs:
  terraform:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: test
      AWS_SECRET_ACCESS_KEY: test
      AWS_DEFAULT_REGION: us-east-1
      TF_VAR_student_name: student
    # DEVIATION: the lab lives in cicd-lab/ because this repo's root is my
    # home folder. Every run: step executes from inside that folder.
    defaults:
      run:
        working-directory: cicd-lab
    steps:
      - name: Check out repository
        uses: actions/checkout@v7
 
      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4
 
      - name: Check formatting
        run: terraform fmt -check -recursive
 
      - name: Initialize
        run: terraform init -input=false
 
      - name: Validate configuration
        run: terraform validate -no-color
 
      - name: Build Lambda package
        run: cd lambda && zip ../lambda.zip lambda_function.py
 
      - name: Start floci
        run: |
          docker run -d --name floci -p 4566:4566 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -e FLOCI_SERVICES_UI_ENABLED=false \
            floci/floci:latest
          echo "Waiting for floci..."
          for i in $(seq 1 30); do
            if curl -sf http://localhost:4566/_floci/health > /dev/null; then
              echo "floci is healthy"
              exit 0
            fi
            sleep 2
          done
          echo "floci did not become healthy in time" >&2
          exit 1
 
      - name: Plan
        run: terraform plan -no-color -input=false -out=tfplan
 
      - name: Apply
        if: github.event_name == 'push'
        run: terraform apply -input=false -auto-approve tfplan
 
      - name: Verify S3 website
        if: github.event_name == 'push'
        run: |
          curl -sf "http://localhost:4566/${TF_VAR_student_name}-course-website/index.html" | grep "Hello from S3"
 
      - name: Verify DynamoDB and Lambda
        if: github.event_name == 'push'
        run: |
          aws dynamodb list-tables --endpoint-url http://localhost:4566
          aws lambda list-functions --endpoint-url http://localhost:4566
 
      - name: Destroy
        if: github.event_name == 'push'
        run: terraform destroy -input=false -auto-approve
```
 
---
 
## Project Files
 
On branch [`cicd-floci`](https://github.com/michael-D-S/SYS-350/tree/cicd-floci):
 
| File | Purpose |
|------|---------|
| `.github/workflows/cicd.yml` | The pipeline |
| `cicd-lab/main.tf` | Provider aimed at floci, the `student_name` variable, the S3 site, DynamoDB, IAM role, Lambda, and outputs |
| `cicd-lab/site/index.html`, `cicd-lab/site/error.html` | Pages uploaded to the S3 website |
| `cicd-lab/lambda/lambda_function.py` | Lambda handler (CI zips it into `lambda.zip`) |
| `cicd-lab/.gitignore` | Keeps `.terraform/`, state, `lambda.zip`, and `*.tfvars` out of git |
| `cicd-lab/.terraform.lock.hcl` | Pins the provider version for every CI run |
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| Lab expects the project at the repo root | My repo's root is my home folder and holds other labs. Put the project in `cicd-lab/` and set `defaults: run: working-directory: cicd-lab` |
| `git commit` reported "nothing added to commit" for the workflow | The command block had already run once and pushed the commit (`git log -- .github` showed it on `origin/cicd-floci`). Nothing was wrong |
| Lock file skipped by `git add` | An older `.gitignore` rule in the repo ignores lock files. Added it with `git add -f` |
| First PR compare page said "There isn't anything to compare" | Both dropdowns were set to `cicd-floci`. The compare side has to be `update-greeting` |
| GitHub defaulted the PR base to `main` | A PR into `main` matches no `pull_request` filter and would start no run. Changed the base to `cicd-floci` |
| Beats 1–5 | Deliberate failures, each covered in Steps with its screenshot |
 
---
 
## What the Failures Taught Me
 
The most useful habit from this lab was reading a red log from the failed step down to the first `Error:` line instead of guessing. Beat 3 showed why: the error listed three separate lookups, and only by reading each one could I see that the IAM call stayed on floci while the STS call escaped to real AWS. Beats 4 and 5 taught me that a pipeline is a dependency graph. A step that consumes something (the Lambda zip, an environment variable) fails in confusing ways if nothing earlier produces it, and the URL that "looked almost right" in Beat 5 was really a missing variable.
 
---
 
## Reflection
 
- A pipeline turns "it works on my machine" into a record. Every red and green mark sits on the commit that caused it, and none of the failures needed Terraform on my own machine to show up.
- The branch filters are easy to misread. The push filter reads the branch you push to, while the PR filter reads the branch you merge into. That is why the `main` push started nothing, and why the PR base had to be `cicd-floci`.
- Gating apply behind `github.event_name == 'push'` is a small version of how real teams protect production: plan on the pull request, deploy only after a merge.
- This lab gets away with things real pipelines cannot: state on a throwaway VM, credentials written in the YAML, and apply on every push. Real infrastructure needs a remote state backend, secrets or OIDC instead of keys in files, and protected branches.
---
 
## References
 
- GitHub. "Workflow syntax for GitHub Actions." https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
- GitHub. "Events that trigger workflows." https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows
- GitHub. "GitHub-hosted runners." https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners
- GitHub. "actions/checkout." https://github.com/actions/checkout
- HashiCorp. "hashicorp/setup-terraform." https://github.com/hashicorp/setup-terraform
- HashiCorp. "terraform fmt." https://developer.hashicorp.com/terraform/cli/commands/fmt
- HashiCorp. "terraform validate." https://developer.hashicorp.com/terraform/cli/commands/validate
- HashiCorp. "terraform plan." https://developer.hashicorp.com/terraform/cli/commands/plan
- HashiCorp. "AWS Provider." Terraform Registry. https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- floci. "Local AWS emulator." https://floci.io/
---
 
Tech Journal formatted with the assistance of Claude.ai
 