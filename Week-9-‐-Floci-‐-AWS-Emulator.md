# SYS-350 Module 8 Enrichment: Local AWS with floci
 
**Student identifier:** msargent
**Host:** cncs206 (shared with atolbert)
**Repository:** https://github.com/michael-D-S/SYS-350/tree/main/floci-lab
 
---
 
## Overview
 
This lab runs AWS services locally with **floci**, an AWS emulator that runs as a single Docker container. The standard `hashicorp/aws` Terraform provider talks to it as if it were real AWS, so the Terraform written here is the same code that would run against a real account, with no AWS account or cost.
 
One `main.tf` grew across Lessons 3–8 and ended up holding every resource in the module:
 
| Lesson | Service | What was built |
|--------|---------|----------------|
| 2 | floci | floci container started with Docker Compose |
| 3 | Provider | `hashicorp/aws` pointed at floci with dummy credentials |
| 4 | S3 | Bucket with versioning and static website hosting; two pages uploaded from `site/` |
| 5 | DynamoDB, Lambda, IAM | `CourseItems` table, `items-api` Python function, and its IAM trust role |
| 6 | EC2 | Amazon Linux 2023 instance with a security group and SSH key pair |
| 7 | RDS | PostgreSQL 16.3 database, queried with `psql` |
| 8 | EC2 + user_data | Second instance that installs and serves PHP on Apache at boot |
 
**Environment:** floci 2.3.0, Terraform with `hashicorp/aws v5.100.0`, AWS CLI 2.31.35, Docker Compose 2.40.3.
 
Because cncs206 is shared, floci's host ports were moved into my 3000–3012 range. See [Changes from the Lab Doc](#changes-from-the-lab-doc).
 
---
 
## Key Concepts
 
- **Emulator, same API:** floci implements the real AWS API on one port, so the provider only needs its `endpoints` pointed at floci. Everything else in the Terraform is unchanged from real AWS.
- **Dummy credentials:** `access_key`/`secret_key` are `test`, and the three `skip_*` flags stop the provider from contacting real AWS to validate them.
- **Path-style S3:** `s3_use_path_style = true` addresses buckets as `host/bucket/key`. Virtual-hosted style (`bucket.host`) needs DNS that does not exist locally.
- **Files on disk, not in HCL:** `aws_s3_object` uploads `site/*.html` with `source`, and `source_hash = filemd5(...)` makes Terraform detect edits to the files.
- **IAM trust policy:** the Lambda role's `assume_role_policy` allows `lambda.amazonaws.com` to assume it, and the function references the role's ARN from the resource instead of hardcoding it.
- **EC2 as containers:** floci runs each instance as a Docker container. `instance_type` is metadata only, and each instance publishes SSH on a host port.
- **RDS as real databases:** floci starts a real PostgreSQL container behind a proxy port. Creation is asynchronous (`creating` → `available`), just like AWS.
- **user_data bootstrapping:** a boot script installs packages, writes the app, and starts services. The instance container has no `systemctl`, so services start by absolute path.
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| floci API on host port `4566:4566` | `3009:4566` | cncs206 is shared with atolbert; floci's ports are fixed per host, so two students on the defaults would collide. My assigned range is 3000–3012, and 3000–3008 are already used by my Module 5 Docker services |
| RDS proxy on `7001:7001` | `3010:7001` | Same reason |
| EC2 SSH ports 2200–2299 | 3011–3012, via `FLOCI_SERVICES_EC2_SSH_PORT_RANGE_START/END` | Same reason. Two ports covers both instances (`web` and `php`) |
| Container named `floci`, child containers `floci-…` | `container_name: msargent-floci` and `FLOCI_DOCKER_RESOURCE_NAMESPACE=msargent` (children became `floci-aws-msargent-ec2-i-…`) | Keeps my containers distinct from anything atolbert runs |
| Provider endpoints `http://localhost:4566` | `http://localhost:3009` for all six | Follows from the port change. The rest of the provider block is unchanged |
| All AWS CLI and curl commands use `localhost:4566` | `localhost:3009` | Follows from the port change |
| psql connects on port 7001 | psql connects on port 3010 | Follows from the RDS port change |
| SSH with `-p 2200` | SSH with `-p 3011` | Follows from the SSH port range change |
| Lesson 6 applies the instance, then adds the key pair in a second apply | Added the key pair and `key_name` before the first apply | Same end state with one apply instead of two |
| `data "aws_ami" amazon_linux` | `data "aws_ami" "amazon_linux"` | The doc's version is missing the quotes around the data source name |
| `cd lambda && zip ../lambda.zip ...` | `(cd lambda && zip ../lambda.zip ...)` | The subshell returns to the project folder afterward |
 
`docker-compose.yml`:
 
```yaml
# DEVIATION: host ports moved into msargent's 3000-3012 range
name: msargent-floci
services:
  floci:
    image: floci/floci:latest
    container_name: msargent-floci
    ports:
      - "3009:4566"
      - "3010:7001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLOCI_SERVICES_UI_ENABLED=false
      - FLOCI_SERVICES_EC2_SSH_PORT_RANGE_START=3011
      - FLOCI_SERVICES_EC2_SSH_PORT_RANGE_END=3012
      - FLOCI_DOCKER_RESOURCE_NAMESPACE=msargent
```
 
---
 
## Steps
 
### 1. Prerequisites
 
Checked that my ports were free and which tools were missing:
 
```bash
ss -ltn | grep -E ":(3009|3010|3011|3012) "
which terraform aws zip ssh-keygen
docker compose version
```
 
`aws` and `zip` were missing. `snap` is not installed on cncs206, and the AWS CLI is available from apt on this Ubuntu release:
 
```bash
sudo apt install -y zip unzip
sudo apt install -y awscli
aws --version
```
 
```text
aws-cli/2.31.35 Python/3.14.4 Linux/7.0.0-30-generic source/x86_64.ubuntu.26
```
 
### 2. Lesson 2: Start floci
 
```bash
mkdir -p ~/floci-lab && cd ~/floci-lab
# docker-compose.yml shown above
docker compose up -d
curl -s http://localhost:3009/_floci/health | python3 -m json.tool
```
 
```text
✔ Network msargent-floci_default  Created
✔ Container msargent-floci        Started
{
    "version": "2.3.0",
    "services": {
        "s3": "running",
        "dynamodb": "running",
        "lambda": "running",
        "iam": "running",
        "rds": "running",
        ...
```
 
### 3. Lesson 3: Provider configuration
 
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
 
provider "aws" {
  region = "us-east-1"
 
  endpoints {
    s3       = "http://localhost:3009"
    dynamodb = "http://localhost:3009"
    lambda   = "http://localhost:3009"
    iam      = "http://localhost:3009"
    ec2      = "http://localhost:3009"   # added in Lesson 6
    rds      = "http://localhost:3009"   # added in Lesson 7
  }
 
  access_key = "test"
  secret_key = "test"
 
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true
 
  s3_use_path_style = true
}
```
 
`terraform init` installed `hashicorp/aws v5.100.0`.
 
### 4. Lesson 4: S3 static website
 
Created `site/index.html` and `site/error.html`, then added the bucket, versioning, website configuration, and two `aws_s3_object` uploads (each with `source`, `source_hash = filemd5(...)`, and `content_type = "text/html"`).
 
```bash
terraform apply -auto-approve
terraform state list | grep aws_s3_object
curl http://localhost:3009/my-course-website/index.html
curl http://localhost:3009/my-course-website/error.html
curl -H "Host: my-course-website.s3.amazonaws.com" http://localhost:3009/
```
 
```text
Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
aws_s3_object.error
aws_s3_object.index
<h1>Hello from S3!</h1> ...
<h1>404 - Page Not Found</h1> ...
<ListBucketResult ...><Key>error.html</Key>...<Key>index.html</Key>...</ListBucketResult>
```
 
The virtual-hosted request through the S3 API endpoint returned a bucket listing rather than the index page, which still confirms the `Host` header resolved to the right bucket.
 
### 5. Lesson 5: DynamoDB, Lambda, IAM
 
```bash
mkdir -p lambda
# lambda/lambda_function.py defines lambda_handler(event, context)
(cd lambda && zip ../lambda.zip lambda_function.py)
```
 
Added `aws_dynamodb_table.items` (`CourseItems`, `PAY_PER_REQUEST`, hash key `id` of type `S`), `aws_iam_role.lambda` (trust policy for `lambda.amazonaws.com`), and `aws_lambda_function.api` (`items-api`, `python3.12`, handler `lambda_function.lambda_handler`, `role = aws_iam_role.lambda.arn`).
 
```bash
terraform apply -auto-approve
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
aws dynamodb list-tables --endpoint-url http://localhost:3009
aws lambda list-functions --endpoint-url http://localhost:3009 \
  --query "Functions[].[FunctionName,Runtime,Handler]" --output table
```
 
```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
{ "TableNames": [ "CourseItems" ] }
|  items-api|  python3.12 |  lambda_function.lambda_handler   |
```
 
### 6. Lesson 6: EC2 instance
 
Added the `ec2` endpoint, generated a throwaway key, and added the AMI lookup, security group, key pair, and instance:
 
```bash
ssh-keygen -t ed25519 -f lab-key -N ""
terraform apply -auto-approve
terraform state show aws_instance.web | grep -E "instance_state|private_ip"
docker ps --format "{{.Names}}  {{.Status}}  {{.Ports}}" | grep ec2-i-
```
 
```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
    instance_state = "running"
floci-aws-msargent-ec2-i-5e52127b24a8be8e0  Up 7 seconds  0.0.0.0:3011->22/tcp
```
 
The instance's SSH came up on **3011**, the first port in my custom range.
 
```bash
ssh -i lab-key -o UserKnownHostsFile=/dev/null -p 3011 root@localhost
cat /etc/hostname
cat /etc/os-release | head -2
```
 
```text
7defab9e07c6
NAME="Amazon Linux"
VERSION="2023"
```
 
See [Screenshot 1](#screenshot-1-ssh-into-the-ec2-instance).
 
### 7. Lesson 7: RDS PostgreSQL
 
Added the `rds` endpoint, `aws_db_instance.postgres` (`student-postgres`, postgres 16.3, `db.t3.micro`, 20 GB, `appdb`, `skip_final_snapshot = true`), and the `db_endpoint` output.
 
```bash
terraform apply -auto-approve
aws rds describe-db-instances --endpoint-url http://localhost:3009 \
  --query "DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,Engine,EngineVersion]" --output table
terraform output db_endpoint
```
 
```text
|  student-postgres |  available |  postgres |  16.3  |
"172.25.0.2:7001"
```
 
`db_endpoint` reports floci's own container address on its Docker network. From the host, the database is reached through my **3010** mapping:
 
```bash
docker run --rm -i --network host postgres:16-alpine \
  psql -e "host=127.0.0.1 port=3010 user=admin dbname=appdb password=StudentPass123!" <<'SQL'
CREATE TABLE students (id SERIAL PRIMARY KEY, name VARCHAR(50), enrolled DATE DEFAULT CURRENT_DATE);
INSERT INTO students (name) VALUES ('Alice'), ('Bob');
SELECT * FROM students;
SQL
```
 
```text
CREATE TABLE
INSERT 0 2
 id | name  |  enrolled
----+-------+------------
  1 | Alice | 2026-10-26
  2 | Bob   | 2026-10-26
(2 rows)
```
 
See [Screenshot 2](#screenshot-2-rds-postgresql-queries).
 
### 8. Lesson 8: PHP + Apache on EC2
 
Added `aws_instance.php` with the lab's `user_data`: `dnf install -y httpd php php-mysqlnd`, write `/var/www/html/index.php`, start `/usr/sbin/php-fpm`, move Apache to `Listen 8080`, start `/usr/sbin/httpd`, and write the `/tmp/php-ready` marker.
 
```bash
terraform apply -auto-approve
docker ps --format "{{.Names}}  {{.Status}}  {{.Ports}}" | grep ec2-i-
```
 
```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
floci-aws-msargent-ec2-i-22b776ea2d4f4f2f1  Up 9 seconds   0.0.0.0:3012->22/tcp
floci-aws-msargent-ec2-i-5e52127b24a8be8e0  Up 10 minutes  0.0.0.0:3011->22/tcp
```
 
After about a minute:
 
```bash
docker exec floci-aws-msargent-ec2-i-22b776ea2d4f4f2f1 cat /tmp/php-ready
docker exec floci-aws-msargent-ec2-i-22b776ea2d4f4f2f1 curl -s http://localhost:8080/
```
 
```text
PHP-APP-READY
<h1>Hello from PHP 8.5.12 on Apache</h1>
```
 
See [Screenshot 3](#screenshot-3-php--apache-via-user_data).
 
---
 
## Verification
 
| Check | Command | Result |
|-------|---------|--------|
| floci health | `curl http://localhost:3009/_floci/health \| python3 -m json.tool` | All services `running` |
| DynamoDB | `aws dynamodb list-tables --endpoint-url http://localhost:3009` | `CourseItems` |
| S3 objects | `terraform state list \| grep aws_s3_object` | `aws_s3_object.error`, `aws_s3_object.index` |
| S3 page | `curl http://localhost:3009/my-course-website/index.html` | `Hello from S3!` |
| RDS | `aws rds describe-db-instances --endpoint-url http://localhost:3009` | `student-postgres`, `available` |
| PHP page | `curl -s http://localhost:8080/` inside the PHP instance | `Hello from PHP 8.5.12 on Apache` |
| All lessons in state | `terraform state list` | 13 resources + the AMI data source |
 
```text
data.aws_ami.amazon_linux
aws_db_instance.postgres
aws_dynamodb_table.items
aws_iam_role.lambda
aws_instance.php
aws_instance.web
aws_key_pair.lab
aws_lambda_function.api
aws_s3_bucket.website
aws_s3_bucket_versioning.website
aws_s3_bucket_website_configuration.website
aws_s3_object.error
aws_s3_object.index
aws_security_group.web
```
 
See Screenshots [4](#screenshot-4-floci-health), [5](#screenshot-5-dynamodb-table-and-s3-objects), [6](#screenshot-6-rds-instance), and [7](#screenshot-7-terraform-state).
 
<!-- Screenshot 2: DynamoDB list-tables, S3 objects in state, S3 index page -->
<!-- Screenshot 4: terraform state list -->
 
---
 
## Cleanup
 
```bash
terraform destroy -auto-approve
terraform state list
docker ps --format "{{.Names}}" | grep -E "msargent-ec2-i-|postgres"
aws rds describe-db-instances --endpoint-url http://localhost:3009 --query "DBInstances[].DBInstanceIdentifier"
aws ec2 describe-instances --endpoint-url http://localhost:3009 \
  --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table
```
 
```text
Destroy complete! Resources: 13 destroyed.
[]
|  i-22b776ea2d4f4f2f1 |  terminated  |
|  i-5e52127b24a8be8e0 |  terminated  |
```
 
State is empty, no EC2 or database containers remain, RDS lists nothing, and both instances show `terminated` (floci keeps terminated instances listed, as AWS does for a while). See [Screenshot 8](#screenshot-8-destroy-and-cleanup).
 
Finally, stopped floci to free ports 3009–3012:
 
```bash
docker compose down
```
 
---
 
## Project Files
 
In [`floci-lab/`](https://github.com/michael-D-S/SYS-350/tree/main/floci-lab):
 
| File | Purpose |
|------|---------|
| `main.tf` | Provider with all six endpoints and every resource from Lessons 4–8 |
| `docker-compose.yml` | floci with my port changes |
| `site/index.html`, `site/error.html` | Pages uploaded to the S3 website |
| `lambda/lambda_function.py`, `lambda.zip` | Lambda handler and its deployment package |
| `.gitignore` | Keeps Terraform state, `.terraform/`, and the `lab-key` pair out of Git |
 
Not committed: `lab-key` (private SSH key), `terraform.tfstate` (contains the database password), and `.terraform.lock.hcl` (ignored by an existing rule in the repository).
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| Shared host and fixed floci ports | floci's API, RDS proxy, and EC2 SSH ports are fixed per host. Moved them to 3009–3012 with port mappings and floci's `FLOCI_SERVICES_EC2_SSH_PORT_RANGE_START/END`, and prefixed child containers with `FLOCI_DOCKER_RESOURCE_NAMESPACE` |
| `aws` and `zip` not installed; `snap: command not found` | Installed `zip` and `awscli` from apt instead of the snap |
| HashiCorp apt repository `NO_PUBKEY` warning | The Terraform repo's signing key changed. Only affects Terraform updates; the installed Terraform worked. Left alone on the shared host |
| apt reported a pending kernel upgrade and deferred service restarts | Did not reboot or restart services, since that would interrupt both students' VMs and containers |
| SSH to the first instance: `Connection reset by peer` | sshd inside the instance was still starting (the container was 7 seconds old). Confirmed `/usr/sbin/sshd` existed with `docker exec`, then the retry worked |
| RDS apply interrupted with Ctrl+C during the `creating` wait | floci finished creating the database (`available`), but Terraform marked it `(tainted)`. A normal apply would have destroyed and recreated it, which the lab warns causes errors. Ran `terraform untaint aws_db_instance.postgres`, then an apply showed 0 changes and wrote the output |
| `You must specify a region` from the AWS CLI | The `export` of the dummy credentials and region did not survive a new terminal session. Re-exported them |
| `db_endpoint` shows `172.25.0.2:7001`, not `localhost:7001` | floci reports its own address on its Docker network. Connected through the host mapping on 3010 instead |
| Terminal stopped echoing typed text after `describe-db-instances` | The AWS CLI piped the long output through a pager. `stty sane` restored echo, and `export AWS_PAGER=""` stopped the pager |
| S3 virtual-hosted request returned a bucket listing | Requests through floci's S3 API endpoint list the bucket at the root rather than serving the index document |
 
---
 
## Reflection
 
- The Terraform here is real AWS Terraform. Only the provider's `endpoints` and credentials point it at floci, so the S3, Lambda, EC2, and RDS resources would work unchanged against an AWS account.
- Running on a shared server meant reading floci's documentation for its port settings instead of using the lab's defaults. Every port floci opens on the host turned out to be configurable, so the whole lab ran inside my assigned range without affecting my partner.
- Asynchronous resources need patience. Interrupting the RDS wait left a database that was fine in floci but tainted in Terraform. Checking actual state before re-applying, then untainting, avoided a destroy-and-recreate.
- floci's EC2 instances are containers, which made the lessons fast but exposed real differences from AWS: the login user is `root`, there is no `systemctl`, and the metadata proxy holds port 80 so Apache moved to 8080.
- `user_data` is how production instances configure themselves. Writing a marker file at the end of the script made it easy to tell when bootstrapping had finished.
---
 
## Screenshots
 
| # | Shows | Rubric item |
|---|-------|-------------|
| 1 | SSH login to the `web` instance on port 3011, showing Amazon Linux 2023 | EC2 Instances (Lesson 6) |
| 2 | `psql` through port 3010: CREATE TABLE, INSERT, SELECT | RDS Database (Lesson 7) |
| 3 | `/tmp/php-ready` marker and the "Hello from PHP 8.5.12 on Apache" page | PHP + Apache with user_data (Lesson 8) |
| 4 | `curl http://localhost:3009/_floci/health \| python3 -m json.tool` | floci Installation; Service Verification |
| 5 | `aws dynamodb list-tables`, `terraform state list \| grep aws_s3_object`, and the S3 index page | DynamoDB; S3; Service Verification |
| 6 | `aws rds describe-db-instances` showing `student-postgres` available | RDS Database; Service Verification |
| 7 | `terraform state list` with resources from every lesson | Cumulative Configuration |
| 8 | `terraform destroy` and the cleanup checks | Cumulative Configuration and Cleanup |
 
### Screenshot 1: SSH into the EC2 instance
 
<img width="598" height="266" alt="SYS-350 Week 9 - Floci - AWS Emulator 1" src="https://github.com/user-attachments/assets/05b38a6a-c9a2-4d6f-8741-a8a28fb6196a" />

 
### Screenshot 2: RDS PostgreSQL queries
 
<img width="577" height="472" alt="SYS-350 Week 9 - Floci - AWS Emulator 2" src="https://github.com/user-attachments/assets/77a90026-7b2e-4a06-9c21-8164d12e6705" />

 
### Screenshot 3: PHP + Apache via user_data
 
<img width="1083" height="115" alt="SYS-350 Week 9 - Floci - AWS Emulator 3" src="https://github.com/user-attachments/assets/83e20d80-e4fd-47c0-97da-f671e24d3385" />

 
### Screenshot 4: floci health
 
<img width="562" height="743" alt="SYS-350 Week 9 - Floci - AWS Emulator 4 5" src="https://github.com/user-attachments/assets/79924f2b-6ed7-4793-8500-cbd47bfdcb02" />


<img width="503" height="743" alt="SYS-350 Week 9 - Floci - AWS Emulator 4" src="https://github.com/user-attachments/assets/4e7371d2-07fd-4898-8beb-6f370cdf021e" />

 
### Screenshot 5: DynamoDB table and S3 objects
 
<img width="549" height="212" alt="SYS-350 Week 9 - Floci - AWS Emulator 5" src="https://github.com/user-attachments/assets/fe03cf5d-6ead-4537-b576-639b2a1d7034" />

 
### Screenshot 6: RDS instance
 
<img width="572" height="743" alt="SYS-350 Week 9 - Floci - AWS Emulator 6" src="https://github.com/user-attachments/assets/e5c61a3d-4496-4eb3-a86d-ebe390c1113d" />

### Screenshot 7: Terraform state
 
<img width="317" height="185" alt="SYS-350 Week 9 - Floci - AWS Emulator 7" src="https://github.com/user-attachments/assets/ec402a36-917a-4084-a587-5bf20bb90352" />

 
### Screenshot 8: Destroy and cleanup
 
<img width="849" height="197" alt="SYS-350 Week 9 - Floci - AWS Emulator 8" src="https://github.com/user-attachments/assets/c2699eeb-cc26-4c3c-863a-d1874ac01a8b" />

 
---
 
## References
 
- floci. "Local AWS emulator." https://floci.io/
- floci. "Ports." https://floci.io/floci/configuration/ports/
- floci. "Environment Variables Reference." https://floci.io/floci/configuration/environment-variables/
- floci. "floci/floci Image." Docker Hub. https://hub.docker.com/r/floci/floci
- HashiCorp. "AWS Provider." Terraform Registry. https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- HashiCorp. "Resource Syntax." https://developer.hashicorp.com/terraform/language/resources/syntax
- HashiCorp. "terraform untaint." https://developer.hashicorp.com/terraform/cli/commands/untaint
- Amazon Web Services. "AWS CLI Command Reference." https://docs.aws.amazon.com/cli/latest/
---
 
Tech Journal formatted with the assistance of Claude.ai
 