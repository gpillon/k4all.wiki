# Overview
- **What it does**: Applies system-wide proxy for services managed by `systemd` (e.g., `kubelet`, `crio`, `NetworkManager`) via `DefaultEnvironment` in `systemd` manager config.
- **Where it’s configured**: on v2.x, the ClusterConfig at `/etc/k4all-config.yaml` (key: `spec.proxy`). On v1 (Fedora CoreOS) it was a JSON file, see [v1 (Fedora CoreOS)](#v1-fedora-coreos) at the end.
- **How it’s applied**: `/usr/local/bin/setup-proxy.sh` (run by `fck8s-setup-proxy.service` at first boot) writes to `/etc/systemd/system.conf.d/proxy.conf`, ensures `[Manager]`, upserts `DefaultEnvironment=...`, reloads `systemd`, restarts key services.

# Configuration schema
Place in your configuration file `/etc/k4all-config.yaml`:
```yaml
spec:
  proxy:
    httpProxy: "http://proxy.example.com:3128"
    httpsProxy: "http://proxy.example.com:3128"
    noProxy: "127.0.0.1,localhost,.svc,.cluster.local,10.96.0.0/12,10.244.0.0/16"
```
- **httpProxy/httpsProxy**: URL (optionally with auth), e.g. `http://user:pass@proxy:3128`
- **noProxy**: Comma-separated list (no spaces), supports domains like `.example.com` and CIDRs.

At install time you can also put it in the JSON body of the K4All kickstart section, which is merged with the defaults:
```
%addon com_k4all_installer --role=bootstrap
{
  "proxy": {
    "httpProxy": "http://proxy.example.com:3128",
    "httpsProxy": "http://proxy.example.com:3128",
    "noProxy": "127.0.0.1,localhost,.svc,.cluster.local"
  }
}
%end
```

# How the setup applies proxy
Script: `/usr/local/bin/setup-proxy.sh`
- Reads values from `K4ALL_CONFIG_FILE` (set in `k4all-utils` to `/etc/k4all-config.yaml`).
- Ensures file ` /etc/systemd/system.conf.d/proxy.conf` exists with `[Manager]`.
- Upserts lines:
  - `DefaultEnvironment="HTTP_PROXY=..."`
  - `DefaultEnvironment="HTTPS_PROXY=..."`
  - `DefaultEnvironment="NO_PROXY=..."`
  - Also writes lowercase variants for wider CLI compatibility:
    - `DefaultEnvironment="http_proxy=..."`
    - `DefaultEnvironment="https_proxy=..."`
    - `DefaultEnvironment="no_proxy=..."`
- If a value is empty/missing, the corresponding `DefaultEnvironment="VAR=..."` line is removed.
- Reloads and restarts:
  - `systemctl daemon-reload`
  - `systemctl restart systemd-resolved`
  - `systemctl restart NetworkManager`
- Idempotent; a sentinel file ` /opt/k4all/setup-proxy.done` prevents re-running automatically.

# Examples

These go under `spec:` in `/etc/k4all-config.yaml`.

## Full proxy
```yaml
proxy:
  httpProxy: "http://proxy.corp.local:3128"
  httpsProxy: "http://proxy.corp.local:3128"
  noProxy: "127.0.0.1,localhost,.svc,.cluster.local,10.0.0.0/8"
```

## Proxy with credentials
```yaml
proxy:
  httpProxy: "http://user:password@proxy.corp.local:3128"
  httpsProxy: "http://user:password@proxy.corp.local:3128"
  noProxy: "127.0.0.1,localhost,.corp.local"
```

## Clear/unset proxy
```yaml
proxy:
  httpProxy: ""
  httpsProxy: ""
  noProxy: ""
```
Empty values remove the corresponding `DefaultEnvironment` lines.

## Apply (manually)
If you need to force re-apply:
```bash
sudo rm -f /opt/k4all/setup-proxy.done
sudo /usr/local/bin/setup-proxy.sh
```

# Verification

- Check systemd manager config file:
```bash
sudo sed -n '1,120p' /etc/systemd/system.conf.d/proxy.conf
```

- Check a service’s effective environment (example: `kubelet`):
```bash
systemctl show kubelet -p Environment
```

- Quick curl test (should route via proxy):
```bash
curl -I https://www.google.com
```

# Troubleshooting
- **Lines not in `proxy.conf`**: Ensure config has non-empty `spec.proxy.*` values; re-run setup.
- **Service not honoring proxy**:
  - Inspect per-unit overrides in `/etc/systemd/system/<unit>.d/*.conf` that may override environment.
  - Check with `systemctl show <unit> -p Environment`.
- **Name resolution issues through proxy**: Adjust `noProxy` to include cluster/service domains (e.g., `.svc,.cluster.local`) and internal CIDRs.
- **Re-apply after edits**: Remove `/opt/k4all/setup-proxy.done` and re-run the setup script.

# Security notes
- If using credentials in proxy URLs, prefer least-privilege accounts and avoid committing secrets to version control.
- Consider using a secret manager or environment injection mechanism if extending beyond system-wide proxy.

# v1 (Fedora CoreOS)
On v1 the config was the JSON file `/etc/k4all-config.json`, with the keys `.proxy.http_proxy`, `.proxy.https_proxy` and `.proxy.no_proxy`:
```json
{
  "proxy": {
    "http_proxy": "http://proxy.example.com:3128",
    "https_proxy": "http://proxy.example.com:3128",
    "no_proxy": "127.0.0.1,localhost,.svc,.cluster.local,10.96.0.0/12,10.244.0.0/16"
  }
}
```
The script was `scripts/setup-proxy.sh` in the repo (re-apply: `sudo bash /root/fcos-k8s/scripts/setup-proxy.sh`), and you could check the file with the validator: `bash /root/fcos-k8s/install-scripts/validate_config.sh /etc/k4all-config.json`.
