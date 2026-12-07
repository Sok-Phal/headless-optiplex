# wireless ssh into my headless optiplex with tailscale

> tl;dr: installed tailscale on both machines, let it through ufw, and now i can ssh into the optiplex over wifi from anywhere. no router fiddling, no port forwarding. just works.

## why i did this

i already used tailscale before as a simple self-hosted-ish vpn, and it worked great. my current setup was:

- **laptop**: linux mint
- **pc**: headless dell optiplex 3010, connected **only by ethernet cable**, accessed via plain `ssh`

that's fine at home, but it'd be nicer to ssh in wirelessly too (and from outside the house). tailscale gives both machines a private ip on a shared network, so i can reach the optiplex without caring what network i'm on.

## setup

### 1. on the pc (optiplex)

install tailscale and bring it up:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`tailscale up` prints a login link, open it in a browser and authenticate the machine.

then let the tailscale interface through ufw so ssh doesn't get blocked:

```bash
sudo ufw allow in on tailscale0
sudo ufw reload
```

grab the pc's tailscale ip, we'll need it later to ssh in:

```bash
tailscale ip -4
```

### 2. on the laptop

same thing as the pc:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale ip -4
```

### 3. test the connection

ping the optiplex through tailscale. if the output has the word **pong** in it, we're good:

```bash
tailscale ping <optiplex_tailscale_ip>
```

### 4. ssh in

```bash
ssh <optiplex_user>@<optiplex_tailscale_ip>
```

done. wireless ssh unlocked.

## heads up: node keys expire

tailscale uses **node keys** on each machine, and that's basically what makes the laptop <-> pc connection work (i don't know every detail, but that's the gist). the catch:

- by default, node keys **expire after 180 days**
- when a key expires, the machine drops off the tailnet until it re-authenticates, which is a real pain on a headless box since i'd have to get to it some other way (hello again, ethernet)

### fix: disable key expiry for the machine

1. open the tailscale **admin console**
2. go to the **Machines** section in the sidebar
3. find the machine you want (esp. the headless optiplex)
4. click the **three dots** on its row
5. click **Disable key expiry**

do this for the optiplex at least, so it never locks me out.

## quick cheat sheet

| what | command |
| --- | --- |
| install tailscale | `curl -fsSL https://tailscale.com/install.sh \| sh` |
| connect machine | `sudo tailscale up` |
| show my tailscale ipv4 | `tailscale ip -4` |
| allow tailscale in ufw | `sudo ufw allow in on tailscale0 && sudo ufw reload` |
| test connection | `tailscale ping <optiplex_tailscale_ip>` |
| ssh in | `ssh <optiplex_user>@<optiplex_tailscale_ip>` |

## things worth remembering

- ethernet ssh still works as before, tailscale is just an extra way in
- the ufw rule only opens the `tailscale0` interface, not the whole world
- no pong on the ping? check that `tailscale up` ran on **both** machines and that both show up in the admin console
