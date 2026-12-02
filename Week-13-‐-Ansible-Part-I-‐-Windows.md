# SYS-350 Module 11 Enrichment: Ansible and Windows
 
**Student identifier:** msargent (Student A)
**Host:** cncs206 (shared with atolbert)
**Repository (branch `module11-ansible`, folder `ansible-lab/`):** https://github.com/michael-D-S/SYS-350/tree/module11-ansible/ansible-lab
**Domain built:** `msargent.local` (DC `dc.msargent.local` at 192.168.122.20, client `client.msargent.local` at 192.168.122.21)
 
---
 
## Overview
 
This lab adds Ansible to the Terraform workflow and uses it on the Windows half of the fleet. Terraform builds two Windows KVM guests from the golden images and, as its last step, **writes the Ansible inventory itself**. Ansible then connects to both guests over **WinRM** with no agent installed. It promotes the Windows Server 2025 VM to the first domain controller of a new forest, `msargent.local`, and joins the Windows 11 VM to that domain.
 
The loop the lab teaches is four commands:
 
```bash
terraform apply                                     # build the VMs, write ansible/inventory.ini
cd ansible
ansible-playbook -i inventory.ini build-domain.yml  # Lesson 4: promote the DC
ansible-playbook -i inventory.ini join-domain.yml   # Lesson 5: join the Windows 11 client
```
 
**Environment:**
- Terraform 1.16.2, with providers `dmacvicar/libvirt` 0.9.9, `kreuzwerker/docker` 3.9.0 and `hashicorp/local` 2.9.1
- ansible-core 2.20.1 (Python 3.14.4), with the `ansible.windows` 3.3.0 and `microsoft.ad` 1.10.0 collections
- pywinrm 0.5.0
- Golden images: `/opt/images/win2k25.qcow2` and `/opt/images/win11.qcow2`
---
 
## Key Concepts
 
- **Agentless push:** Ansible opens a login session, runs a small module, reads the result and disconnects. Nothing is installed on the managed host, and the control node (cncs206) starts every run.
- **The Terraform handoff (Phase 6):** Terraform already knows every VM's IP, so a `locals` block builds the INI text line by line and a `local_file` resource writes it to `ansible/inventory.ini`. The file is generated and gitignored. To change it, you change `main.tf` or `terraform.tfvars` and re-apply, never edit it by hand.
- **`dc_ip`:** `local.windows[local.dc_key].ip` indexes the merged VM map with the key of the `win2025core` VM. That one address becomes the client's DNS server and the target of the domain join.
- **`[all:vars]` vs `group_vars`:** values that change per deployment (IPs, subnets, domain name) come from Terraform through `[all:vars]`. Values that stay the same (passwords, WinRM settings) live in `group_vars/`. `host_vars/` overrides both, which is where the per-host logins go.
- **WinRM:** Windows' management channel on port 5985. `group_vars/windows.yml` sets `ansible_connection: winrm`, NTLM authentication, the HTTP scheme, and no certificate validation (a lab-only setting).
- **`Enable-PSRemoting -Force -SkipNetworkProfileCheck`:** starts WinRM, creates the listener and firewall exception, and sets `LocalAccountTokenFilterPolicy`. Without that policy, a remote local-admin login gets a UAC-filtered token and modules fail.
- **Firewall rules are profile-scoped:** after promotion the NIC's profile flips to Domain, and rules that don't include that profile stop matching. Both the WinRM rule and the AD port rules use `-Profile Any`.
- **Play anatomy:** each play has `name`, `hosts`, `gather_facts: false` (fact gathering over WinRM is slow) and `tasks`. `register` stores a task's result, and `when: <var>.reboot_required` reboots only if the previous task asked for it.
- **Fully qualified module names:** `microsoft.ad.domain` means the `domain` module in the `microsoft.ad` collection. `ansible.windows` 3.0.0 removed `win_domain` and `win_domain_membership`, and they now live in `microsoft.ad`.
- **DNS owns the domain:** a DC must resolve through itself (127.0.0.1) before the forest is created, and a client must use the DC as its DNS server before it can find the domain to join.
- **ok / changed and the double-run habit:** a healthy playbook's second run should change nothing. Anything that still reports `changed` is acting blindly.
---
 
## Changes from the Lab Doc
 
| Lab doc | What I did | Why |
|---------|-----------|-----|
| Full annotated `main.tf` and `terraform.tfvars` "ship in the lab folder" | Built `main.tf` from my `~/enterprise-build/main.tf` (the Module 5 fixed instructor file, which the lab says to start from) and added the lab's Phase 6 block unchanged | Neither the PDF nor the HTML contains Phases 2–4, and there was no `ansible-lab` folder on cncs206. Kept the Module 5 boot fixes: host-passthrough CPU, Hyper-V enlightenments and clock, BIOS for the MBR Server image, UEFI and TPM 2.0 for Windows 11 |
| VMs on libvirt's `default` network (virbr0) | Terraform creates its own NAT network, **`msargent-ad`**, on the lab's subnet 192.168.122.0/24 with DHCP host reservations (fixed MAC per VM → .20 and .21) | cncs206 has no `default` network. `virbr0` and `virbr1` belong to atolbert (192.168.100.0/24 and 192.168.51.0/24). The subnet and IPs match the lab exactly |
| Host ports 3002–3005 | Server RDP/SPICE **3006/3007**, Win11 RDP/SPICE **3008/3009**, all bound to 127.0.0.1 | My dockur CI/CD lab was still deployed on 3000–3005 waiting to be graded |
| Host-side RDP and viewer forwards (Phase 4, not shown) | SPICE listens directly on the viewer port. RDP uses an `alpine/socat` container on host networking that forwards `127.0.0.1:<rdp_port>` → `<guest ip>:3389` | My own implementation of the Phase 4 forwards, since the reference wasn't available |
| Disks (not shown) | Thin qcow2 overlays on the golden images in my `msargent-default` pool (`sudo qemu-img create -b ...`) | Module 5 made full ~92 GB copies. Overlays start at a few MB, and the golden images are only read |
| Linux targets and router | `linux_hosts = {}` and `router = null` by default | They belong to the companion Linux lab. The Phase 6 block renders those sections empty |
| `host_vars/dc.yml` logs in as `Administrator@<student>.local` | Before promotion: `Administrator` with the domain password. After `build-domain.yml`: switched to the lab's `Administrator@msargent.local` | The UPN can't log in before the domain exists |
| `host_vars/client.yml` logs in as `<student>\Administrator` | Before the join: the image's `champuser` / `ChamplainWaze!`. After `join-domain.yml`: switched to the lab's `msargent\Administrator` | The domain account doesn't exist on the client until it joins |
| Console bootstrap: `Enable-PSRemoting` and the WinRM-Any rule | On the DC I also ran `net user Administrator Lab-Domain-2026` first | Sets the DC's Administrator password to the lab's domain password, so one password works before and after promotion (the playbook's first task sets the same value) |
| `ansible-galaxy collection install microsoft.ad` | Galaxy reported "Nothing to do" | Ubuntu's `ansible` package, pulled in by `ansible-core`, already ships both collections |
| `bash ../tests/smoke.sh <student> vms` | Verified with ad-hoc commands instead: `win_ping` on both hosts and `Get-ADComputer` on the DC | `tests/smoke.sh` is part of the unprovided lab folder |
| PDF code blocks | Copied every playbook from the HTML version | The PDF cuts off long lines |
 
---
 
## Steps
 
### 1. Prepare the control node
 
Checked what was already on cncs206, then installed Ansible:
 
```bash
ansible --version                       # Command 'ansible' not found
python3 -c "import winrm; print('pywinrm', winrm.__version__)"   # pywinrm 0.5.0
ls -lh /opt/images                      # win11.qcow2 51G, win2k25.qcow2 41G
virsh -c qemu:///system net-dhcp-leases default   # Network not found: 'default'
sudo apt update && sudo apt install -y ansible-core
ansible-galaxy collection install ansible.windows microsoft.ad
```
 
Listing the existing libvirt networks showed atolbert's `atolbert-lan` (virbr0, 192.168.100.0/24) and `atolbert-corp-lan` (virbr1, 192.168.51.0/24), so 192.168.122.0/24 was free for my own network.
 
**Screenshot 1: Ansible and the Windows collections installed**
 
<img width="1198" height="154" alt="SYS-350 Week 14 #1" src="https://github.com/user-attachments/assets/0bb71f97-be47-435a-805d-0a2bd45d1fd6" />
 
*What to look for:* `ansible [core 2.20.1]` using `/usr/bin/python3`, and the collection list showing `ansible.windows 3.3.0` and `microsoft.ad 1.10.0`, the collection that holds the domain and membership modules.
 
### 2. Lesson 1: Build the VMs and let Terraform write the inventory
 
Created `~/ansible-lab` with `ansible/group_vars` and `ansible/host_vars`, added `main.tf`, `terraform.tfvars` and a `.gitignore` (state, `.terraform/`, `terraform.tfvars`, `tfplan`, `ansible/inventory.ini`), then:
 
```bash
terraform init && terraform fmt && terraform validate
sudo -v                          # the disk step runs sudo qemu-img
terraform plan -out tfplan       # Plan: 9 to add
terraform apply tfplan
cat ansible/inventory.ini
```
 
The nine resources are the `msargent-ad` network, two overlay disks, two VMs, the socat image, two RDP forwarders and the inventory file.
 
**Screenshot 2: Apply complete and the generated inventory**
 
<img width="621" height="438" alt="SYS-350 Week 14 #2" src="https://github.com/user-attachments/assets/f0807b6e-761b-4eaa-9742-fa6b59082b27" />
 
*What to look for:* `Apply complete! Resources: 9 added`, then the file Terraform wrote: `dc ansible_host=192.168.122.20` under `[dc]`, `client ansible_host=192.168.122.21` under `[windows_clients]`, and `ad_domain=msargent.local` and `dc_ip=192.168.122.20` under `[all:vars]`. Nobody typed this file. Both VMs show `running`.
 
The DHCP reservations held:
 
```text
52:54:00:ad:00:14   ipv4   192.168.122.20/24   msargent-win2025core
52:54:00:ad:00:15   ipv4   192.168.122.21/24   msargent-win11
```
 
### 3. Lesson 2: Bootstrap WinRM from the consoles
 
Probed WinRM from the host first, as the lab recommends:
 
```bash
nc -zv -w 3 192.168.122.20 5985   # succeeded: the Server image ships WinRM on
nc -zv -w 3 192.168.122.21 5985   # timed out: the client needs the bootstrap
```
 
Opened the SPICE consoles through PuTTY tunnels (local 3007 → 127.0.0.1:3007 and 3009 → 127.0.0.1:3009) with Remote Viewer.
 
On the DC (Administrator / ChamplainWaze!, PowerShell from Server Core):
 
```powershell
net user Administrator Lab-Domain-2026
Enable-PSRemoting -Force -SkipNetworkProfileCheck
New-NetFirewallRule -DisplayName WinRM-Any -Direction Inbound -Protocol TCP -Action Allow -LocalPort 5985 -Profile Any
ipconfig | findstr IPv4
```
 
**Screenshot 3: DC console bootstrap**
 
<img width="511" height="319" alt="SYS-350 Week 14 #3" src="https://github.com/user-attachments/assets/08fe0ed6-33dd-4fca-a65d-348a7db7ebae" />
 
*What to look for:* the `WinRM-Any` rule created with `Profile : Any`, and the DC holding its reserved address `192.168.122.20`.
 
On the client (champuser / ChamplainWaze!, Terminal as Administrator), I ran the same `Enable-PSRemoting` and `New-NetFirewallRule` lines.
 
**Screenshot 4: Client console bootstrap**
 
<img width="479" height="404" alt="SYS-350 Week 14 #4" src="https://github.com/user-attachments/assets/b938adf2-b38b-41d7-a690-b2433ff641ba" />
 
*What to look for:* the same all-profiles 5985 rule on the Windows 11 client, and its reserved address `192.168.122.21`.
 
After the bootstrap, both `nc` probes reported `succeeded`.
 
The connection files (the passwords are the lab's throwaway values):
 
```yaml
# group_vars/all.yml
domain_admin_password: "Lab-Domain-2026"
safe_mode_password: "Lab-SafeMode-2026"
 
# group_vars/windows.yml
ansible_connection: winrm
ansible_winrm_transport: ntlm
ansible_winrm_server_cert_validation: ignore
ansible_port: 5985
ansible_winrm_scheme: http
 
# host_vars/dc.yml (before promotion)
ansible_user: "Administrator"
ansible_password: "{{ domain_admin_password }}"
 
# host_vars/client.yml (before the join)
ansible_user: "champuser"
ansible_password: "ChamplainWaze!"
```
 
### 4. Lesson 3: First contact with ad-hoc commands
 
```bash
cd ~/ansible-lab/ansible
ansible -i inventory.ini windows -m win_ping
ansible -i inventory.ini dc -m ansible.windows.win_shell -a "hostname"
```
 
The first attempt failed for the DC only, with `ntlm: the specified credentials were rejected by the server` (see Troubleshooting). After I reset the password at the console, both hosts answered.
 
**Screenshot 5: win_ping and win_shell**
 
<img width="506" height="199" alt="SYS-350 Week 14 #5" src="https://github.com/user-attachments/assets/b802c28a-0ac0-4b7a-95e2-c13014a2333b" />
 
*What to look for:* `dc | SUCCESS` and `client | SUCCESS` with `"ping": "pong"`, meaning WinRM login and a PowerShell session work on both, with no agent installed. The DC's hostname is still the golden image's `WIN-7A8NTFQTR7H`. `win_shell` reports `CHANGED` even for a read-only command, because Ansible can't know what an arbitrary shell command did.
 
### 5. Lesson 4: Promote the domain controller
 
Wrote `build-domain.yml` from the HTML (rename to `dc`, reboot if needed, enable Administrator, DNS to 127.0.0.1, install AD-Domain-Services and DNS, reboot if needed, `microsoft.ad.domain` with `install_dns: true` and `reboot: true`, open the AD ports on `-Profile Any`, verify). I checked it with `--syntax-check`, then ran it **once**:
 
```bash
ansible-playbook -i inventory.ini build-domain.yml
```
 
**Screenshot 6: build-domain.yml recap**
 
<img width="1265" height="398" alt="SYS-350 Week 14 #6" src="https://github.com/user-attachments/assets/7a5b11e2-8467-4729-83c9-660f9a398a96" />
 
*What to look for:* the tasks run in the Windows promotion order and the recap reads `dc : ok=8 changed=8 failed=0 skipped=1`. The skipped task is "Reboot if the feature install asked for one": the AD DS and DNS install didn't need a reboot, so `when: ad_features.reboot_required` was false. The final task passed its check that the domain is `msargent.local`.
 
Then I switched `host_vars/dc.yml` to the lab's form, `ansible_user: "Administrator@msargent.local"`, and checked the result:
 
```bash
ansible -i inventory.ini dc -m win_ping
ansible -i inventory.ini dc -m ansible.windows.win_shell -a "hostname; (Get-ADDomain).DNSRoot; (Get-ADDomainController).HostName"
```
 
**Screenshot 7: The DC answering as a domain controller**
 
<img width="786" height="246" alt="SYS-350 Week 14 #7" src="https://github.com/user-attachments/assets/0eacdf8b-e4f5-43d9-a42f-fc8ec96cb347" />
 
*What to look for:* `pong` while logged in as the **domain** Administrator (UPN), then `dc`, `msargent.local` and `dc.msargent.local`. The hostname changed from `WIN-7A8NTFQTR7H`, and AD reports the new forest and its controller.
 
### 6. Lesson 5: Join the Windows 11 client
 
Wrote `join-domain.yml` (rename to `client`, reboot if needed, DNS to `{{ dc_ip }}`, `microsoft.ad.membership` with `reboot: false`, explicit `win_reboot` with `reboot_timeout: 1200`, verify `PartOfDomain`) and ran it:
 
```bash
ansible-playbook -i inventory.ini join-domain.yml
```
 
**Screenshot 8: join-domain.yml first run**
 
<img width="831" height="311" alt="SYS-350 Week 14 #8" src="https://github.com/user-attachments/assets/e8d89c8a-d8ca-4a1a-9656-6c9c9ecc4486" />
 
*What to look for:* "Point the client's DNS at the domain controller" runs **before** "Join msargent.local", because the client has to resolve the domain through the DC to find it. Every task is `changed` and the recap reads `client : ok=6 changed=6 failed=0`.
 
Then I switched `host_vars/client.yml` to the lab's `msargent\Administrator`, since a bare local admin on a domain member gets a filtered token, and checked from the DC:
 
```bash
ansible -i inventory.ini windows -m win_ping
ansible -i inventory.ini dc -m ansible.windows.win_shell -a "Get-ADComputer -Filter * | Select-Object Name,DNSHostName | Format-Table -AutoSize"
```
 
**Screenshot 9: Both hosts on domain logins, and the client in AD**
 
<img width="875" height="200" alt="SYS-350 Week 14 #9" src="https://github.com/user-attachments/assets/446fee3f-7d9e-4ac6-9487-8f4a43b81ec2" />
 
*What to look for:* `pong` from both hosts, now logged in as domain accounts, and the DC's directory listing `DC dc.msargent.local` and `CLIENT client.msargent.local`. The client's computer account exists in the domain.
 
### 7. The double-run habit
 
Ran the join playbook a second time:
 
```bash
ansible-playbook -i inventory.ini join-domain.yml
```
 
**Screenshot 10: join-domain.yml second run**
 
<img width="791" height="307" alt="SYS-350 Week 14 #10" src="https://github.com/user-attachments/assets/7da04a9d-3e9f-4aae-88d6-35587299c33d" />
 
*What to look for:* the rename, DNS and **Join msargent.local** tasks now report `ok`, and the rename reboot is `skipping`. The modules checked the machine's state and found nothing to do. The recap reads `ok=5 changed=2 skipped=1 failed=0`. The two remaining `changed` results are the unconditional "Reboot so domain membership takes effect" and the `win_powershell` verify task, which always reports changed (see Reflection).
 
I did **not** re-run `build-domain.yml`. The lab warns that a second promotion attempt on an existing DC can corrupt the directory service.
 
---
 
## Project Files
 
```text
ansible-lab/
├── main.tf                  # Phases 1-6: providers, locals, msargent-ad network, disks + VMs + RDP forwards, outputs, inventory
├── terraform.tfvars         # msargent, 192.168.122.0/24, .20/.21, ports 3006-3009 (gitignored)
├── .gitignore
└── ansible/
    ├── build-domain.yml
    ├── join-domain.yml
    ├── inventory.ini        # generated by terraform apply (gitignored)
    ├── group_vars/
    │   ├── all.yml
    │   └── windows.yml
    └── host_vars/
        ├── dc.yml
        └── client.yml
```
 
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---------|---------------|
| `Command 'ansible' not found` | Ansible wasn't installed on cncs206. Installed `ansible-core` with apt; pywinrm 0.5.0 was already present |
| `Network not found: no network with matching name 'default'` | cncs206 has no libvirt `default` network. Terraform builds `msargent-ad` on 192.168.122.0/24 instead (see Changes) |
| apt warnings: HashiCorp repo `NO_PUBKEY`, "Pending kernel upgrade", deferred restarts of libvirtd and docker | Not related to the lab. I did **not** reboot or restart services, because the server is shared and atolbert's VMs were running |
| Remote Viewer: "Unable to connect to the graphic server spice://127.0.0.1:3007" | The tunnels were added in PuTTY's configuration window, but no session was open, so nothing was forwarding. Save and Open also did nothing because no saved session was loaded (empty host name). Fixed by adding the tunnels to the open session through **Change Settings → Tunnels → Apply** |
| SPICE console showed only a black screen | Windows had turned the display off. A key press and **Send key → Ctrl+Alt+Del** woke it |
| `dc | UNREACHABLE! ... ntlm: the specified credentials were rejected by the server` (the client worked) | Neither `Lab-Domain-2026` nor `ChamplainWaze!` worked, so the password had become something else. The Server Core console opens in `cmd.exe`. Running `net user Administrator 'Lab-Domain-2026'` there, before starting PowerShell, makes the single quotes part of the password. Re-ran it with no quotes (`net user Administrator Lab-Domain-2026`, which works in either shell) and confirmed `Account active Yes` |
| `[WARNING]: Found both group and host with same name: dc` | The lab's inventory names both the group and the host `dc`. Ansible resolves it correctly and the warning is harmless |
| Last inventory line ran into the next command's output | Phase 6's `join("\n", ...)` doesn't add a trailing newline. Cosmetic only; Ansible parses the file fine |
 
---
 
## Reflection
 
- Having Terraform write the inventory removed a whole class of mistakes. The IPs Ansible used were the same values Terraform pinned in the DHCP reservations, so there was nothing to copy by hand and nothing to drift.
- The only failure was a credential, and the ad-hoc `win_ping` caught it in seconds, before any playbook ran. "Probe before you play" separated "my login is wrong" from "my playbook is wrong" exactly as the lab describes, and the client succeeding at the same moment proved the WinRM settings themselves were fine.
- Order matters on Windows. The DC had to resolve through itself before the forest existed, and the client had to use the DC for DNS before it could find the domain. The playbooks encode that order, so a rebuild repeats it correctly every time.
- The double run showed what idempotence looks like and where it stops. The modules (`win_hostname`, `win_dns_client`, `microsoft.ad.membership`) checked the current state and reported `ok`. The reboot has no `when:` condition and the verify script always reports `changed`, so the second run still restarted the client. Registering the join result and adding `when: join_result.reboot_required` to the reboot, plus `changed_when: false` on the verify, would bring the second run to `changed=0`.
- Logins have to follow the machine's state. The same host needed a local account before promotion or joining and a domain account after, which is why the logins belong in `host_vars/` rather than in the shared WinRM settings.
- Sharing a server shaped most of my changes: my own NAT network instead of a `default` that would have mixed with my partner's VMs, ports outside the range my previous lab still used, loopback-only consoles, and thin overlay disks so I didn't use up shared disk space.
---
 
## References
 
- Ansible. "Getting started with Ansible." https://docs.ansible.com/ansible/latest/getting_started/index.html
- Ansible. "How to build your inventory." https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
- Ansible. "Using Ansible and Windows." https://docs.ansible.com/ansible/latest/os_guide/intro_windows.html
- Ansible. "Introduction to ad hoc commands." https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html
- Ansible. "ansible.windows.win_ping module." https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_ping_module.html
- Ansible. "Ansible playbooks." https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html
- Ansible. "ansible.windows.win_feature module." https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_feature_module.html
- Ansible. "ansible.windows.win_reboot module." https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_reboot_module.html
- Ansible. "ansible.windows.win_dns_client module." https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_dns_client_module.html
- Ansible. "microsoft.ad.domain module." https://docs.ansible.com/ansible/latest/collections/microsoft/ad/domain_module.html
- Ansible. "microsoft.ad.membership module." https://docs.ansible.com/ansible/latest/collections/microsoft/ad/membership_module.html
- Wikipedia. "Ansible (software)." https://en.wikipedia.org/wiki/Ansible_(software)
- Wikipedia. "Active Directory." https://en.wikipedia.org/wiki/Active_Directory
- Terraform Registry. "dmacvicar/libvirt Provider." https://registry.terraform.io/providers/dmacvicar/libvirt/latest/docs
- Terraform Registry. "hashicorp/local: local_file." https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file
---
 
Tech Journal formatted with the assistance of Claude.ai
 