---
title: Deploy OpenZiti on a home server
sidebar_label: Deploy on a home server
---

This guide walks you through deploying a self-hosted OpenZiti network on a Linux server behind a residential internet
connection. When complete, you'll have a zero trust SSH tunnel from any device back to your home server — no VPN,
no SSH port exposed to the internet.

Deploying at home differs from a cloud VM in two ways: your server is behind NAT and a consumer router, and your ISP
assigns a dynamic public IP that can change at any time. This guide handles both.

## What you're building

- A **controller** and **edge router** running on your home server as `systemd` services
- **ZAC** (Ziti Admin Console) for managing the network from a browser
- An **SSH service** your client device can reach through the encrypted overlay from anywhere
- **Ziti Desktop Edge** on a Windows client to enroll and tunnel traffic

## Prerequisites

- A Linux server on your home network with root or `sudo` access
- A consumer router with port forwarding capability
- A Windows client machine (Linux and macOS clients are also supported — the enrollment process is the same)

---

## Phase 1 — Network prerequisites

Before running the OpenZiti installer, set up the network layer. The PKI (certificate infrastructure) that OpenZiti
generates has your server's advertised address baked in at install time. If that address changes later, you'll need to
reinstall. A few minutes here avoids that.

### Assign a static LAN IP to your server

Your router assigns IP addresses via DHCP, and without a reservation it may give your server a different address after
a reboot. Reserve a fixed LAN IP by tying a **DHCP reservation** (sometimes called a static DHCP lease) to your
server's MAC address.

Find your server in your router's client list, locate its MAC address, and assign it a permanent IP — for example,
`192.168.1.50`. The steps vary by router brand, but the concept is the same: a permanent binding between the MAC
address and the IP so DHCP never reassigns it.

### Set up dynamic DNS

Residential ISPs reassign your public IP periodically. A dynamic DNS (DDNS) service gives you a stable hostname that
updates automatically when your IP changes. OpenZiti's PKI is baked with a hostname, not an IP, precisely so you're
protected when this happens.

[DuckDNS](https://www.duckdns.org) is a free option. Sign in, create a subdomain (for example, `my-server.duckdns.org`),
and copy your account token. Then set up the updater script on your server:

```bash
mkdir ~/duckdns && cd ~/duckdns
```

Create the script — replace `YOUR_SUBDOMAIN` and `YOUR_TOKEN`:

```bash
cat > ~/duckdns/duck.sh << 'EOF'
echo url="https://www.duckdns.org/update?domains=YOUR_SUBDOMAIN&token=YOUR_TOKEN&ip=" | curl -k -o ~/duckdns/duck.log -K -
EOF
chmod 700 ~/duckdns/duck.sh
```

Test it — should write `OK` to the log:

```bash
~/duckdns/duck.sh && cat ~/duckdns/duck.log
```

Schedule it to run every 5 minutes:

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1") | crontab -
```

Verify the hostname resolves to your home's public IP before moving on:

```bash
dig +short YOUR_SUBDOMAIN.duckdns.org
```

Other DDNS providers — No-IP, Cloudflare with a dynamic update script, and others — work just as well. The only
requirement is a stable, publicly resolvable hostname pointing at your home's public IP.

### Forward ports on your router

Your router's firewall drops inbound traffic unless you create forwarding rules telling it which LAN device to send
each port to. OpenZiti needs four ports forwarded to your server's LAN IP:

| Port       | Purpose                                                                                    |
|------------|--------------------------------------------------------------------------------------------|
| `8440/tcp` | Controller fabric — the edge router connects here to receive its configuration             |
| `8441/tcp` | Controller edge API — clients authenticate and establish sessions here                     |
| `8442/tcp` | Edge router — encrypted overlay traffic flows through here                                 |
| `8443/tcp` | ZAC web console (optional — only needed for browser access from outside your home network) |

In your router's UI, find the port forwarding section (labeled **Port Forwarding**, **Virtual Server**, or **NAT**
depending on the brand). Create one rule per port, forwarding each to your server's LAN IP on the same port number.

### Verify connectivity before installing

With the rules in place, confirm they're actually working before running expressInstall. Use an online port checker
(search "open port checker") from a device outside your home network — a phone on mobile data works. Test each of the
four ports against your DDNS hostname.

Interpreting the results at this stage:

- **"Closed" or "refused"**: the packet reached your server but nothing is listening yet — this is the correct result.
  Port forwarding is working.
- **"Timed out"**: your router dropped the packet. Go back and check the forwarding rules.
- **"Open"**: something is already listening on that port (unexpected before the install).

Verifying now means that if something goes wrong after expressInstall, you know whether the problem is the network or
OpenZiti — not both at once.

---

## Phase 2 — Install with expressInstall

Install `jq` first — the installer requires it:

```bash
sudo apt install -y jq
```

Set the environment variables before running the installer. Use your DDNS hostname for the advertised addresses — the
PKI SANs are generated with these values and can't be changed without reinstalling.

```bash
export EXTERNAL_DNS="YOUR_SUBDOMAIN.duckdns.org"
export EXTERNAL_IP="$(curl -s eth0.me)"
export ZITI_CTRL_EDGE_IP_OVERRIDE="${EXTERNAL_IP}"
export ZITI_CTRL_ADVERTISED_ADDRESS="${EXTERNAL_DNS}"
export ZITI_CTRL_ADVERTISED_PORT=8440
export ZITI_CTRL_EDGE_ADVERTISED_ADDRESS="${EXTERNAL_DNS}"
export ZITI_CTRL_EDGE_ADVERTISED_PORT=8441
export ZITI_ROUTER_ADVERTISED_ADDRESS="${EXTERNAL_DNS}"
export ZITI_ROUTER_IP_OVERRIDE="${EXTERNAL_IP}"
export ZITI_ROUTER_PORT=8442
```

Run the installer:

```bash
source /dev/stdin <<< "$(wget -qO- https://get.openziti.io/ziti-cli-functions.sh)"; expressInstall
```

This installs the controller and edge router, generates all PKI, and starts both processes in the foreground. Leave
this terminal open and move to Phase 3.

---

## Phase 3 — Persist with systemd

expressInstall started the controller and router as foreground processes — they'll stop when you close the terminal or
reboot. Hand them off to `systemd` to run as permanent background services:

```bash
# Stop the foreground processes
stopRouter
stopController

# Generate systemd unit files
createControllerSystemdFile
createRouterSystemdFile "${ZITI_ROUTER_NAME}"

# Install and enable
sudo cp "${ZITI_HOME}/${ZITI_CTRL_NAME}.service" /etc/systemd/system/ziti-controller.service
sudo cp "${ZITI_HOME}/${ZITI_ROUTER_NAME}.service" /etc/systemd/system/ziti-router.service
sudo systemctl daemon-reload
sudo systemctl enable --now ziti-controller
sudo systemctl enable --now ziti-router
```

Verify both services are running:

```bash
sudo systemctl status ziti-controller --no-pager
sudo systemctl status ziti-router --no-pager
```

Both should show `active (running)`. The controller and router now restart automatically if the server reboots.

---

## Phase 4 — Install ZAC

ZAC is the browser-based admin UI for managing identities, services, and policies. expressInstall doesn't include it —
download and enable it separately.

```bash
# Download the latest ZAC release
wget https://github.com/openziti/ziti-console/releases/latest/download/ziti-console.zip

# Restore env vars if you're in a new shell
source ${HOME}/.ziti/quickstart/$(hostname -s)/$(hostname -s).env

# Unzip into the controller's working directory
unzip -d ${ZITI_HOME}/console ./ziti-console.zip
```

Open the controller config at `${ZITI_HOME}/$(hostname -s).yaml`. Find the `zac` binding in the `edge-management` web
section — it's pre-staged but commented out. Uncomment the four lines:

```yaml
      - binding: zac
        options:
          location: ./console
          indexFile: index.html
```

Restart the controller to pick up the change:

```bash
sudo systemctl restart ziti-controller.service
```

ZAC is now available at `https://YOUR_SUBDOMAIN.duckdns.org:8441/zac/`. Sign in with username `admin` and the password
you set during expressInstall.

:::note
TLS warnings in your browser are expected — expressInstall generates a self-signed CA. Accept the warning to proceed.
:::

:::note
In this setup ZAC runs on port `8441` (the controller's management API port), not `8443`. Port `8443` is used only
when running ZAC as a separate Docker container.
:::

---

## Phase 5 — Configure the SSH service

When you first sign in to ZAC you'll see two identities (the admin user and the edge router's own identity) and one
router. OpenZiti is running but not routing anything yet.

In OpenZiti, a **service** defines something you want to reach securely through the overlay. This phase creates an SSH
service so your client can reach your server's SSH daemon through the tunnel — without SSH ever being exposed directly
to the internet.

### Create a client identity

1. In ZAC go to **Identities** → **Add**.
2. Name it something that identifies your client device — for example, `my-laptop`.
3. Leave everything else as default and save.
4. Click into the identity and download the **enrollment JWT**. You'll need this file in Phase 6 to register the
    client with the network.

### Create the SSH service

1. In ZAC go to **Services** → **Add** and fill in the fields:

    - **Service name**: `ssh-my-server`
    - **What identities can access this**: `my-laptop`
    - **SDK only** (access side): off
    - **Address**: `my-server.svc` — this is the hostname your client will SSH to once the tunneler is running.
        It's an invented name; the tunneler intercepts connections to it.
    - **Port**: `22`

2. For the hosting configuration — where the edge router forwards traffic once it arrives through the tunnel:

    - **What identities can host it**: select the edge router identity (created during expressInstall, named after
        your server)
    - **SDK only** (host side): off
    - **Protocol**: TCP
    - **Address**: `localhost`
    - **Port**: `22`

    The edge router runs on the same machine as the SSH server. From its perspective, SSH is at `localhost:22`.

### Verify the policies

When you filled in the access and hosting identities, ZAC automatically created two service policies:

- A **dial policy** — gives `my-laptop` permission to connect to `ssh-my-server`
- A **bind policy** — gives the edge router identity permission to host `ssh-my-server`

Go to **Policies** in ZAC and confirm both policies reference `ssh-my-server`.

---

## Phase 6 — Set up the client

1. Download and install **Ziti Desktop Edge for Windows** from the
    [GitHub releases page](https://github.com/openziti/desktop-edge-win/releases).
2. Open Ziti Desktop Edge and import the enrollment JWT you downloaded in Phase 5.
3. The identity enrolls and shows as connected.

The tunneler now intercepts connections to `my-server.svc` and routes them through the encrypted overlay to your home
server.

---

## Test the connection

Open a terminal on your client and connect:

```bash
ssh root@my-server.svc
```

The tunnel works identically whether you're on your home network or a remote connection — OpenZiti routes through the
overlay regardless of which network you're on.

To confirm the connection is going through the tunnel, run this on the server after connecting:

```bash
echo $SSH_CLIENT
```

You'll see `::1 <port> 22` — the loopback address, not your public IP. The edge router forwards all tunneled traffic
to `localhost:22`, so `sshd` always sees connections arriving from localhost. A direct SSH connection (bypassing the
tunnel) would show your actual public IP instead.

:::tip
With Ziti Desktop Edge running and the identity connected, you can also connect with **VS Code Remote SSH**: add
`ssh root@my-server.svc` as a host and connect as you would any other remote machine.
:::

---

## Verify network health from the CLI

```bash
# Restore env vars in a new shell
source ~/.ziti/quickstart/$(hostname -s)/$(hostname -s).env

# Sign in to the controller
ziti edge login ${ZITI_CTRL_EDGE_ADVERTISED_ADDRESS}:${ZITI_CTRL_EDGE_ADVERTISED_PORT} \
  -u $ZITI_USER -p $ZITI_PWD -y

# Confirm all identities are enrolled
ziti edge list identities

# Check for active sessions (empty is normal when no traffic is flowing)
ziti edge list sessions
```

Expected identities:

| Name                        | Type    |
|-----------------------------|---------|
| `Default Admin`             | Default |
| `<your-server>-edge-router` | Router  |
| `my-laptop`                 | Default |

---

## Troubleshooting

**Tunneler shows connected but SSH times out**

Check that the controller and router are still running:

```bash
sudo systemctl status ziti-controller ziti-router --no-pager
```

Verify the DDNS hostname still resolves to your current public IP:

```bash
dig +short YOUR_SUBDOMAIN.duckdns.org
```

**Port checker shows "timed out" after install**

Your router's forwarding rules aren't passing traffic. Confirm the destination IP in each rule matches your server's
current LAN IP.

**Env vars missing in a new shell**

Source the env file:

```bash
source ~/.ziti/quickstart/$(hostname -s)/$(hostname -s).env
```

**ZAC not reachable after reboot**

Confirm the controller service is up:

```bash
sudo systemctl status ziti-controller --no-pager
```

---

## Key notes

- **Your DDNS hostname must resolve publicly before you run expressInstall.** The PKI SANs are baked at install time.
  If the hostname isn't resolving yet, wait until it is or use your public IP and plan to reinstall later if the IP
  changes.
- **ZAC runs on port `8441` in this setup**, not `8443`. Port `8443` is used only when running ZAC as a separate
  Docker container.
- **Env vars don't persist across sessions.** Source the `.env` file any time you open a new shell on the server.
- **The controller and router restart automatically after reboot** once `systemd` is configured — no intervention
  needed.
