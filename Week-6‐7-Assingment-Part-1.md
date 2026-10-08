# SYS-350 Module 5 Part I: Enterprise Build with Terraform
 
**Student identifier:** msargent (Student A)
**Host:** cncs206 (shared with atolbert, Student B)
**Port range:** 3000–3012 **KVM subnet:** 192.168.50.0/24 (`corp_octet = 50`)
 
---
 
## Overview
 
This lab builds one Terraform project that deploys two kinds of infrastructure on the same hypervisor host: Docker services (Gitea, WordPress + MySQL, Draw.io, Vaultwarden, StirlingPDF, PrivateBin, plus two self-hosted apps of my choice) and three KVM virtual machines (Windows Server, Windows 11, Ubuntu Server with cloud-init). `main.tf` was written phase by phase across Lessons 2–7, and `terraform.tfvars` is the control panel for everything.
 
**Environment:** Terraform with `kreuzwerker/docker ~> 3.0`, `dmacvicar/libvirt ~> 0.9`, `hashicorp/tls ~> 4.0`. Ubuntu 26.04 cloud image, Windows Server 2025 and Windows 11 golden qcow2 images.
 
Getting the VMs fully working took several fixes that are not in the lab doc. They are listed in [Changes from the Lab Doc](#changes-from-the-lab-doc) and explained in [Troubleshooting](#troubleshooting).
 
---
 
## Key Concepts
 
- **One project, two providers:** `kreuzwerker/docker` manages containers on the host, `dmacvicar/libvirt` manages KVM VMs. One state file tracks both, and one `terraform apply` deploys both.
- **tfvars as the control panel:** services and VMs are maps. `for_each` turns each map entry into a resource, so adding a service or VM is a tfvars edit, not new HCL.
- **OS profiles in `locals`:** per-OS hardware defaults (firmware, disk bus, NIC model) live in one place. `coalesce()` lets tfvars override only memory and vCPU.
- **Shared-host isolation:** every container, network, VM, and volume is prefixed with `msargent-`. Ports stay in 3000–3012, and the KVM subnet uses octet 50 (atolbert uses 51).
- **Cloud-init:** the Ubuntu VM gets a small ISO with user-data on first boot. Cloud-init creates the user, sets the hashed password, installs the SSH key and packages, then runs `runcmd`. It runs once per `instance-id`.
- **Windows disk copies:** each Windows VM gets a full standalone `cp` of its golden image. The golden images in `/opt/images/` are never modified, and destroy removes only the copy.
- **Copy-on-write for Ubuntu:** a base volume holds the cloud image, and the per-VM disk stores only changes.
| Resource | What it does |
|----------|--------------|
| `docker_network.segment` | One bridge network per segment (devops, internal, web) |
| `docker_container.service` | One container per `services` entry |
| `libvirt_network.corp` | NAT network `msargent-corp-lan`, DHCP .100–.254 |
| `tls_private_key.deploy` | ED25519 keypair; public key goes into cloud-init |
| `libvirt_cloudinit_disk.init` | Cloud-init ISO for the Ubuntu VM |
| `libvirt_volume.ubuntu_base` / `vm_disk` | Ubuntu base image + 20 GB copy-on-write disk |
| `terraform_data.windows_disk` | `sudo cp` of each Windows golden image (removed on destroy) |
| `libvirt_domain.windows` / `ubuntu` | The VM definitions |
 
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| `win_server_image_path` default `/opt/images/orig/windows-server-2022.qcow2` | Overrode in tfvars to `/opt/images/win2k25.qcow2` | That file does not exist on the host or the file server. win2k25 is the Module 3 image already on cncs206 |
| `win11_image_path` default `/opt/images/orig/aliyah-win11.qcow2` | Downloaded `win11.qcow2` from the file server (`192.168.3.205:3000`) and overrode the path | Same reason; the lab's file does not exist (HTTP 404) |
| Ubuntu cloud image assumed present | Downloaded `ubuntu-26.04-server-cloudimg-amd64.img` from cloud-images.ubuntu.com | Not on the host. Matches the lab's default path, so no override needed. Did not use the file server's `ubuntu22.04.qcow2` because it is a pre-built image that may not run cloud-init |
| `pool = "default"` (3 places) | `pool = "msargent-default"` | No `default` pool exists, and atolbert's pool already owns `/var/lib/libvirt/images`. Created my own pool in a subfolder |
| Windows Server boots with UEFI | Windows Server boots with BIOS (`uefi = false`, `loader`/`nvram_tmpl = null`) | `win2k25.qcow2` has an MBR (dos) partition table, so it cannot boot under UEFI |
| `libvirt_domain.windows` uses `for_each ... if v.uefi` | `for_each ... if !v.cloud_init`, with UEFI settings applied only when `uefi = true` | Needed once Windows Server stopped being UEFI; Win11 still boots with UEFI |
| No CPU model in the domain blocks | Added `cpu = { mode = "host-passthrough" }` to the Windows domain | Without it QEMU uses a generic CPU that lacks instructions Windows Server 2025 and Windows 11 require; both hung before reaching the network |
| Lesson 6 ends with plan; apply is in Lesson 7 after outputs | Ran the first apply at the end of Lesson 6, then added outputs and applied again | Ran ahead by one step; the end state is the same |
| (not covered) | Allowed ICMP and enabled RDP inside both Windows VMs | The Windows firewall blocks ping by default, so the "ping between VMs" check could not pass otherwise |
| Vaultwarden needs `ADMIN_TOKEN` | Added it after the first deployment | Was missing from my original services entry |
| PDF code had `>` for `=>`, `~>`, `>=`; `\|` for `\|\|`; `&` for `&&`; `qemu: /system` | Corrected every block when typing it in | The PDF text export drops characters |
| Choose two self-hosted apps | `uptime-kuma` (3005) and `homepage` (3008) | Free ports in my range |
 
---
 
## Steps
 
### 1. Prepare the host
 
**Check free space.** Module 3 calls for at least 64 GB free for VM images, and `/` only had 29 GB:
 
```bash
sudo pvs
sudo vgs
sudo lvs
df -hT /
```
 
```text
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sdb3  ubuntu-vg lvm2 a--  474.93g    0
  LV        VG        Attr       LSize
  ubuntu-lv ubuntu-vg -wi-ao---- 474.93g
Filesystem                        Type  Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4   98G   65G   29G  70% /
```
 
The LVM volume was already 474.93 GB, but the ext4 filesystem on it had only been sized to 98 GB. I grew the filesystem online into the rest of the volume (after giving atolbert a heads-up, since it is a shared host):
 
```bash
sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
df -h /
```
 
```text
The filesystem on /dev/mapper/ubuntu--vg-ubuntu--lv is now 124500992 (4k) blocks long.
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv  467G   65G  383G  15% /
```
 
**Get the images.** Windows Server 2025 was already in `/opt/images/` from Module 3. I confirmed the OVMF firmware files were installed, then downloaded the other two images:
 
```bash
ls /usr/share/OVMF/
sudo wget -P /opt/images/ https://cloud-images.ubuntu.com/releases/26.04/release/ubuntu-26.04-server-cloudimg-amd64.img
sudo wget http://192.168.3.205:3000/win11.qcow2 -O /opt/images/win11.qcow2
ls -lh /opt/images/
```
 
```text
-rw-r--r-- 1 root root 826M ubuntu-26.04-server-cloudimg-amd64.img
-rw-r--r-- 1 root root  51G win11.qcow2
-rw-r--r-- 1 root root  41G win2k25.qcow2
```
 
### 2. Lessons 2–5: providers, variables, Docker services
 
`main.tf` got the terraform block (docker, libvirt, tls), `student_name` with validation, the `services`/`vms`/`networks`/`corp_octet`/image-path variables, the `os_defaults` locals, `docker_network.segment`, and `docker_container.service`. All services live in tfvars:
 
| Service | Image | Segment | Internal | External |
|---------|-------|---------|----------|----------|
| Gitea | gitea/gitea:latest | devops | 3000 | 3000 |
| Draw.io | jgraph/drawio:latest | devops | 8080 | 3001 |
| Vaultwarden | vaultwarden/server:latest | internal | 80 | 3002 |
| StirlingPDF | frooodle/s-pdf:latest | internal | 8080 | 3003 |
| PrivateBin | privatebin/nginx-fpm-alpine:latest | internal | 8080 | 3004 |
| Uptime Kuma *(choice)* | louislam/uptime-kuma:latest | devops | 3001 | 3005 |
| MySQL | mysql:8.0 | web | 3306 | 3006 |
| WordPress | wordpress:latest | web | 80 | 3007 |
| Homepage *(choice)* | ghcr.io/gethomepage/homepage:latest | devops | 3000 | 3008 |
 
### 3. Lesson 6: cloud-init, volumes, VMs
 
**Password hash.** Generated a SHA-512 hash for the Ubuntu user and root:
 
```bash
openssl passwd -6
```
 
**cloud-init-server.yaml** (hash redacted here):
 
```yaml
#cloud-config
# cloud-init-server.yaml: Part I, no Docker packages yet
 
hostname: ${hostname}
fqdn: ${hostname}.local
 
users:
  - default
  - name: ${student_name}
    gecos: "Student User"
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    groups: users, admin
    shell: /bin/bash
    lock_passwd: false
    hashed_passwd: <SHA-512 hash from openssl passwd -6>
    ssh_authorized_keys:
      - ${ssh_public_key}
 
ssh_pwauth: true
 
package_update: true
packages:
  - openssh-server
  - curl
  - wget
  - vim
  - git
  - net-tools
 
runcmd:
  - echo 'root:<SHA-512 hash>' | chpasswd -e
  - systemctl restart sshd
  - echo "${hostname} - SYS-350 Enterprise VM" > /etc/motd
```
 
**main.tf additions.** Appended the libvirt network, TLS key, cloud-init disk, Ubuntu volumes, Windows disk copy, and both domains. The final `main.tf` is in the repo.
 
**VMs in tfvars.** Added the three `msargent-` VMs to the `vms` map (`win-server`, `win11`, `ubuntu-server` at 2 GB / 1 vCPU) and overrode `win_server_image_path` and `win11_image_path` to point at `/opt/images/win2k25.qcow2` and `/opt/images/win11.qcow2`.
 
**Plan and apply.** `terraform validate` passed and `terraform plan` showed **10 to add, 0 to change, 0 to destroy** with the Docker containers untouched.
 
<!-- Screenshot: first terraform plan, "Plan: 10 to add" -->
 
`terraform apply` copied both Windows images (10m29s and 11m45s) and created the network, key, cloud-init ISO, and both Windows VMs, then failed on the Ubuntu volume with `Storage pool 'default' not found` (see Troubleshooting). After creating `msargent-default` and pointing `main.tf` at it, the plan showed **3 to add** (Ubuntu base volume, Ubuntu disk, Ubuntu VM).
 
<!-- Screenshot: sudo virsh pool-list --all showing atolbert-default and msargent-default -->
<!-- Screenshot: terraform plan, "Plan: 3 to add" -->
 
### 4. Lesson 7: outputs and full apply
 
Appended the `docker_services`, `kvm_vms`, and `corp_network` outputs, then applied:
 
```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
 
Outputs:
corp_network = "msargent-corp-lan"
kvm_vms = {
  "msargent-ubuntu-srv" = "ubuntu | 2048MB | 1 vCPU"
}
```
 
<!-- Screenshot: Apply complete + outputs -->
 
The Ubuntu VM got an IP right away. Both Windows VMs ran but never requested one. Fixing that took the BIOS change for Windows Server, `host-passthrough` for both, a Windows Recovery prompt, and firewall changes inside each VM. All of it is covered in Troubleshooting.
 
### 5. Verification
 
| VM | Hostname | IP |
|----|----------|----|
| Windows Server 2025 | WIN-7A8NTFQTR7H | 192.168.50.110 |
| Ubuntu Server 26.04 | msargent-ubuntu-srv | 192.168.50.111 |
| Windows 11 | DESKTOP-8QM7O7H | 192.168.50.123 |
 
| Check | Command | Result |
|-------|---------|--------|
| KVM domains | `virsh -c qemu:///system list --all` | 3 VMs, all running |
| KVM network | `virsh -c qemu:///system net-list --all` | `msargent-corp-lan` active |
| VM IPs | `virsh -c qemu:///system net-dhcp-leases msargent-corp-lan` | All three in 192.168.50.0/24 |
| Cloud-init | SSH to the Ubuntu VM, `cloud-init status` | `status: done`, password login works, MOTD banner shows |
| VM ping | From Ubuntu, ping .110 and .123 | 3/3 replies from both |
| Docker containers | `docker ps --filter name=msargent` | All 9 services Up |
| Docker networks | `docker network ls --filter name=msargent` | devops, internal, web |
| Gitea | `http://192.168.3.206:3000` | Initial Configuration wizard |
| WordPress | `http://192.168.3.206:3007` | Language selection wizard, no DB error |
| Cross-network block | curl from a devops container to MySQL on web | Timed out, "Blocked (expected)" |
| State | `terraform state list` | 22 resources |
 

 
<img width="318" height="301" alt="Screenshot 2026-10-07 225343" src="https://github.com/user-attachments/assets/062cdf5d-ca73-40e5-9f6a-9ecdd4cc1160" />
<img width="505" height="740" alt="Screenshot 2026-10-07 211340" src="https://github.com/user-attachments/assets/42d8449a-0124-4651-b104-d77d61692467" />
<img width="231" height="193" alt="Screenshot 2026-10-07 213138" src="https://github.com/user-attachments/assets/9623c3a0-6561-4ae5-b3b3-6698038ab630" />
<img width="545" height="194" alt="Screenshot 2026-10-07 213143" src="https://github.com/user-attachments/assets/a2f2662e-3d37-472b-ad25-52282d34febd" />
<img width="505" height="597" alt="Screenshot 2026-10-07 213313" src="https://github.com/user-attachments/assets/e00f5f10-bc6b-409b-93af-c37348046b46" />
<img width="440" height="746" alt="Screenshot 2026-10-07 213609" src="https://github.com/user-attachments/assets/5d8795ce-ff58-441e-82f0-9f1167c6d62f" />
<img width="327" height="163" alt="Screenshot 2026-10-07 213647" src="https://github.com/user-attachments/assets/bbd70a75-3e6e-4fa1-bafb-a974e296b4c8" />
<img width="530" height="395" alt="Screenshot 2026-10-07 213823" src="https://github.com/user-attachments/assets/84861dc0-3124-4f7c-ba1f-14ce7134bfb3" />
<img width="953" height="245" alt="Screenshot 2026-10-07 220853" src="https://github.com/user-attachments/assets/dcb84e47-7d71-4ee5-937a-3e97227501be" />
<img width="425" height="248" alt="Screenshot 2026-10-07 224748" src="https://github.com/user-attachments/assets/83d8b50d-19ac-44e2-ad21-d75f8e97ce5d" />
<img width="725" height="218" alt="Screenshot 2026-10-07 224941" src="https://github.com/user-attachments/assets/829b4acd-5dce-4bed-9003-be4caf6884de" />
<img width="1277" height="760" alt="Screenshot 2026-10-07 225135" src="https://github.com/user-attachments/assets/ec7af0a7-95c7-45b9-ae5f-c58402620334" />
<img width="1278" height="760" alt="Screenshot 2026-10-07 225206" src="https://github.com/user-attachments/assets/8ed9c57f-ccc6-4200-a3d3-5263bdc96435" />
<img width="748" height="112" alt="Screenshot 2026-10-07 225300" src="https://github.com/user-attachments/assets/dac27123-aad1-44b2-b4ec-141f5325c88a" />

---
 
## Project Files
 
The final `main.tf`, `terraform.tfvars`, `cloud-init-server.yaml`, and `.gitignore` are in the `enterprise-build/` folder of this repo.
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| Only 29 GB free on `/`, below the 64 GB the module asks for | The LVM volume was 474.93 GB but ext4 had only been sized to 98 GB. `sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv` grew it online to 467 GB (383 GB free) with no downtime |
| Lab's image paths (`/opt/images/orig/...`) did not exist | Kept win2k25 from Module 3, pulled `win11.qcow2` from the file server, downloaded the official Ubuntu 26.04 cloud image, and overrode the Windows paths in tfvars. An old `ubuntu-base.qcow2` in the image folder was unused and left alone |
| `Storage pool 'default' not found` during apply | The lab assumes a `default` pool. The only pool was `atolbert-default`, already on `/var/lib/libvirt/images`, and libvirt will not allow two pools on one folder. Created `msargent-default` at `/var/lib/libvirt/images/msargent` (`virsh pool-define-as`, `pool-start`, `pool-autostart`) and pointed the three `pool =` lines at it. The Windows VMs were unaffected because they attach disks by file path |
| Both Windows VMs running but no DHCP lease | Checked the golden images read-only with `qemu-nbd -r` and `fdisk -l`. `win2k25.qcow2` was **dos** (MBR, BIOS install) while the lab boots Windows Server with UEFI. `win11.qcow2` was **gpt** (UEFI). The lab's intended `windows-server-2022.qcow2` returned 404 on the file server, so I switched the Windows Server profile to BIOS and made the UEFI settings conditional in the Windows domain block |
| Windows Server frozen at the Windows logo; Win11 showing "Guest has not initialized the display" | Captured each console with `virsh screenshot` and viewed them through a git push. The Lesson 6 domain blocks set no CPU model, so QEMU gives the guest a generic CPU without the instructions Windows Server 2025 and Windows 11 require. Module 3's config had `cpu = { mode = "host-passthrough" }`; adding it back fixed both VMs, and all three got DHCP leases |
| Windows Server came up at "Choose an option" (Windows Recovery) | Automatic repair after several interrupted boots. `virsh send-key msargent-win-srv KEY_ENTER` selected **Continue** without needing a console |
| Ping to Windows failed | Two different symptoms. "Destination Host Unreachable" for Windows Server meant it was not on the network yet (still in recovery). A silent timeout for Win11 meant it was reachable but the firewall dropped ICMP; `ip neigh` showed Win11's MAC as STALE, confirming it was present. RDP (3389) was also closed on both |
| Allowing ping and RDP on Windows Server | WinRM (5985) was open. From the Ubuntu VM I installed `python3-winrm` and `python3-requests-ntlm`, logged in as Administrator, and ran `New-NetFirewallRule` (ICMPv4 echo), set `fDenyTSConnections` to 0, and enabled the Remote Desktop firewall group |
| Allowing ping and RDP on Windows 11 | No WinRM, so I opened the console through a PuTTY tunnel (local 15901 → `127.0.0.1:5901` on cncs206) and Remote Viewer at `vnc://localhost:15901`. Win11 was in first-run setup asking for a Microsoft account; got to an admin PowerShell and ran the same three commands. Win11's first-run setup was left unfinished |
| PuTTY tunnel did not work the first time | Loading the saved session **after** adding the tunnel wiped the tunnel. The Event Log had no "Local port 15901 forwarding" line. Fix: load the saved session first, then add the tunnel, then Open |
| Vaultwarden missing `ADMIN_TOKEN` | Added it to the vaultwarden `env` map. Changing `env` forces the container to be replaced (1 added, 1 destroyed), which is fine because this lab uses volatile storage |
| Git repo root is my home folder | `git status` listed `.ssh/` and `.bash_history` as untracked. Only add files by exact path (never `git add .`) so private keys are never pushed |
| PDF code had dropped characters | Fixed `=>`, `~>`, `>=`, `\|\|`, `&&`, `->`, and `qemu:///system` in every block before use |
 
---
 
## Reflection
 
- Checking the host before writing code saved time. The disk space, missing images, and missing storage pool were all problems with the environment, not with my HCL.
- "The VM is running" does not mean "the OS booted." libvirt reported all three VMs as running while both Windows guests were stuck. DHCP leases, ARP, and console screenshots told the real story.
- Each failure layer had its own tool. The partition table explained the BIOS/UEFI mismatch, `virsh screenshot` showed where boot stopped, and `ip neigh` separated "not on the network" from "firewall dropping packets."
- Golden images carry assumptions. The lab's Windows Server settings were written for a UEFI image, but the image actually available was BIOS-based, so the code had to adapt to the image.
- On a shared host, I avoided changing anything that belonged to atolbert (their storage pool, their containers) and documented every shared-resource change.
- The tfvars-driven design paid off during troubleshooting. Each fix was a small, reviewable plan (0 to add, 1 to change), and the Docker services were never disturbed.
---
 
## References
 
- Terraform Registry. "kreuzwerker/docker Provider." https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs
- Terraform Registry. "dmacvicar/libvirt Provider." https://registry.terraform.io/providers/dmacvicar/libvirt/latest/docs
- Terraform Registry. "hashicorp/tls Provider." https://registry.terraform.io/providers/hashicorp/tls/latest/docs
- HashiCorp. "for_each Meta-Argument." https://developer.hashicorp.com/terraform/language/meta-arguments/for_each
- HashiCorp. "coalesce Function." https://developer.hashicorp.com/terraform/language/functions/coalesce
- Canonical. "Cloud-init." https://cloud-init.io/
- Canonical. "Ubuntu 26.04 LTS cloud images." https://cloud-images.ubuntu.com/releases/26.04/release/
- libvirt. "Storage Management." https://libvirt.org/storage.html
- pywinrm. https://github.com/diyan/pywinrm
- Microsoft. "New-NetFirewallRule." https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule
---
 
Tech Journal formatted with the assistance of Claude.ai
 