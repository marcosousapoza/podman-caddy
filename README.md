# Caddy Reverse Proxy with Podman Quadlets

This setup runs Caddy as a systemd-managed Podman container on Fedora. Caddy listens on ports `80` and `443`, obtains TLS certificates automatically, and forwards each hostname to a local upstream service.

## Why Caddy

Caddy is a web server and reverse proxy with automatic HTTPS built in. For a home lab or small server, that means you can describe routes in a small Caddyfile and let Caddy handle ACME certificate requests, renewals, HTTP-to-HTTPS redirects, and TLS configuration.

In this setup Caddy is the only service exposed directly to the outside. Internal applications can stay bound to `localhost` or the LAN, while Caddy terminates HTTPS and forwards traffic to the right upstream service.

## Why Podman

Podman runs containers without requiring a long-running Docker daemon. On Fedora it is well integrated with SELinux, firewalld, systemd, and the normal Linux service model. This keeps the reverse proxy setup close to the operating system instead of adding a larger container stack.

The Caddy image still gives you the practical benefits of containers: a clean runtime, simple upgrades by changing the image tag, and less package state on the host.

## Why Quadlets

Quadlets let systemd generate and manage Podman containers from declarative files under `/etc/containers/systemd`. The result behaves like a normal Linux service:

```bash
sudo systemctl start caddy.service
sudo systemctl status caddy.service
sudo journalctl -u caddy.service -f
```

This is useful for a reverse proxy because Caddy should run in the background, start after reboot, restart on failure, and keep its TLS certificates renewed over time.

## Requirements

- Fedora server with Podman and firewalld.
- Public DNS records for every hostname you configure.
- Router or firewall forwarding TCP `80` and `443` to the Fedora server.
- Optional UDP `443` forwarding for HTTP/3.
- Upstream services listening on the Fedora server or another reachable host.

## Install Packages and Open Firewall Ports

```bash
sudo dnf install -y podman firewalld
sudo systemctl enable --now firewalld
```

For the normal Caddy setup, open HTTP and HTTPS on the server:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

These rules open HTTP and HTTPS on the Fedora host. Port `80` is still useful even if users should end up on HTTPS, because Caddy can use it for HTTP-01 certificate validation and redirect plain HTTP requests to HTTPS.

## Firewall Model

A simple home-lab model is:

- Public internet: expose only the ports Caddy needs, normally TCP `80` and TCP `443`.
- LAN: allow local clients to reach the Fedora server directly if you trust your local network.
- Applications: keep upstream services bound to `localhost` where possible, or to LAN addresses only when another machine must reach them.

This keeps the public attack surface small while avoiding too much manual firewall work inside a small trusted LAN. If you want a stricter setup, you can also restrict LAN access and only allow the exact ports and clients each service needs. That is tighter, but it costs more operational work because every local service and client path has to be configured explicitly.

For services that are security critical, keep authentication at the application layer even when they are only reachable through Caddy.

### Public HTTPS with Local LAN Trust

This model exposes only Caddy to the public internet and trusts the LAN. Replace `LAN_CIDR` with your local subnet.

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --permanent --zone=trusted --add-source=LAN_CIDR
sudo firewall-cmd --reload
```

Example `LAN_CIDR` values look like a private subnet in CIDR notation, not a single host address.

With this model, public clients can only reach the public services you open, while LAN clients are allowed to reach the server more freely. This is convenient for a small home lab with few trusted devices.

### Stricter LAN Firewall

If you do not want to trust the LAN, do not add the LAN source to the `trusted` zone. Keep only the Caddy ports open:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
```

Then bind upstream services to `localhost` whenever possible and access them through Caddy. If a service must be reached directly on the LAN, open only that specific port or service.

### HTTPS-Only Public Access

If you want the public side to expose only TCP `443`, remove HTTP from the public firewall zone:

```bash
sudo firewall-cmd --permanent --zone=public --remove-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
```

This is stricter, but normal HTTP-01 certificate validation will no longer work from the public internet. Use DNS-01 validation, temporarily open port `80` during initial issuance, or keep port `80` open and let Caddy redirect HTTP to HTTPS.

## Create Caddy Config and Volumes

```bash
sudo mkdir -p /opt/reverse-proxy/conf/sites.d
sudo mkdir -p /etc/containers/systemd
```

```bash
sudo tee /etc/containers/systemd/caddy-data.volume >/dev/null <<'EOF'
[Volume]
VolumeName=caddy_data
EOF
```

```bash
sudo tee /etc/containers/systemd/caddy-config.volume >/dev/null <<'EOF'
[Volume]
VolumeName=caddy_config
EOF
```

```bash
sudo tee /opt/reverse-proxy/conf/Caddyfile >/dev/null <<'EOF'
(common) {
    encode zstd gzip

    header {
        X-Content-Type-Options nosniff
        Referrer-Policy strict-origin-when-cross-origin
    }
}

import sites.d/*.caddy
EOF
```

## Run Caddy with Quadlet

```bash
sudo tee /etc/containers/systemd/caddy.container >/dev/null <<'EOF'
[Unit]
Description=Caddy reverse proxy
Wants=network-online.target
After=network-online.target

[Container]
Image=docker.io/library/caddy:2.11.4-alpine
ContainerName=caddy
Network=host
Volume=/opt/reverse-proxy/conf:/etc/caddy:ro,Z
Volume=caddy-data.volume:/data
Volume=caddy-config.volume:/config

[Service]
Restart=always
TimeoutStartSec=180

[Install]
WantedBy=multi-user.target
EOF
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now caddy.service
sudo systemctl status caddy.service --no-pager
```

## Add a Route

Create one file per hostname under `/opt/reverse-proxy/conf/sites.d`. Replace the uppercase placeholders before running the command.

```bash
sudo tee /opt/reverse-proxy/conf/sites.d/ROUTE_NAME.caddy >/dev/null <<'EOF'
HOSTNAME {
    import common
    reverse_proxy UPSTREAM_URL
}
EOF
```

The upstream can be a local service, for example `http://localhost:PORT`, or another reachable `http://HOST:PORT` or `https://HOST:PORT` endpoint.

Validate and reload Caddy:

```bash
sudo podman exec caddy caddy validate --config /etc/caddy/Caddyfile
sudo podman exec -w /etc/caddy caddy caddy reload
```

## Helper Script

The `ps` file is the `rp` helper command. Install it somewhere in root's command path:

```bash
sudo mv ps /usr/local/bin/rp
sudo chmod 755 /usr/local/bin/rp
```

The command requires root access because it writes under `/opt/reverse-proxy/conf`, creates and removes route files, and asks the running Caddy container to validate and reload its config.

Initialize the base Caddy config:

```bash
sudo rp init BASE_DOMAIN
```

Optionally create a default route during initialization:

```bash
sudo rp init BASE_DOMAIN --default SUBDOMAIN --target UPSTREAM_PORT_OR_TARGET
```

Add, list, show, and remove routes:

```bash
sudo rp add SUBDOMAIN UPSTREAM_PORT_OR_TARGET
sudo rp list
sudo rp show SUBDOMAIN
sudo rp remove SUBDOMAIN
```

Use your own base domain and upstream port or target.

In the background, `rp init` creates `/opt/reverse-proxy/conf/Caddyfile` and ensures `/opt/reverse-proxy/conf/sites.d` exists. Each `rp add` command writes one route file under `/opt/reverse-proxy/conf/sites.d`, validates the full Caddy config inside the running container, and reloads Caddy. If Caddy rejects the new config, the helper restores the previous route file so the last working setup stays in place.

Bare port targets are treated as local upstreams. For example, `sudo rp add SUBDOMAIN 8080` creates a reverse proxy target of `http://localhost:8080`.

## Useful Checks

```bash
sudo systemctl status caddy.service --no-pager
sudo podman ps
sudo ss -tulpn
sudo journalctl -u caddy.service --no-pager -n 100 -o cat
```

```bash
dig +short HOSTNAME A
dig +short HOSTNAME AAAA
curl -I https://HOSTNAME
```

## Notes

- Do not delete the Caddy data volume unless you intentionally want to discard certificate state.
- Do not configure a hostname in Caddy until it exists in public DNS.
- If an `AAAA` record exists, IPv6 must route to the server.
- Standard HTTP-01 and TLS-ALPN validation require public access to TCP `80` and `443`.
- Wildcard certificates require DNS-01 validation.
