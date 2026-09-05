<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Module 1: Enterprise Virtualization (Weeks 1–2)</h1>
<hr>
<h2>1. Intro to Virtualization</h2>
<ul>
<li><strong>Type-1 hypervisor</strong> (bare-metal): runs directly on hardware. Faster, used in production. <em>Ex: ESXi, Hyper-V, KVM, Proxmox</em></li>
<li><strong>Type-2 hypervisor</strong> (hosted): runs on top of an OS. Easier, used for dev/test. <em>Ex: VirtualBox, Workstation</em></li>
<li><strong>VM</strong> = full OS + kernel, strong isolation. <strong>Container</strong> = shares host kernel, lightweight, starts fast.</li>
<li>History: mainframes (1960s-70s) → VMware/x86 (1998) → KVM in Linux (2007) → cloud (AWS EC2, 2006).</li>
</ul>
<hr>
<h2>2. KVM/QEMU Stack</h2>
<ul>
<li><strong>KVM</strong> = kernel module, turns Linux into a hypervisor (needs Intel VT-x/AMD-V).</li>
<li><strong>QEMU</strong> = emulates devices (disk, net, GPU, USB).</li>
<li><strong>libvirt</strong> = management layer/API, used via <code>virsh</code>.</li>
</ul>
<img width="400" height="180" alt="image" src="https://github.com/user-attachments/assets/a840981f-da33-4884-82ca-75ddd9c313fe" />
<pre><code class="language-bash">lsmod | grep kvm
grep -E 'vmx|svm' /proc/cpuinfo | head -5
</code></pre>
<hr>
<h2>3. Installing KVM</h2>
<pre><code class="language-bash">grep -c -E '(vmx|svm)' /proc/cpuinfo
</code></pre>
<pre><code class="language-bash">sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \
  bridge-utils virtinst virt-manager cockpit cockpit-machines
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
sudo systemctl enable --now libvirtd
virsh list --all
</code></pre>
<pre><code class="language-bash">kvm-ok
lsmod | grep kvm
sudo virt-host-validate
</code></pre>
<img width="450" height="210" alt="image" src="https://github.com/user-attachments/assets/dbf07d3c-643e-4776-8977-41bc9775e6bf" />
<p><strong>Nested virtualization</strong> (running KVM inside a VM):</p>
<pre><code class="language-bash">sudo modprobe -r kvm_intel
sudo modprobe kvm_intel nested=1
echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-intel.conf
</code></pre>
<blockquote>
<p>Proxmox: set VM CPU type to <code>host</code> (not <code>qemu64</code>) to enable nesting.</p>
</blockquote>
<hr>
<h2>4. Managing VMs (virsh)</h2>
<pre><code class="language-bash">virsh list --all              # list VMs
virsh start ubuntu-server     # start
virsh shutdown ubuntu-server  # graceful stop
virsh destroy ubuntu-server   # force stop
virsh suspend / resume ubuntu-server

virsh dumpxml ubuntu-server &gt; ubuntu-server.xml   # export config
virsh define ubuntu-server.xml                    # import config
virsh undefine ubuntu-server                      # remove config

virsh console ubuntu-server   # serial console (Ctrl+] to exit)
virsh autostart ubuntu-server # enable autostart
</code></pre>
<blockquote>
<p><code>destroy</code> = force stop, config stays. <code>undefine</code> = deletes config (not disk).</p>
</blockquote>
<hr>
<h2>5. Creating VMs (virt-install)</h2>
<img width="820" height="430" alt="image" src="https://github.com/user-attachments/assets/88e231ab-c61b-42bd-96b2-d80c2453d47b" />
<pre><code class="language-bash">wget -P /var/lib/libvirt/images/ \
  https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso

virt-install \
  --name ubuntu-server --ram 4096 --vcpus 4 \
  --disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
  --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
  --os-variant ubuntu22.04 --network bridge=virbr0 \
  --graphics vnc,listen=127.0.0.1,port=-1 --boot uefi
</code></pre>
<blockquote>
<p>If it hangs on "waiting for installation to complete," finish via Cockpit (<code>https://serverIP:9090</code> → Virtual Machines).</p>
</blockquote>
<p><strong>Common pitfalls:</strong> forgetting <code>format=qcow2</code> (loses snapshots) · skipping Windows VirtIO driver ISO · using <code>--network default</code> (NAT only) · not enough RAM/disk.</p>
<hr>
<h2>6. Virtual Hardware</h2>
<ul>
<li><strong>VirtIO</strong> = paravirtualized drivers (blk, net, scsi, gpu, balloon, rng) — much faster than emulated hardware.</li>
<li><strong>qcow2</strong>: copy-on-write, supports snapshots/compression, small initial size. <strong>raw</strong>: fastest I/O, no snapshots, full size upfront.</li>
</ul>
<img width="411" height="204" alt="image" src="https://github.com/user-attachments/assets/8ff9ef50-bd73-4e34-a8dc-3f17d006f711" />

<pre><code class="language-bash">virsh snapshot-create-as --domain ubuntu-server --name "pre-upgrade"
virsh snapshot-list ubuntu-server
virsh snapshot-revert ubuntu-server --snapshotname "pre-upgrade"
</code></pre>
<pre><code class="language-bash">qemu-img resize /var/lib/libvirt/images/vm-disk.qcow2 +10G
growpart /dev/vda 1
resize2fs /dev/vda1   # ext4
</code></pre>
<hr>
<h2>7. Linux Network Bridging</h2>
<p>Bridge = software switch (Layer 2). Lets VMs get their own IP on the physical network instead of NAT.</p>
<blockquote>
<p>⚠️ Don't run on a remote system — kills the connection (resets on reboot).</p>
</blockquote>
<pre><code class="language-bash">sudo ip link add name br0 type bridge
sudo ip link set br0 up
sudo ip link set eno2 master br0
sudo ip addr add 192.168.1.100/24 dev br0
</code></pre>
<p>Persistent config → Netplan/NetworkManager. Legacy tool: <code>brctl addbr/addif/show</code>.</p>
<blockquote>
<p>Bridge traffic bypasses the host firewall by default — enable <code>bridge-nf-call-iptables</code> to fix.</p>
</blockquote>

## 8. libvirt Virtual Networks

| Type | Behavior |
|---|---|
| NAT (default) | Private IPs, outbound only, good for labs |
| Routed | Guest IPs visible externally |
| Isolated | No external connectivity at all |
| Bridge (macvtap) | Direct on physical network |

```bash
virsh net-list --all
virsh net-start isolated
virsh net-define isolated.xml
virsh net-dumpxml default
```

---

## 9. Network Segmentation

- **Management network**: isolated, admin-only (SSH, virsh, Cockpit).
- **LAN/Production**: app traffic, segmented by function.
- **DMZ**: public-facing services, limited access to internal network.
- **VLANs**: tag-based Layer 2 segmentation (1–4094), need a router to cross VLANs.

```bash
# Create a VLAN interface on Linux
sudo ip link add link enp0s3 name enp0s3.100 type vlan id 100
sudo ip link set enp0s3.100 up
sudo ip addr add 10.100.0.1/24 dev enp0s3.100
# Add a VLAN to a bridge
sudo ip link add link br0 name br0.100 type vlan id 100
sudo ip link set br0.100 up
```

> Simple model: management + production + DMZ, add VLANs as needed.

---

## 10. Docker Fundamentals

- **Image** = read-only template. **Container** = running instance + writable layer.
- Layers stack via OverlayFS — shared, efficient, fast to pull/start.

```bash
sudo apt install docker.io docker-compose-v2
docker pull nginx:latest
docker run -d --name web-server -p 8080:80 \
  -v /data/nginx/html:/usr/share/nginx/html:ro nginx:latest
docker ps
docker logs -f web-server
docker exec -it web-server /bin/bash
docker stop web-server && docker rm web-server
```

**Volumes:** named (Docker-managed, persistent) vs. bind mounts (host dir ↔ container, live editing).

**Networks:** `bridge` (default, isolated+NAT) · `host` (no isolation) · `macvlan` (own MAC) · `none`.

**Compose example:**
```yaml
services:
  web:
    image: nginx:latest
    ports: ["8080:80"]
    depends_on: [app]
  app:
    image: python:3.12-slim
    environment:
      - DATABASE_URL=postgres://db:5432/myapp
  db:
    image: postgres:15
    volumes: ["pg-data:/var/lib/postgresql/data"]
    environment:
      - POSTGRES_PASSWORD=secret
volumes:
  pg-data:
```

<img width="722" height="439" alt="image" src="https://github.com/user-attachments/assets/7330a409-7b94-401b-bd44-615a1759d75e" />

```bash
docker compose up -d
docker compose ps
docker compose down
```

Port mapping: `-p host_port:container_port` (e.g. `-p 8080:80`).

---

## 11. Backup Strategy

- **3-2-1 rule**: 3 copies, 2 media types, 1 offsite. (**3-2-1-1-0**: +1 immutable copy, 0 errors on verification.)
- **RPO** = how much data you can lose. **RTO** = how fast you must recover.

| Type | Speed to back up | Speed to restore | Storage |
|---|---|---|---|
| Full | Slowest | Fastest | Most |
| Incremental | Fastest | Slowest | Least |
| Differential | Moderate | Moderate | Moderate |

**KVM backup:**
```bash
virsh dumpxml myvm > backups/myvm.xml
virsh snapshot-create-as --domain myvm --name "backup-$(date +%Y%m%d)" --disk-only --atomic
cp /var/lib/libvirt/images/myvm.qcow2 backups/
virsh snapshot-delete myvm --snapshotname "backup-$(date +%Y%m%d)"
```

**Docker backup:**
```bash
docker save myimage:latest | gzip > backups/myimage-latest.tar.gz
docker run --rm -v myvolume:/data:ro -v $(pwd)/backups:/backup \
  alpine tar czf /backup/myvolume-backup.tar.gz -C /data .
```

> Untested backup = no backup. Run test restores monthly at minimum.