<img width="800" alt="IMG_20261129_154728" src="https://github.com/user-attachments/assets/06f788a3-3916-493f-8a76-3cb29f0aad7b" />

# Turning an old monitor-less OptiPlex into a headless SSH box

Notes from my own attempt at getting an old PC useful again without a monitor. It took a lot of trial and error (and two corrupted installs), so I'm writing it all down in the order that actually works.

## The situation

**Gear I had:**
- Dell Inspiron 3480 laptop (the host, running Linux)
- Dell OptiPlex 3010, **no monitor**, legacy/CSM BIOS, 2GB RAM, old CPU, no dGPU
- Ethernet cable
- TP-Link Archer T2U Nano Wi-Fi USB adapter
- 1TB external 2.5" HDD + its USB adapter

**The problems:**
- No HDMI or VGA-to-HDMI adapter, so no way to see the PC's screen.
- Remote desktop is out. 2GB RAM and no GPU would struggle, so I'm going CLI-only over SSH.
- The OptiPlex's own drive has Linux Mint on it, but the BIOS has always had trouble finding the bootloader. I used to have to type my way through GRUB by hand. Can't do that blind, so I can't trust that install.
- How do you install an OS on a PC with no screen? You don't. You install it somewhere else and move the drive.

## The plan

1. Plug the **external 2.5" HDD** into my laptop.
2. Use **VirtualBox with a raw disk** so the VM installs Debian directly onto that physical drive.
3. Pre-configure everything inside the VM (SSH, static IP, drivers, hardening).
4. Move the drive into the OptiPlex, plug the ethernet cable between the laptop and the PC, boot, and SSH in.

### Why this works

- **2.5" drive in a desktop:** totally fine. The PSU gives it what it needs through SATA, so no worries there.
- **Why I didn't use the PC's own 3.5" drive:** my USB adapter only supports 2.5" drives (5V). A 3.5" drive needs 12V too. I looked at hacking power from the laptop charger or a barrel plug and the advice was "that's a good way to fry something", so I skipped it.
- **Why a VM:** a normal install needs two drives, one for the installer and one for the target. I only have one spare drive. Booting a VM from the ISO and pointing it at the physical drive gets around that.

---

## Part 1: Prep the external drive on the laptop

Plug the drive in, then find its device node:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```

Mine was `/dev/sdb`. **Double-check yours.** Everything below writes to the whole disk, so picking the wrong one would be very bad.

I wiped the drive and made one partition (any filesystem is fine, the Debian installer redoes it anyway).

Make sure nothing on it is mounted:

```bash
sudo umount /dev/sdb* 2>/dev/null || true
lsblk /dev/sdb
```

> **Why unmount?** I still need to dig into this properly, but my understanding is that if the host has the filesystem mounted while the VM writes to the raw disk, both are changing the same disk without knowing about each other, and that corrupts it.

Make sure my user can read and write the raw disk. I didn't strictly have to do this, but it's what the guides say:

```bash
sudo usermod -aG disk,vboxusers "$USER"
```

(Log out and back in for it to apply.)

## Part 2: Create the raw disk VMDK

This makes a small descriptor file that points VirtualBox at the real drive:

```bash
sudo VBoxManage createmedium disk \
  --filename "$HOME/debian-hdd.vmdk" \
  --format=VMDK --variant=RawDisk \
  --property RawDrive=/dev/sdb

ls -lh "$HOME/debian-hdd.vmdk"
```

Because I ran it with `sudo`, the file ended up owned by root and VirtualBox complained when I tried to use it. Fix:

```bash
sudo chown "$USER":"$USER" "$HOME/debian-hdd.vmdk"
chmod 660 "$HOME/debian-hdd.vmdk"
ls -l "$HOME/debian-hdd.vmdk"
```

Check my user can actually write to the disk:

```bash
test -r /dev/sdb -a -w /dev/sdb && echo "sdb writable" || echo "re-login needed for disk group"
```

## Part 3: Create the VM

In VirtualBox:

- **RAM:** 4GB, **CPUs:** 4
- **EFI: OFF**. The OptiPlex is legacy/CSM BIOS, so the install has to be BIOS/MBR style.
- **Storage:** choose "use an existing virtual hard disk file". The picker only showed `.vdi` files, so I had to hit **Add** and browse to `~/debian-hdd.vmdk`.
- **Network:** NAT (default).

Before every VM start, re-check nothing is mounted:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT /dev/sdb
sudo umount /dev/sdb* 2>/dev/null || true
```

## Part 4: Install Debian 13 (Trixie), CLI only

- Boot the Debian netinst ISO in the VM and pick the graphical installer.
- Go through the steps **in order**. I skipped around once and the base system install failed, so I had to wipe and restart.
- In software selection: **no desktop environment**, only "standard system utilities".
- **Tip for next time:** also tick **SSH server** here. It would have saved a step later.

## Part 5: First boot setup inside the VM

Debian minimal doesn't ship with `sudo`. Log in and fix that:

```bash
su -
apt update && apt install -y sudo
usermod -aG sudo my_username
```

Reboot the VM, log back in, and `sudo apt update` should work.

### SSH into the VM from my laptop

Typing a ton of commands into the VirtualBox window is annoying, so I used port forwarding to SSH in from the host.

VirtualBox → VM Settings → Network → Advanced → Port Forwarding:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|------|----------|-----------|-----------|----------|------------|
| ssh  | TCP      | 127.0.0.1 | 2222      | *(blank)* | 22        |

Inside the VM:

```bash
sudo apt update && sudo apt install -y openssh-server avahi-daemon
sudo systemctl is-enabled ssh avahi-daemon
sudo systemctl is-active ssh avahi-daemon
```

> `avahi-daemon` was suggested alongside it. It does mDNS, which lets me reach the machine as `hostname.local` instead of an IP. Handy but optional.

On the laptop:

```bash
ssh -p 2222 my_debian_username@127.0.0.1
```

(No `sudo` needed here. I originally ran it with sudo, which just made me type my laptop password for no reason.) Say yes to the fingerprint prompt the first time.

### Static IP for the ethernet link

A direct laptop-to-PC cable has no DHCP server, so I gave both sides fixed IPs. The PC gets `192.168.50.10`, the laptop gets `192.168.50.11`.

```bash
sudo apt update && sudo apt install -y network-manager

sudo nmcli connection add type ethernet ifname "*" con-name "headless-eth" \
  ipv4.addresses 192.168.50.10/24 ipv4.method manual ipv6.method ignore

sudo nmcli -t -f connection.id,ipv4.addresses connection show headless-eth
```

Should print `connection.id:headless-eth` and `ipv4.addresses:192.168.50.10/24`.

I used `ifname "*"` so the profile matches any ethernet interface. The NIC will probably be named differently on the real PC than in the VM, and this way I don't have to know the name in advance.

### Wi-Fi driver for the Archer T2U Nano

Once the drive was in the PC, I had no internet. Debian doesn't include a driver for this adapter. Sharing internet over the same ethernet cable seemed too complicated, so I installed the driver ahead of time instead (back in the VM):

```bash
sudo apt update && sudo apt install -y git dkms build-essential bc linux-headers-$(uname -r)

git clone https://github.com/morrownr/8821au-20210708.git
cd 8821au-20210708
sudo sh install-driver.sh
```

I said **no** when it asked about editing the driver options.

### Firewall (installed now, enabled later)

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw status      # inactive for now
```

## Part 6: Laptop network settings

On the laptop (GNOME settings in my case): **Network → Wired → gear icon → IPv4**:

- Method: **Manual**
- Address: `192.168.50.11`
- Netmask: `255.255.255.0`
- Gateway: leave blank

## Part 7: Move the drive and boot

1. Shut down the VM and **fully close VirtualBox** so nothing is still touching the disk.
2. Unplug the drive, take it out of the adapter, and install it in the OptiPlex.
3. Plug the ethernet cable between the laptop and the PC.
4. Boot the PC and wait about a minute.

```bash
ssh my_debian_username@192.168.50.10
```

If I get in, it worked. 🎉

---

## Part 8: Hardening

Since this will sit on a network, I locked things down. **Do this over SSH on the real PC, and don't close your working session until you've tested everything.** With no monitor, if I lock myself out I have to pull the drive and go back to the VM.

### Laptop side

Remove my user from the `disk` group, since I only needed it for the raw disk:

```bash
sudo gpasswd -d "$USER" disk
```

Basic firewall:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw show added
sudo ufw enable
```

(Honestly, port 22 on the *laptop* is only needed if I want to SSH *into* the laptop. Connecting out to the PC works without it.)

### SSH key login

On the laptop, check for an existing key and make one if needed:

```bash
ls -al ~/.ssh
ssh-keygen -t ed25519
ls -la ~/.ssh/*.pub
```

Copy it to the PC:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub <user>@<pc_ip>
```

`Number of key(s) added: 1` means it worked. Test it in a **second terminal**:

```bash
ssh -i ~/.ssh/id_ed25519 -o PubkeyAuthentication=yes -o PreferredAuthentications=publickey <user>@<pc_ip>
```

### Disable password and root login (on the PC)

Back up the config first, then add a drop-in file:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F)

cat << 'EOF' | sudo tee /etc/ssh/sshd_config.d/99-hardening.conf
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
EOF
```

Check the syntax (silent means good), confirm the settings, then reload:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication'
sudo systemctl reload ssh
```

Test in two terminals:

```bash
# should work
ssh <user>@<pc_ip>

# should FAIL with "Permission denied (publickey)"
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <user>@<pc_ip>
```

### Firewall on the PC

Allow SSH **before** enabling, otherwise I cut off my own connection:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```

### fail2ban

Probably overkill for a single cable between two machines, but I wanted to learn how it works:

```bash
sudo apt update && sudo apt install -y fail2ban
fail2ban-client --version

cat << 'EOF' | sudo tee /etc/fail2ban/jail.local
[sshd]
enabled = true
port = ssh
backend = systemd
maxretry = 4
findtime = 10m
bantime = 1h
EOF

ls -la /etc/fail2ban/jail.local
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

`backend = systemd` is there because a minimal Debian doesn't write `/var/log/auth.log`. fail2ban reads the journal instead.

---

## Things that went wrong (so future me doesn't repeat them)

**1. Skipping around in the Debian installer.**
Base system install failed. Fix: reformat the drive and redo the whole install, in order.

**2. The USB adapter randomly disconnected, three times.**
- Twice during install, once while booting. The drive got corrupted each time.
- The first two times `fsck` fixed it. The third time it was worse.
- My guess is that it's a flaky adapter, cable or port, or not enough power. Next time I'd try another USB port (directly on the laptop, no hub), another cable, or a powered hub.

**3. No internet after moving the drive to the PC.**
Debian had no driver for the Wi-Fi dongle. That's why Part 5 has the driver install.

### Recovery: BusyBox / initramfs shell after a bad disconnect

Check the devices, then run a **read-only** fsck first to see what's wrong:

```bash
lsblk -f
sudo fsck -n /dev/sdb1
```

If it's really bad (mine showed a bad superblock), repair it. `-y` says yes to every fix, so only use it once you've accepted that the data may be changed:

```bash
sudo e2fsck -y /dev/sdb1
```

(`fsck` on ext4 just calls `e2fsck` under the hood. I'm not sure exactly what it changed, but it got the drive mounting again.)

### Recovery: stuck at the GRUB prompt

After the bad corruption, the VM only got as far as `grub>`. Here's what got me back in.

List what GRUB can see:

```
ls
```

Mine showed `(hd0)`, `(hd0,msdos1)`, `(hd0,msdos3)`, and `/boot/grub` lived on `(hd0,msdos1)`. First try loading the normal config:

```
set root=(hd0,msdos1)
set prefix=(hd0,msdos1)/boot/grub
normal
```

That just dumped me back at the prompt, so I booted the kernel by hand:

```
ls (hd0,msdos1)/boot
linux (hd0,msdos1)/boot/vmlinuz-6.12* root=/dev/sda1 ro
initrd (hd0,msdos1)/boot/initrd.img-6.12*
boot
```

Once I was logged in, I fixed GRUB properly:

```bash
sudo update-grub
sudo grub-install /dev/sda
```

`/dev/sda` is the whole disk as the VM sees it, not a partition. Installing GRUB to the MBR also happens to be what a legacy BIOS wants, which should help with the old "BIOS can't find the bootloader" problem I had.

---

## Quick checklist for next time

- [ ] Right device node (`lsblk`), nothing mounted
- [ ] VMDK created, owned by my user
- [ ] VM set to **non-EFI**
- [ ] Debian installed with **SSH server** + no desktop
- [ ] `sudo` set up, user in the `sudo` group
- [ ] `openssh-server` enabled
- [ ] Static IP profile `headless-eth` (192.168.50.10/24)
- [ ] Wi-Fi driver installed
- [ ] Laptop wired set to 192.168.50.11/24
- [ ] SSH key copied **and tested** before disabling passwords
- [ ] `ufw allow 22/tcp` **before** `ufw enable`
- [ ] VM shut down and VirtualBox closed before pulling the drive

## Still to figure out

- **Why the raw disk must be unmounted:** read up on this properly instead of guessing.
- **Sharing the laptop's internet over the ethernet cable:** might be simpler than I thought.
- **Auto-mount the external drive for storage:** it's 1TB, so this PC could double as a small file server.
