---
type: artifact
category: tutorials
status: active
author: Chora Studio
title: Self-Hosted Server (Extra)
description: Helpful commands and troubleshooting.
created: 2026-11-28
updated: 2026-12-02
order: 5
---

# Self-Hosted Server (Extra)

Helpful commands and troubleshooting.

## Overview

Extra covers the following:

- Helpful Commands
- Troubleshooting

Use this as a cheatsheet or when you run into an issue.

## Helpful Commands

### NixOS Configuration

```
sudo ls -la /etc/nixos
```

```
sudo nano /etc/nixos/configuration.nix
```

```
sudo nano /etc/nixos/service-[name].nix
```

```
sudo nixos-rebuild switch
```

### System Monitoring

```
df -h
```

```
free -h
```

```
top
```

```
vmstat
```

```
ss
```

```
journalctl
```

### Cloudlfared Service

```
systemctl status cloudflared-tunnel-default
```

```
journalctl -u cloudflared-tunnel-default -f -n 50
```

```
systemctl restart cloudflared-tunnel-default
```

### Forgejo Service

```
systemctl status forgejo
```

```
journalctl -u forgejo -f -n 50
```

```
systemctl restart forgejo
```

### Forgejo Runner Service

```
systemctl status forgejo-runner-default
```

```
journalctl -u forgejo-runner-default -f -n 50
```

```
systemctl restart forgejo-runner-default
```

### Grafana Service

```
systemctl status grafana
```

```
journalctl -u grafana -f -n 50
```

```
systemctl restart grafana
```

### Prometheus Service

```
systemctl status prometheus
```

```
journalctl -u prometheus -f -n 50
```

```
systemctl restart prometheus
```

### Rustic Backup Service

```
systemctl status rustic-backup
```

```
journalctl -u rustic-backup -f -n 50
```

This service is triggered by a timer.

### Tailscale Service

```
tailscale status
```

### Website Service

```
systemctl status website
```

```
journalctl -u website -f -n 50
```

```
systemctl restart website
```

## Troubleshooting

If you are unable to access your device remotely, and you have access to the physical device, you can log in directly using a keyboard and monitor (and as the root user if necessary with login `root` and no password).
