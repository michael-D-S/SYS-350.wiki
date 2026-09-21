# SYS-350: Windows VMs with KVM and Terraform
 
**Student identifier:** msargent
**Host:** cncs206 (shared with another student)
 
---
 
## Overview
 
This lab replaces the manual `virt-install` workflow from Module 1 with Terraform. I declare a Windows Server 2025 VM in HCL, and Terraform creates, tracks, and destroys it. The VM boots from a pre-built qcow2 image, so there is no installation step.
 
**Environment:** KVM with libvirt, Terraform v1.16.2, `dmacvicar/libvirt` provider v0.9.9, base image `/opt/images/win2k25.qcow2` (40 GiB). The VM gets 4 vCPUs and 4 GiB RAM.
 
Screenshots are in the [Screenshots](#screenshots) section near the end.
 
---
 
## Key Concepts
 
- **libvirt provider:** Terraform talks to libvirt, the same API `virsh` uses.
- **qcow2 image:** a complete VM disk with the OS already installed.
- **`terraform_data` + provisioners:** prepare the VM's disk on apply and remove it on destroy.
- **`libvirt_domain`:** the VM itself (CPU, RAM, disk, network, graphics).
- **State:** Terraform records what it created, and `terraform plan` previews changes before `apply`.
| virt-install flag | Terraform argument |
|-------------------|--------------------|
| `--name` | `name` |
| `--memory` | `memory` (in KiB) |
| `--vcpus` | `vcpu` |
| `--disk` | `terraform_data` + `devices.disks` |
| `--network` | `devices.interfaces` |
| `--graphics` | `devices.graphics` |
| `--autostart` | `autostart = true` |
 
---
 
## Changes from the Lab Doc
 
The host is shared, so I adapted several steps.
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| Download the image with `wget` | Skipped | The shared image was already in `/opt/images/` and `wget -O` would overwrite it |
| `sudo cp` the full image | `qemu-img create` overlay with the base image as backing file | The image is 40 GiB and only about 39 GiB was free |
| Use the `default` network | Created `msargent-lan` | No `default` network exists on this host |
| VM boots after apply | Added `running = true` | The VM was defined but left shut off |
| Connect directly to the host | Used SSH tunnels from my PC | The VM's NAT address is only reachable from the server |
| RDP works once the VM runs | Enabled Remote Desktop in SConfig | The image had it disabled |
 
---
 
## Steps
 
### 1. Check the host
 
```bash
kvm-ok
systemctl status libvirtd
terraform version
virsh list --all
virsh net-list --all
ls -lh /opt/images/
df -h /opt/images /var/lib/libvirt/images
ip route
```
 
KVM and libvirtd were fine. Sudo needs a password here, so I ran `sudo -v` before `apply` and `destroy` so the provisioners could use `sudo`. The output also showed the other student's VMs and network on `192.168.100.0/24`, so I used `192.168.101.0/24` for mine and prefixed everything with `msargent`.
 
### 2. Write the configuration
 
Project directory: `~/sys350-infra/windows-server/`
 
**main.tf**
 
```hcl
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}
 
provider "libvirt" {
  uri = "qemu:///system"
}
 
# Thin overlay on the shared base image (no 40G copy)
resource "terraform_data" "disk" {
  input = {
    name  = "${var.student_name}-${var.vm_name}"
    image = var.image_path
  }
 
  provisioner "local-exec" {
    command = "sudo qemu-img create -f qcow2 -F qcow2 -b ${var.image_path} /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2 && sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
  }
 
  provisioner "local-exec" {
    when    = destroy
    command = "sudo rm -f /var/lib/libvirt/images/${self.input.name}.qcow2"
  }
}
 
# My own NAT network
resource "libvirt_network" "lab_net" {
  name      = "${var.student_name}-lan"
  autostart = true
 
  forward = {
    mode = "nat"
  }
 
  ips = [
    {
      address = "192.168.101.1"
      family  = "ipv4"
      prefix  = 24
      dhcp = {
        ranges = [
          {
            start = "192.168.101.100"
            end   = "192.168.101.254"
          }
        ]
      }
    }
  ]
}
 
resource "libvirt_domain" "windows_server" {
  name        = "${var.student_name}-${var.vm_name}"
  memory      = var.ram_size
  memory_unit = "KiB"
  vcpu        = var.cpu_cores
  type        = "kvm"
  autostart   = true
  running     = true
 
  cpu = {
    mode = "host-passthrough"
  }
 
  os = {
    type         = "hvm"
    type_arch    = "x86_64"
    type_machine = "q35"
    boot_devices = [{ dev = "hd" }]
  }
 
  features = {
    acpi = true
    apic = {}
  }
 
  devices = {
    disks = [
      {
        source = {
          file = {
            file = "/var/lib/libvirt/images/${var.student_name}-${var.vm_name}.qcow2"
          }
        }
        driver = {
          type = "qcow2"
        }
        target = {
          dev = "sda"
          bus = "sata"
        }
      }
    ]
 
    interfaces = [
      {
        source = {
          network = {
            network = libvirt_network.lab_net.name
          }
        }
        model = {
          type = "e1000e"
        }
      }
    ]
 
    graphics = [
      {
        spice = {
          auto_port = true
          listen    = "0.0.0.0"
        }
      }
    ]
 
    serials = [
      {
        type = "pty"
      }
    ]
 
    consoles = [
      {
        type = "pty"
        target = {
          type = "serial"
          port = 0
        }
      }
    ]
  }
 
  depends_on = [
    terraform_data.disk
  ]
}
```
 
**variables.tf**
 
```hcl
variable "student_name" {
  type        = string
  description = "Student identifier"
 
  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
 
variable "cpu_cores" {
  type    = number
  default = 4
}
 
variable "ram_size" {
  description = "RAM in KiB"
  type        = number
  default     = 2097152
}
 
variable "image_path" {
  type    = string
  default = "/opt/images/win2k25.qcow2"
}
 
variable "vm_name" {
  type    = string
  default = "dc1"
}
```
 
**outputs.tf**
 
```hcl
output "vm_name" {
  value = "${var.student_name}-${var.vm_name}"
}
 
output "display_command" {
  value = "virsh domdisplay ${var.student_name}-${var.vm_name}"
}
```
 
**terraform.tfvars**
 
```hcl
student_name = "msargent"
cpu_cores    = 4
ram_size     = 4194304
vm_name      = "dc1"
```
 
### 3. Plan and apply
 
```bash
terraform init
terraform validate
terraform plan
sudo -v
terraform apply
```
 
The plan showed 3 to add (disk, network, domain). After the first apply the VM was defined but shut off, so I added `running = true` and applied again (1 to change). The VM then ran, and the disk was a small overlay with the base image as its backing file.
 
### 4. Verify the deployment
 
```bash
virsh list --all
virsh net-list --all
virsh domifaddr msargent-dc1
virsh domdisplay msargent-dc1
terraform state list
sudo qemu-img info -U --backing-chain /var/lib/libvirt/images/msargent-dc1.qcow2
```
 
Results: `msargent-dc1` running on `msargent-lan`, IP `192.168.101.227`, and console address `spice://localhost:5902`. Both `virsh` commands need the VM name.
 
### 5. Connect with Spice
 
I installed virt-viewer on my PC, since the Cockpit web console can't show Spice. Then:
 
1. PuTTY tunnel to the host: **Connection > SSH > Tunnels**, source port `5902`, destination `127.0.0.1:5902`, **Add**, **Open**.
2. Remote Viewer: `spice://localhost:5902`.
3. **Send key > Ctrl+Alt+Del**, then log in as Administrator.
The image is Windows Server Core, so the console shows SConfig (a text menu) instead of a desktop.
 
### 6. Connect with RDP
 
SConfig showed **7) Remote desktop: Disabled**, which is why port 3389 timed out. I selected option 7 and enabled it. Then a second PuTTY tunnel (source `13389`, destination `192.168.101.227:3389`) and `mstsc` to `localhost:13389` as Administrator connected.
 
### 7. Destroy
 
```bash
sudo -v
terraform destroy
virsh list --all
virsh net-list --all
ls -lh /opt/images/
```
 
The destroy removed only my domain, network, and overlay disk. The other student's resources and the base image were untouched.
 
---
 
## Screenshots

### Deployment verification
 
Deployment verification
 
<img width="506" height="697" alt="SYS-350 Week4 screenshot master" src="https://github.com/user-attachments/assets/d7a1dac7-78a6-4444-8397-6ad6cb5cbb70" />

Output of the verification commands from step 4 in one view: the VM running next to the other student's VMs, both libvirt networks, the VM's IP and Spice address, the three resources in Terraform state, and the overlay disk with `/opt/images/win2k25.qcow2` as its backing file.
 
### Destroy
 
Terraform destroy
 
<img width="465" height="236" alt="image" src="https://github.com/user-attachments/assets/c87af31a-5b38-45c3-9c6a-c50b8ff6761e" />

Output of `terraform destroy` and the cleanup checks from step 7: my VM, network, and overlay disk removed, with the other student's resources and the base image still in place.
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| `sudo` prompts during apply | Run `sudo -v` first so credentials are cached |
| VM shut off after apply | Add `running = true` |
| Duplicate `libvirt_domain` error | I pasted a snippet over the network block. Replaced the whole `main.tf`; nothing was applied |
| `virsh domifaddr` needs `<domain>` | Include the VM name |
| Port 3389 times out | Remote Desktop was disabled. Enable it in SConfig option 7 |
| Cockpit can't show the console | It only displays VNC. Use Remote Viewer through an SSH tunnel |
 
---
 
## Reflection
 
- Checking what already existed on the shared host first prevented me from overwriting the shared image, filling the disk, or colliding with another subnet.
- A backing-file overlay gives each student a writable disk without copying 40 GiB.
- Running `plan` before `apply` made small changes safe on a host with other people's VMs.
- A port that times out and a port that refuses connections mean different things, and here the timeout led me to the disabled RDP setting.
---
 
## References
 
- dmacvicar. "terraform-provider-libvirt." GitHub. https://github.com/dmacvicar/terraform-provider-libvirt
- Terraform Registry. "dmacvicar/libvirt Provider Documentation." https://registry.terraform.io/providers/dmacvicar/libvirt/latest/docs
- libvirt. "The Virtualization API." https://libvirt.org/

This Tech journal was formatted with the help of Claude.ai
 