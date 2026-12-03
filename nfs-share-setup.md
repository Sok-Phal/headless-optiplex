# NFS share over ethernet: headless OptiPlex ↔ Mint laptop

So after getting the basic headless Debian Trixie setup done on the OptiPlex, I wanted a shared drive between it and my Linux Mint laptop over the ethernet cable again. Simple NFS, nothing fancy.

## The setup

| Machine | Role | OS | IP |
|---|---|---|---|
| OptiPlex (the "PC") | NFS server | Debian Trixie, headless | `192.168.50.10` |
| Laptop (the "host") | NFS client | Linux Mint | `192.168.50.11` |

I'm reusing the same subnet I already set up for SSH.

> **If you add or change IPs:** test that both machines can talk *before* moving on.
> ```bash
> ping -c 4 192.168.50.10   # from the laptop
> ping -c 4 192.168.50.11   # from the PC
> ```
> I skipped this since my working SSH connection was already proof. (If ufw on the laptop blocks ping or something, that's worth a look too.)

---

## 1. Install the packages

**On the PC** (SSH'd in):

```bash
sudo apt update && sudo apt install -y nfs-kernel-server
```

**On the laptop:**

```bash
sudo apt update && sudo apt install -y nfs-common
```

---

## 2. PC side (server)

### Make the shared folder

`/srv/nfs/<whatever_name_you_want>` seems to be the common spot. I went with `share`.

```bash
sudo mkdir -p /srv/nfs/share
```

### Hand ownership to my laptop user

First grab your UID and GID **on the laptop**:

```bash
id
# example: uid=1000(user) gid=1000(user) ...
```

Then **on the PC**, swap in those numbers:

```bash
sudo chown -R UID:GID /srv/nfs/share
# example: sudo chown -R 1000:1000 /srv/nfs/share
```

NFS (with its default security) matches users by **number**, not by name, so this is what keeps "permission denied" away.

### Export it, only to the laptop

```bash
echo "/srv/nfs/share 192.168.50.11(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
```

What's going on in there:

| Part | What it does |
|---|---|
| `/srv/nfs/share` | the folder being shared |
| `192.168.50.11` | the only client allowed in |
| `rw` | read and write |
| `sync` | server confirms a write only after it's actually saved to disk, so better data integrity |
| `no_subtree_check` | skips checking on every request that a file is still inside the exported subfolder. That check can cause trouble when open files get renamed, so turning it off is the usual (and default) choice |

> `tee -a` **appends**, so running it twice gives you a duplicate line. Check with `cat /etc/exports`.

### Apply and enable

```bash
sudo exportfs -ra
sudo systemctl enable --now nfs-server
```

### Open the firewall

I already had ufw on with only `22/tcp` open for SSH, so NFS needed its own rule:

```bash
sudo ufw allow from 192.168.50.11 to any port 2049 proto tcp
sudo ufw reload
sudo ufw status numbered   # make sure 2049 shows up
```

> **Why just 2049?** I'm using NFSv4, which only needs that one static TCP port. Way easier to get through a firewall than v3.

---

## 3. Laptop side (client)

### Make the mount point

```bash
sudo mkdir -p /mnt/debian_share
```

### Add the automount to `/etc/fstab`

This way Mint boots without hanging if the PC is offline, mounts only when I open the folder, and unmounts after 60 seconds idle.

```bash
echo "192.168.50.10:/srv/nfs/share  /mnt/debian_share  nfs  vers=4,noauto,x-systemd.automount,x-systemd.idle-timeout=60,_netdev  0  0" | sudo tee -a /etc/fstab
```

| Option | What it does |
|---|---|
| `vers=4` | use NFSv4 |
| `noauto` | don't mount it straight away at boot |
| `x-systemd.automount` | mount on first access |
| `x-systemd.idle-timeout=60` | unmount after 60s of nothing |
| `_netdev` | tells the system this one needs the network |

### Reload systemd

```bash
sudo systemctl daemon-reload
sudo systemctl restart remote-fs.target
systemctl status mnt-debian_share.automount   # should be active
```

If it's not active (or doesn't come back after a reboot), start it with `sudo systemctl start mnt-debian_share.automount`. If it keeps happening after reboots, try removing `noauto` from the fstab line, then `daemon-reload` again. `x-systemd.automount` still mounts on demand.

---

## 4. Test it

I just made and renamed a few files and folders to make sure nothing threw "permission denied".

```bash
cd /mnt/debian_share
touch test.txt
mv test.txt renamed.txt
mkdir test_folder
mv test_folder renamed_folder
ls -l
rm renamed.txt && rmdir renamed_folder
```

---

## Troubleshooting: permission denied

On the laptop:

```bash
ls -ld /mnt/debian_share/
```

You want something like:

```
drwxr-xr-x 3 user_name user_name ... /mnt/debian_share/
```

If the owner isn't your user, go back to the [ownership step](#hand-ownership-to-my-laptop-user) and redo the `chown` on the PC.
