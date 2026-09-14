# Module 2: Introduction to Terraform (Week 3)
 
---
 
## 1. What is Infrastructure as Code?
 
**Problem with manual infra (Module 1):** not reproducible, not version-controlled, not scalable, not auditable.
 
**IaC** = manage infrastructure via machine-readable config files instead of manual commands. The tool reads the file and makes reality match it.
 
| Manual (Module 1) | IaC (Module 2) |
|---|---|
| Type commands, remember every flag | Write a config file |
| Hope you documented it | Config *is* the documentation |
| No undo — `docker rm` manually | `terraform destroy` removes everything |
 
**Why Terraform:** multi-provider (Docker, KVM, AWS, Azure...) · declarative · `terraform plan` previews changes before applying · tracks state, detects drift.
 
---
 
## 2. Cleanup: Remove Module 1 Configuration
 
**Docker cleanup:**
```bash
docker stop $(docker ps -q)
docker rm $(docker ps -aq)
docker rmi $(docker images -q) -f
docker system prune -a --volumes -f
```
 
**libvirt cleanup:**
```bash
virsh list --running --name | xargs -I {} virsh destroy {}
virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage
virsh net-list --active --name | xargs -I {} virsh net-destroy {}
virsh net-list --all --name | xargs -I {} virsh net-undefine {}
virsh pool-list --active --name | xargs -I {} virsh pool-destroy {}
virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}
sudo rm -rf /var/lib/libvirt/images/*
```
 
**Full verification:**
```bash
docker ps -a; docker volume ls; docker network ls; docker images
virsh list --all; virsh net-list --all; virsh pool-list --all
systemctl is-active libvirtd
```
 
---
 
## 3. Shared Server Setup
 
Every config requires a `student_name` variable prefixing all resource names, since two students share one server.
 
```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```
 
**Port allocation** (per-student in `terraform.tfvars`, not committed to Git):
 
| Service | Student A | Student B |
|---|---|---|
| Web (HTTP) | 8080 | 8081 |
| SSH | 2222 | 2223 |
| Database | 5432 | 5433 |
 
---
 
## 4. Project Structure Used
 
Terraform loads **every** `.tf` file in a directory into one shared config — it doesn't isolate files from each other. So the Docker and libvirt stacks live in two fully independent working directories (each with its own `main.tf`, `terraform.tfvars`, and state), nested under one parent folder just for organization:
 
```
~/
├── docker-compose.yml
├── html/
└── terraform/
    ├── terraform-docker/
    │   ├── main.tf
    │   ├── terraform.tfvars
    │   └── terraform.tfstate
    └── terraform-libvirt/
        ├── main.tf
        └── terraform.tfvars
```
 
> Nesting is organizational only — Terraform never reads subdirectories. Each stack is `cd`'d into and run separately, keeping state and `destroy` blast radius fully isolated per stack.
 
<img width="812" height="158" alt="ls output showing terraform-docker and terraform-libvirt directories" src="https://github.com/user-attachments/assets/97e7ce42-41af-495f-b15c-89154efc9d66" />

*Directory structure in place.*

 
## 5. Terraform + Docker
 
Full stack in `~/terraform/terraform-docker/main.tf`:
 
```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}
provider "docker" {}
 
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
 
variable "host_port" {
  description = "Port on the host (coordinate with your partner)"
  type        = number
  default     = 8080
}
 
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
 
resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}
 
resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}
 
resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id
 
  ports {
    internal = 80
    external = var.host_port
  }
  networks_advanced {
    name = docker_network.lan.name
  }
  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}
 
output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```
 
`terraform.tfvars`:
```hcl
student_name = "msargent"
host_port    = 8080
```
 
```bash
cd ~/terraform/terraform-docker
terraform init
terraform plan
terraform apply
docker ps
```
 
<img width="884" height="636" alt="terraform apply output showing Docker resources created successfully" src="https://github.com/user-attachments/assets/958f9118-ae8e-49c5-9919-ee22b25dabbf" />

*`terraform apply` — Docker resources created.*

<img width="407" height="159" alt="docker ps output verifying container running" src="https://github.com/user-attachments/assets/85c65e44-e4a3-477e-bd1a-f74b7c50e551" />

*`docker ps` — container confirmed running.*
---
 
## 6. Terraform + libvirt
 
Full stack in `~/terraform/terraform-libvirt/main.tf`:
 
```hcl
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}
provider "libvirt" { uri = "qemu:///system" }
 
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
variable "vm_memory" {
  type    = number
  default = 1048576   # 1 GB
}
variable "vm_vcpu" {
  type    = number
  default = 4
}
 
resource "libvirt_network" "lan" {
  name      = "${var.student_name}-lan"
  bridge    = { name = "virbr-${var.student_name}" }
  autostart = true
  forward   = { mode = "nat" }
  ips = [{
    address = "192.168.101.1"   # unique subnet per student, see troubleshooting
    prefix  = 24
    family  = "ipv4"
    dhcp = { ranges = [{ start = "192.168.101.100", end = "192.168.101.254" }] }
  }]
}
 
resource "libvirt_pool" "default" {
  name = "${var.student_name}-default"
  type = "dir"
  target = {
    path        = "/var/lib/libvirt/images/${var.student_name}"   # unique path per student
    permissions = { owner = 64055, group = 64055, mode = "0750" }
  }
}
 
resource "libvirt_volume" "ubuntu_base" {
  name       = "ubuntu-base.qcow2"
  pool       = "${var.student_name}-default"
  target     = { format = { type = "qcow2" } }
  create     = { content = { url = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img" } }
  depends_on = [libvirt_pool.default]
}
 
resource "libvirt_volume" "ubuntu_disk" {
  name     = "${var.student_name}-ubuntu-server.qcow2"
  pool     = libvirt_pool.default.name
  capacity = 42949672960
  target   = { format = { type = "qcow2" } }
  backing_store = {
    path   = libvirt_volume.ubuntu_base.path
    format = { type = "qcow2" }
  }
}
 
resource "libvirt_domain" "ubuntu_server" {
  name   = "${var.student_name}-ubuntu-server"
  memory = var.vm_memory
  vcpu   = var.vm_vcpu
  type   = "kvm"
  os     = { type = "hvm", type_arch = "x86_64", type_machine = "q35" }
 
  devices = {
    disks = [{
      source = { volume = { pool = "${var.student_name}-default", volume = libvirt_volume.ubuntu_disk.name } }
      target = { bus = "virtio", dev = "vda" }
      driver = { type = "qcow2" }
    }]
    interfaces = [{
      type   = "network"
      model  = { type = "virtio" }
      source = { network = { network = libvirt_network.lan.name } }
    }]
    graphics = [{ vnc = { auto_port = true, listen = "127.0.0.1" } }]
  }
  running = true
}
 
output "network_name" { value = libvirt_network.lan.name }
output "vm_name"       { value = libvirt_domain.ubuntu_server.name }
```
 
`terraform.tfvars`:
```hcl
student_name = "msargent"
```
 
```bash
cd ~/terraform/terraform-libvirt
terraform init
terraform plan
terraform apply
virsh list --all
virsh net-list --all
```
 
<img width="987" height="940" alt="terraform apply output showing libvirt resources created successfully" src="https://github.com/user-attachments/assets/505a273b-6457-4c26-8876-88011939d46a" />

*`terraform apply` — libvirt resources created.*

<img width="957" height="357" alt="virsh list showing msargent VM running and network active" src="https://github.com/user-attachments/assets/284313e1-3d3c-4a1d-bdea-3cd73b4fbb94" />

*`virsh list --all` / `virsh net-list --all` — VM and network confirmed running.*
---
 
## 7. State Management & Git
 
```bash
terraform state list
terraform state show docker_container.web_server
```
 
`.gitignore`:
```
.terraform/
terraform.tfstate
terraform.tfstate.backup
*.tfvars
!example.tfvars
```
 
```bash
git init
git add *.tf .gitignore
git commit -m "Initial Terraform configuration"
terraform fmt
terraform validate
```
 
> **Never commit state to public Git** — it can contain resource IDs, IPs, and sometimes secrets.
 
---
 
## 8. Troubleshooting Log
 
Real issues hit deploying this on a shared server, and how each was fixed.
 
| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | `Error: Duplicate variable declaration` | Terraform loads *every* `.tf` file in a directory into one config. `main.tf` and `main-libvirt.tf` both declared `variable "student_name"` and their own `required_providers` block. | Split into two independent working directories (`terraform-docker/`, `terraform-libvirt/`), each with its own `main.tf` + `terraform.tfvars`. |
| 2 | `Warning: Value for undeclared variable "web_port"` | `terraform.tfvars` had a leftover `web_port` line that didn't match the variable `main.tf` actually declares (`host_port`). Terraform just ignores unmatched values. | Match variable names exactly between `terraform.tfvars` and the `variable` blocks; delete unused lines. |
| 3 | `Error: Error acquiring the state lock` — `open terraform.tfstate: permission denied` | Ran `sudo terraform init` once, creating `.terraform/` and state files as `root`; the next non-sudo `apply` couldn't write to them. | `sudo chown -R Michael:Michael ~/terraform` — then never mix `sudo` and non-sudo Terraform commands in the same directory. |
| 4 | `Error: failed to create Docker client` — permission denied on `/var/run/docker.sock` | User wasn't in the `docker` group, so the provider (correctly running as a normal user, not root) couldn't reach the daemon. | `sudo usermod -aG docker $USER`, then full logout/login. Verify with `docker ps` (no sudo). |
| 5 | `Error: Pool Creation Failed` — `Storage source conflict with pool: 'atolbert-default'` | Both students' `libvirt_pool` resources pointed at the same shared directory, `/var/lib/libvirt/images`. | Give each pool a unique subdirectory: `path = "/var/lib/libvirt/images/${var.student_name}"`, pre-created with `sudo mkdir -p` + `chown 64055:64055`. |
| 6 | `Error: Network Start Failed` — `Network is already in use by interface virbr0` | Looked like a bridge-name collision, so an explicit unique bridge was added (`bridge = { name = "virbr-${var.student_name}" }`). `TF_LOG=DEBUG` confirmed the correct bridge name *was* being sent — the real cause was the **IP subnet** (`192.168.100.0/24`) overlapping the partner's already-active `atolbert-lan`. libvirt reports subnet conflicts in terms of the interface already holding the route, which is what made it look like a bridge problem. | Give each student's network a distinct subnet, e.g. `address = "192.168.101.1"`. |
 
**Lesson learned:** on a shared libvirt host, four things must be unique per student — not just resource *names*: network **bridge name**, network **IP subnet**, storage pool **target path**, and host **port bindings**. The `student_name` prefix alone only guarantees unique Terraform-level resource names; it doesn't guarantee unique underlying system resources unless each of those is explicitly parameterized too.
 
---
 
## 9. Milestone Workflow
 
1. Write `.tf` files defining infrastructure
2. `terraform init` — download providers
3. `terraform plan` — verify before applying
4. `terraform apply` — create resources
5. Verify with `docker ps`, `virsh list --all`, `virsh net-list`
6. `terraform destroy` a test resource, then `terraform apply` to recreate it
7. Commit all `.tf` files to Git; back up `terraform.tfstate` separately (never to public Git)