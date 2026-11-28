---
type: artifact
category: tutorials
status: active
author: Chora Studio
title: Self-Hosted Server (Extra)
description: Helpful commands and troubleshooting.
created: 2026-11-28
updated: 2026-11-28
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

### System Monitoring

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
systemctl status gitea-runner-default
```

```
journalctl -u gitea-runner-default -f -n 50
```

```
systemctl restart gitea-runner-default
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
systemctl status prometheus
```

```
journalctl -u prometheus -f -n 50
```

This service is triggered by a timer.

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

...
