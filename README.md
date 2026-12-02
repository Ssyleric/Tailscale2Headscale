# Tailscale2Headscale
# Headscale + Tailscale – Homelab Migration

> ⚠️ **Public / anonymized version**
> All the domain names, IPs and keys were replaced by **placeholders**.
> Replace all the `<...>` values with yours before using this document.

---

## 1. Objective

Set up a **self-hosted Tailscale control** with **Headscale** to replace the Tailscale SaaS control plane, while:

- keeping the standard Tailscale clients (Linux, macOS, Android, Home Assistant, etc.);
- centralizing the management on a Headscale server reachable through HTTPS;
- avoiding the classic bugs (wrong port, wrong `--login-server`, expired keys, etc.).

This README summarizes:

- the chosen architecture;
- the Headscale configuration (service + Web admin + reverse proxy);
- the configuration of the Tailscale clients;
- the problems encountered and the solutions to avoid falling into them again.

---

## 2. Global architecture

### 2.1. Components

- **Headscale server**

  - Type: LXC / Linux VM (Debian-like)
  - Role: `headscale` server + Web UI (headscale-admin)
  - Local IP: `<HEADSCALE_LAN_IP>` (e.g.: `192.168.1.xxx`)
  - Internal name: `<HEADSCALE_HOSTNAME>` (e.g.: `headscale`)
- **Reverse proxy (optional but recommended)**

  - Software: `caddy` (or nginx/traefik)
  - Headscale internal HTTP port: `8080`
  - Public HTTPS port: `443`
  - Domain name: `<HEADSCALE_PUBLIC_FQDN>` (e.g.: `headscale.example.com`)
  - Certificates: Let's Encrypt or equivalent
- **Tailscale clients**

  - Proxmox VE server: `<PVE_HOST>`
  - Proxmox Backup Server: `<PBS_HOST>`
  - NAS (OMV or other): `<NAS_HOST>`
  - Containers / VMs: `<CT_DOCKER_PTR>`, `<CT_JENKINS>`, etc.
  - Home Assistant: Tailscale add-on
  - macOS: official Tailscale client
  - Android: official Tailscale app

All these machines talk to the **control plane**: `https://<HEADSCALE_PUBLIC_FQDN>`.

---

## 3. Installation of Headscale (server)

### 3.1. Prerequisites

On the Headscale machine (LXC/VM):

```bash
apt update
apt install -y headscale sqlite3 ca-certificates curl
```

Create the configuration directory:

```bash
mkdir -p /etc/headscale
```

### 3.2. Configuration file `config.yaml` (example)

> ⚠️ **Important:** Adapt the values `server_url`, `listen_addr`, `grpc_listen_addr`, `db_path`, etc.

```yaml
# /etc/headscale/config.yaml
server_url: "https://<HEADSCALE_PUBLIC_FQDN>"
listen_addr: "0.0.0.0:8080"
grpc_listen_addr: "0.0.0.0:50443"

ip_prefixes:
  - "100.64.0.0/10"

derp:
  server:
    enabled: true
    region_id: 999
    region_code: "homelab"
    region_name: "Homelab DERP"
  paths: []

# SQLite database (simple to manage for a homelab)
db_type: "sqlite"
db_path: "/var/lib/headscale/db.sqlite"

tls_cert_path: ""
tls_key_path: ""

log:
  level: "info"

dns_config:
  override_local_dns: false
  magic_dns: false
```

### 3.3. systemd service

The Debian package generally provides a `headscale.service` service.
Check:

```bash
systemctl enable --now headscale
systemctl status headscale --no-pager
```

---

## 4. Web admin: headscale-admin

### 4.1. Folder and configuration

Headscale-admin is generally served by a web server (caddy/nginx), often from:

```bash
/var/www/headscale-admin
```

or:

```bash
/opt/headscale-admin
```

This UI connects to the Headscale API (port `8080` in our case).

---

## 5. Reverse proxy (Caddy)

> This is where we had trouble: mix of the ports `80` and `8080`.
> Result: Tailscale clients that pointed to `:8080` while the proxy was listening on `:80` → 404 or connection impossible.

### 5.1. Example of Caddy configuration

```bash
# /etc/caddy/Caddyfile

<HEADSCALE_PUBLIC_FQDN> {
    encode gzip

    # Headscale API proxy (internal port 8080)
    reverse_proxy /api/* 127.0.0.1:8080

    # Static headscale-admin UI
    root * /var/www/headscale-admin
    file_server
}
```

### 5.2. Critical points

- The **Headscale server** listens on `:8080`.
- The **reverse proxy** listens on **:443** (and :80 for HTTP → redirect to 443).
- The Tailscale clients **do not need the port** in `--login-server` if they go through standard HTTPS: `--login-server=https://<HEADSCALE_PUBLIC_FQDN>`
- If you decide to keep a non-standard port (`:8443` for example), **it must be set everywhere**:
  - in the `server_url` of Headscale;
  - in `--login-server=` on the client side;
  - in the reverse proxy configuration.

---

## 6. User and key management in Headscale

### 6.1. Create a user

```bash
headscale users create <USERNAME>
headscale users list
```

Example:

```bash
headscale users create syleric
```

### 6.2. Create a preauth key

```bash
headscale preauthkeys create --user <USER_ID> --reusable --ephemeral=false
```

Example:

```bash
headscale users list
# ID | Name | Username | Email | Created
# 1  |      | $user  |       | ...

headscale preauthkeys create --user 1 --reusable --ephemeral=false
# -> returns a key like: 548fd8... (do not put it here in clear text)
```

> 🔁 If you doubt a key, you can **regenerate** it and delete the old one.

---

## 7. Registration of the Tailscale clients

### 7.1. Global scheme

For each machine, we do:

```bash
tailscale logout || true
tailscale down || true

tailscale up \
  --login-server=https://<HEADSCALE_PUBLIC_FQDN> \
  --auth-key=<PREAUTH_KEY> \
  --accept-dns=false \
  --accept-routes=false \
  --reset
```

> We use `--accept-dns=false` to prevent Headscale from overriding the local DNS of the homelab,
> and `--accept-routes=false` as long as we do not set up subnet routes pushed through Headscale.

---

## 8. Special case: macOS

### 8.1. Use the macOS Tailscale binary

From the Mac:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale status
/Applications/Tailscale.app/Contents/MacOS/Tailscale logout || true
/Applications/Tailscale.app/Contents/MacOS/Tailscale down || true
```

Then:

```bash
sudo /Applications/Tailscale.app/Contents/MacOS/Tailscale up \
  --login-server=https://<HEADSCALE_PUBLIC_FQDN> \
  --auth-key=<PREAUTH_KEY> \
  --accept-dns=false \
  --accept-routes=false \
  --reset
```

If the key is valid and the `--login-server` is reachable, you should see:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale status
# 100.64.0.X  <MAC_HOSTNAME>  <USER>  macOS  -
```

---

## 9. Special case: Home Assistant (Tailscale add-on)

### 9.1. Configure the add-on

In the configuration of the Tailscale add-on (Home Assistant interface):

```yaml
authkey: "<PREAUTH_KEY>"
hostname: "homeassistant"
login_server: "https://<HEADSCALE_PUBLIC_FQDN>"
userspace_networking: true  # ou false selon ton besoin
accept_dns: false
accept_routes: false
```

Then, on the Headscale side, you will see a node:

```bash
headscale nodes list
# ...
# homeassistant | homeassistant | ... | 100.64.0.9, ...
```

If the expiration was set by mistake, you can correct it:

```bash
headscale nodes expire --identifier <NODE_ID> --expiry 0001-01-01T00:00:00Z
```

> ⚠️ Warning: the `expire` command is used to **set** an expiration date.
> To avoid expiring, you must use the special value `0001-01-01T00:00:00Z`.

---

## 10. Android (smartphone & tablet)

### 10.1. Change the login server

On Android, there is **no (yet)** clear button in the UI to change the `login-server` to a custom Headscale.

The reliable method:

1. **Log out** of Tailscale in the app (logout).
2. **Clear the data** of the app (or uninstall/reinstall) to start from scratch.
3. During the first `tailscale up` by CLI in Termux (if you use Termux + Linux binary), run:

   ```bash
   tailscale up \
     --login-server=https://<HEADSCALE_PUBLIC_FQDN> \
     --auth-key=<PREAUTH_KEY> \
     --accept-dns=false \
     --accept-routes=false \
     --reset
   ```
4. On the Headscale side, you will see the new node appear with its hostname (often `localhost` if you use Termux); you can then rename it on the Headscale side:

   ```bash
   headscale nodes rename --identifier <NODE_ID> <NOM_SOUHAITÉ>
   ```

> 💡 Warning: renaming in Headscale does not change the Android/Termux system hostname, but it makes the Headscale list more readable.

---

## 11. Global checks

### 11.1. From Headscale

```bash
headscale nodes list
```

You should see something like:

```text
ID | Hostname       | Name          | IP addresses                  | Connected | Expired
1  | jenkins        | jenkins       | 100.64.0.1, fd7a:115c:a1e0::1 | online    | no
2  | docker-ptr     | docker-ptr    | 100.64.0.2, fd7a:115c:a1e0::2 | online    | no
3  | nas            | nas           | 100.64.0.5, fd7a:115c:a1e0::5 | online    | no
...
```

### 11.2. From a client (e.g.: PBS or PVE)

```bash
tailscale status
```

You should see **all** the peers (Mac, Android, HA, etc.) with their `100.64.0.X` IPs.

---

## 12. Pitfalls encountered & lessons learned

### 12.1. Wrong port in the reverse proxy

- **Symptom:**
  - `curl http://127.0.0.1:8080` → 404 or nothing
  - Tailscale `up` seems to block or never manages to reach the server
- **Cause:**
  - Caddy/nginx was serving on port `80`, but we tried to call `:8080` from outside.
- **Solution:**
  - Standardize:
    - Headscale API: `:8080` (internal)
    - Reverse proxy: `:443` (public)
    - `--login-server=https://<HEADSCALE_PUBLIC_FQDN>` (no explicit port if 443)

### 12.2. Mix of Tailscale SaaS / Headscale

- **Symptom:**
  - The Tailscale client opens a URL `https://login.tailscale.com/...`
- **Cause:**
  - No `--login-server` or incorrect value → the client goes back to the official SaaS.
- **Solution:**
  - Always check the `tailscale up` command:
    ```bash
    tailscale up --login-server=https://<HEADSCALE_PUBLIC_FQDN> ...
    ```

### 12.3. Expiration of the nodes

- **Symptom:**
  - In `headscale nodes list`, the `Expired` column changes to `yes`.
- **Cause:**
  - Wrong handling of the `expire` command with a date close to the present.
- **Solution:**
  - For a node **that must not expire**:
    ```bash
    headscale nodes expire --identifier <ID> --expiry 0001-01-01T00:00:00Z
    ```

---

## 13. Quick summary (memo)

1. **Headscale**

   - Configuration in `/etc/headscale/config.yaml`
   - `listen_addr: 0.0.0.0:8080`
   - `server_url: "https://<HEADSCALE_PUBLIC_FQDN>"`
2. **Reverse proxy**

   - Terminate TLS (Let's Encrypt)
   - Proxy `/api` → `127.0.0.1:8080`
   - Serve the static Web UI (`/var/www/headscale-admin`)
3. **User & keys**

   - `headscale users create <USERNAME>`
   - `headscale preauthkeys create --user <ID> --reusable --ephemeral=false`
4. **Clients**

   - Typical command:
     ```bash
     tailscale logout || true
     tailscale down || true
     tailscale up \
       --login-server=https://<HEADSCALE_PUBLIC_FQDN> \
       --auth-key=<PREAUTH_KEY> \
       --accept-dns=false \
       --accept-routes=false \
       --reset
     ```
5. **Validation**

   - `headscale nodes list`
   - `tailscale status` from several machines

With this checklist, you can **rebuild your whole Headscale tailnet** without losing 2 days of trouble again, and you can publish this README (after replacing the placeholders) on a public repository without exposing your real infrastructure.

---

## 14. Health checks

### 14.1. On the Headscale server (LXC)

```bash
# Headscale listens on 8080
ss -tulpn | grep 8080

# The reverse proxy listens on 80/443
ss -tulpn | grep ':80 ' || echo "nothing on 80"
ss -tulpn | grep ':443 ' || echo "nothing on 443"

# Local API OK?
curl -I http://127.0.0.1:8080/
```

### 14.2. From outside

```bash
curl -kI https://<HEADSCALE_PUBLIC_FQDN>
curl -kI https://<HEADSCALE_PUBLIC_FQDN>/admin/
```

If `curl` returns **404** on `/admin/`, the problem is in the admin configuration. If it returns a 4xx/5xx on the root URL, the problem is in the reverse proxy to `8080`.

### 14.3. Checklist

- [ ] `curl -kI https://<HEADSCALE_PUBLIC_FQDN>` returns 200/301/302.
- [ ] `headscale nodes list` shows all the expected nodes, with the expiration set to `0001-01-01T00:00:00Z` or N/A.
- [ ] `tailscale status` on a client shows all the nodes.
