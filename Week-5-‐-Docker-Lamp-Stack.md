# SYS-350 Module 4: Docker with Terraform
 
**Student identifier:** msargent
**Host:** cncs206 (shared with another student)
 
---
 
## Overview
 
This lab takes a working LAMP stack (MySQL + PHP/Apache) built with Docker Compose and converts it to Terraform using the `kreuzwerker/docker` provider. Once it works with one web container, I scale it to ten by changing a single variable, then scale back and destroy everything.
 
**Environment:** Docker with Compose, Terraform v1.16.2, `kreuzwerker/docker` provider v4.6.0, web port 8081.
 
Screenshots are in the [Screenshots](#screenshots) section near the end.
 
---
 
## Key Concepts
 
- **Compose vs. Terraform:** Compose is flat YAML with no state. Terraform uses HCL blocks, tracks state, and previews changes with `plan`.
- **Student prefix:** every resource name includes `var.student_name`, so two students on one server never collide.
- **`count`:** creates N copies of a resource. `count.index` gives each copy a unique name and port (`8081 + index`).
- **`count` vs. `for_each`:** `count` suits identical replicas. `for_each` keys instances by map/set, so removing one only destroys that one.
| Docker Compose | Terraform |
|----------------|-----------|
| `services.*.image` | `docker_image` |
| `services.*` (container) | `docker_container` |
| `environment` (map) | `env` (list of `"KEY=val"`) |
| `ports: "8080:80"` | `ports { internal, external }` |
| `volumes` | `volumes { ... }` and `docker_volume` |
| `depends_on` | `depends_on` |
| `networks` | `docker_network` + `networks_advanced` |
| `build` | `docker_image` with a `build` block |
 
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| Use `/home/cncs-sysadmin/sys-350/web_resources/docker/...` and copy from an existing `lamp-stack/` | Built the project in `~/terraform/terraform-lamp/` and wrote the app files by hand | That path does not exist on this host, and the `scp lamp-stack.zip` step had no source |
| Web port 8080 | Used 8081 | 8080 is already used by my existing `msargent-web-server` container |
| `unix: /var/run/docker.sock` | `unix:///var/run/docker.sock` | The PDF text had dropped characters |
| `version = " > 3.0"` | `version = ">= 3.0"` | Valid constraint syntax (resolved to v4.6.0) |
| `docker ps -filter`, `curl http: /localhost` | `--filter`, `http://localhost` | Dropped characters in the PDF |
| PHP `$pdo >query` etc. | `$pdo->query` etc. | The `->` operator was lost in the PDF |
| Plan shows 5 resources | Plan showed 6 | Terraform counts the MySQL and web images separately |
 
---
 
## Steps
 
### 1. Check the shared host
 
```bash
docker ps -a
docker network ls
docker volume ls
sudo ss -tlnp | grep -E ':808[0-9]'
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080
```
 
My own `msargent-web-server` from Module 2 was serving on 8080 (HTTP 200), so I used 8081 for this lab. The other student had nothing running.
 
### 2. Create the project and application files
 
```bash
mkdir -p ~/terraform/terraform-lamp/db ~/terraform/terraform-lamp/php/src
cd ~/terraform/terraform-lamp
```
 
**db/init.sql**
 
```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
 
INSERT INTO users (name) VALUES ('Alice'), ('Bob');
```
 
**php/Dockerfile**
 
```dockerfile
FROM php:8.2-apache
 
RUN docker-php-ext-install pdo_mysql mysqli
 
COPY src/ /var/www/html/
 
RUN chown -R www-data:www-data /var/www/html
```
 
**php/src/index.php**
 
```php
<?php
$host = getenv('DB_HOST');
$user = getenv('DB_USER');
$pass = getenv('DB_PASSWORD');
$db = getenv('DB_NAME');
 
try {
    $pdo = new PDO("mysql:host=$host;dbname=$db", $user, $pass);
    echo "Connected to MySQL successfully!<br>";
    $stmt = $pdo->query("SELECT NOW() as db_time");
    $row = $stmt->fetch();
    echo "Current DB time: " . $row['db_time'];
} catch (PDOException $e) {
    die("Connection failed: " . $e->getMessage());
}
?>
```
 
### 3. Baseline with Docker Compose (Lesson 1)
 
I wrote a `docker-compose.yml` from the module's listing (with `"8081:80"` instead of `"8080:80"`), then ran:
 
```bash
docker compose up -d
docker compose ps
curl http://localhost:8081
```
 
Both containers came up and `curl` returned "Connected to MySQL successfully!" with a timestamp. Then I removed the Compose version before converting:
 
```bash
docker compose down
rm docker-compose.yml
```
 
The first `up` failed during the image build with `adding interface ... to bridge docker0 failed: Device does not exist`. See Troubleshooting.
 
### 4. Write the Terraform configuration
 
**main.tf**
 
```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = ">= 3.0"
    }
  }
}
 
provider "docker" {
  host = "unix:///var/run/docker.sock"
}
 
resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network"
  driver = "bridge"
}
 
resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data"
}
 
resource "docker_image" "mysql" {
  name = "mysql:8.0"
}
 
resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id
 
  env = [
    "MYSQL_ROOT_PASSWORD=${var.mysql_root_password}",
    "MYSQL_DATABASE=${var.mysql_database}",
    "MYSQL_USER=${var.mysql_user}",
    "MYSQL_PASSWORD=${var.mysql_password}",
  ]
 
  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }
 
  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }
 
  networks_advanced {
    name = docker_network.lamp_network.name
  }
}
 
resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}
 
resource "docker_container" "web" {
  count = var.web_count
  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id
 
  ports {
    internal = 80
    external = var.web_port + count.index
  }
 
  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }
 
  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]
 
  networks_advanced {
    name = docker_network.lamp_network.name
  }
 
  depends_on = [docker_container.db]
}
```
 
**variables.tf**
 
```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
 
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
 
variable "web_port" {
  description = "Host port for the web server"
  type        = number
  default     = 8080
}
 
variable "mysql_root_password" {
  description = "MySQL root password"
  type        = string
  default     = "rootpassword"
  sensitive   = true
}
 
variable "mysql_database" {
  description = "MySQL database name"
  type        = string
  default     = "myapp"
}
 
variable "mysql_user" {
  description = "MySQL application user"
  type        = string
  default     = "appuser"
}
 
variable "mysql_password" {
  description = "MySQL application password"
  type        = string
  default     = "apppassword"
  sensitive   = true
}
 
variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```
 
**outputs.tf**
 
```hcl
output "web_urls" {
  description = "URLs for all web containers"
  value = [
    for i in range(var.web_count) :
    "http://localhost:${var.web_port + i}"
  ]
}
 
output "container_names" {
  description = "Names of all web containers"
  value       = docker_container.web[*].name
}
```
 
**terraform.tfvars** (not committed to Git)
 
```hcl
student_name = "msargent"
web_port     = 8081
```
 
**.gitignore**
 
```text
terraform.tfvars
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
```
 
### 5. Deploy with one web container
 
```bash
terraform init
terraform plan
terraform apply
docker ps --filter "name=msargent"
curl http://localhost:8081
```
 
`init` installed `kreuzwerker/docker` v4.6.0. The plan showed **6 to add**: network, volume, MySQL image, web image, `db` container, and `web[0]`. After apply, `msargent-db` and `msargent-web-0` were running and `curl` returned "Connected to MySQL successfully!".
 
### 6. Scale to 10
 
Added `web_count = 10` to `terraform.tfvars`, then:
 
```bash
terraform plan
terraform apply
docker ps --filter "name=msargent-web"
for port in $(seq 8081 8090); do curl -s http://localhost:$port | head -1; echo; done
```
 
The plan showed **9 to add** (`web-1` through `web-9`, ports 8082 to 8090) with `web-0` untouched. All ten containers ran and all ten ports returned the same successful MySQL response.
 
### 7. Scale back to 1
 
Removed the `web_count` line (falling back to the default of 1), then:
 
```bash
terraform plan
terraform apply
docker ps --filter "name=msargent"
```
 
The plan showed **9 to destroy** ("index is out of range for count"), with `web-0` and the database untouched. Afterward only `msargent-web-0` and `msargent-db` remained from the stack.
 
### 8. Destroy
 
```bash
terraform destroy
docker ps --filter "name=msargent"
docker volume ls
docker network ls
```
 
Destroy removed all 6 resources. The lab's containers, network, and `msargent-db-data` volume were gone, and only my earlier `msargent-web-server`, `msargent-nginx-html`, and `msargent-sys350-lan` remained. One leftover volume, `terraform-lamp_db_data`, came from the Compose baseline (`docker compose down` keeps named volumes), which Terraform never managed. I removed it with `docker volume rm terraform-lamp_db_data`.
 
---
 
## Screenshots
 
### Compose baseline (Lesson 1)
 
<img width="1267" height="538" alt="Week 5 SYS-350 evidence #1" src="https://github.com/user-attachments/assets/8af8cc6e-8fd7-4a10-ac79-2dfbdd1017b0" />
 
`docker compose ps` and `curl http://localhost:8081` showing both containers up and the PHP app connected to MySQL.
 
### Terraform init and plan
 
<img width="848" height="742" alt="Week 5 SYS-350 evidence #2 Terraform plan pt1" src="https://github.com/user-attachments/assets/09ad0242-70a2-4413-af78-dd8e3743c597" />
 
<img width="574" height="707" alt="Week 5 SYS-350 evidence #2 Terraform plan pt2" src="https://github.com/user-attachments/assets/dd2497a2-3437-471c-a49a-3dfbf18550ae" />

<img width="486" height="683" alt="Week 5 SYS-350 evidence #2 Terraform plan pt3" src="https://github.com/user-attachments/assets/903744c7-b99d-4376-892c-743018159747" />

`terraform init` followed by `terraform plan` for the single-container stack: 6 resources to add.
 
### Deployed with one web container
 
<img width="791" height="95" alt="Week 5 SYS-350 evidence #2 curl" src="https://github.com/user-attachments/assets/175ea6bd-c828-4d1e-a43e-35fd6f49bb93" />

`docker ps --filter "name=msargent"` and `curl` after `terraform apply`, showing `msargent-db` and `msargent-web-0` working.
 
### Scaled to 10
 
<img width="796" height="298" alt="Week 5 SYS-350 evidence #2 10 web continers" src="https://github.com/user-attachments/assets/191339e7-e64b-40e5-adf8-62ff43960592" />
 
All ten `msargent-web-*` containers on ports 8081 to 8090, and the port loop showing every one connecting to MySQL.
 
### Scaled back to 1
 
<img width="637" height="144" alt="Week 5 SYS-350 evidence #2 10 web continer-removal" src="https://github.com/user-attachments/assets/7dade207-d45e-4efb-bea2-f9aae98bf300" />
 
The plan destroying `web-1` through `web-9`, and `docker ps` showing only `msargent-web-0` and `msargent-db` left.
 
### Cleanup
 
<img width="768" height="167" alt="Week 5 SYS-350 evidence Final deliverable" src="https://github.com/user-attachments/assets/f070cd84-4d03-4d2e-8863-66e229fb7dc4" />

`docker ps`, `docker volume ls`, and `docker network ls` after `terraform destroy`, showing the lab's containers and network are gone. The `terraform-lamp_db_data` volume in this output is the leftover from the Compose baseline, removed afterward.
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| Doc's project path and `lamp-stack.zip` do not exist | Built the project in `~/terraform/terraform-lamp/` and wrote the `db/` and `php/` files by hand from the module text |
| Port 8080 already in use | My Module 2 container was on it. Used 8081 |
| Build failed: `adding interface ... to bridge docker0 failed: Device does not exist` | The `docker0` device was missing even though Docker still listed a `bridge` network. Restarted the Docker daemon, which recreated it. Restarting stops every container without a restart policy, so I ran `docker start msargent-web-server` afterward |
| Doc listed 5 resources, plan showed 6 | The two images count as separate resources |
| Leftover `terraform-lamp_db_data` volume | Created by the Compose baseline and not managed by Terraform. Use `docker compose down -v` or `docker volume rm` |
| PDF text had dropped characters (`->`, `://`, `--`) | Corrected these when writing the files |
 
---
 
## Reflection
 
- Checking the host first (`docker ps -a`, the port test) avoided a port collision with my own existing container.
- Converting Compose to Terraform is mostly mechanical, but Terraform is more explicit: it pulls images as separate resources, uses a list for `env`, and needs each dependency declared.
- Scaling with `count` was one variable change. The plan let me confirm that only the new containers were added, and later that only `web-1` to `web-9` were removed, without touching `web-0` or the database.
- Compose and Terraform each keep their own record of what they created, so cleaning up one does not clean up the other's leftovers.
- The `docker0` failure was a host problem, not a configuration problem. The daemon logs and `ip link` showed the difference.
---
 
## References
 
- Docker. "Docker Compose Overview." https://docs.docker.com/compose/
- Docker. "Dockerfile Reference." https://docs.docker.com/engine/reference/builder/
- Terraform Registry. "kreuzwerker/docker Provider Documentation." https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs
- HashiCorp. "Input Variables." https://developer.hashicorp.com/terraform/language/values/variables
- HashiCorp. "count Meta-Argument." https://developer.hashicorp.com/terraform/language/meta-arguments/count


Tech Journal formatted with the assistance of Claude.ai
 