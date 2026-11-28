---
type: artifact
category: tutorials
status: active
author: Chora Studio
title: Self-Hosted Server (Extra)
description: Helpful commands and troubleshooting.
created: 2026-11-27
updated: 2026-11-28
order: 5
---

# Self-Hosted Server (Extra)

Helpful commands and troubleshooting.

#### System Monitoring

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

#### Tunnel Service

```
systemctl status cloudflared-tunnel-default
```

```
journalctl -u cloudflared-tunnel-default -f -n 50
```

```
systemctl restart cloudflared-tunnel-default
```

#### Forgejo Service

```
systemctl status forgejo
```

```
journalctl -u forgejo -f -n 50
```

```
systemctl restart forgejo
```

#### Runner Service

```
systemctl status gitea-runner-default
```

```
journalctl -u gitea-runner-default -f -n 50
```

```
systemctl restart gitea-runner-default
```

#### Website Service

```
systemctl status website
```

```
journalctl -u website -f -n 50
```

```
systemctl restart website
```
