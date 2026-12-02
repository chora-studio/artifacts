---
type: artifact
category: tutorials
status: active
author: Chora Studio
title: Self-Hosted Server (Part 4)
description: The fourth part of the self-hosted server tutorial.
created: 2026-11-28
updated: 2026-12-01
order: 4
---

# Self-Hosted Server (Part 4)

The fourth part of the self-hosted server tutorial. This part assumes you completed the [third part](./self-hosted-server-3) of the tutorial.

## Prerequisites

See the [index page](./self-hosted-server) for required software, hardware, and services.

## Overview

This part covers the following:

- Prometheus Service (optional)
- Grafana Service (optional)

This part is optional but recommended. Adding metrics and monitoring to your server will ensure better visibility into the health of your server.

## Prometheus Service (optional)


#### 1. Update Nixos configuration

Run the following:

```
sudo nano /etc/nixos/configuration.nix
```

Update the file to include the following:

```nix
  imports = [
    ./hardware-configuration.nix
    ./service-cloudflared.nix
    ./service-forgejo.nix
    ./service-forgejo-runner.nix
    ./service-openssh.nix
    ./service-prometheus.nix
    ./service-tailscale.nix
    ./service-website.nix
  ];
```

Save the file and exit the editor.

#### 2. Update NixOS service file

Run the following:

```
sudo nano /etc/nixos/service-forgejo.nix
```

Update the file to include the following:

```nix
  services.forgejo = {
    enable = true;
    database.type = "sqlite3";
    settings.server.DOMAIN = "git.example.com";
    settings.server.ROOT_URL = "https://git.example.com/";
    settings.server.DISABLE_SSH = true;
    settings.service.DISABLE_REGISTRATION = true;
    settings.security.REVERSE_PROXY_TRUSTED_PROXIES = "127.0.0.1/32";
    settings.actions.ENABLED = true;
    settings.actions.DEFAULT_ACTIONS_URL = "github";
    settings.metrics.ENABLED = true;
  };
```
Save the file and exit the editor.

#### 3. Update NixOS service file

Run the following:

```
sudo nano /etc/nixos/service-forgejo-runner.nix
```

Update the file to include the following:

```nix
  services.gitea-actions-runner = {
    package = pkgs.forgejo-runner;
    instances.default = {
      enable = true;
      name = config.networking.hostName;
      url = "http://localhost:3000";
      token = "YOUR_TOKEN";
      labels = [ "native:host" ];
      hostPackages = with pkgs; [
        bash
        bun
        git
        nodejs
      ];
      settings = {
        log.level = "info";
        runner.capacity = 1;
        cache.dir = "/var/lib/forgejo-runner/.cache/actcache";
        host.workdir_parent = "/var/lib/forgejo-runner/.cache/act";
        metrics.enabled = true;
        metrics.addr = "localhost:3030";
      };
    };
  };
```

Save the file and exit the editor.

#### 4. Update NixOS service file

Run the following:

```
sudo nano /etc/nixos/service-website.nix
```

Update the file to include the following:

```nix
let
  caddyConfig = pkgs.writeText "Caddyfile" ''
    admin {
      metrics
    }
    :8000 {
      root * /srv/www
      encode gzip zstd
      try_files {path} {path}/index.html {path}.html {path}/ /index.html
      file_server
    }
    :8080 {
      root * /srv/dev
      encode gzip zstd
      try_files {path} {path}/index.html {path}.html {path}/ /index.html
      file_server
    }
  '';
in
```

Save the file and exit the editor.

#### 5. Add NixOS service file

Run the following:

```
sudo nano /etc/nixos/service-prometheus.nix
```

Update the file to include the following:

```nix
{ config, lib, pkgs, ... }:

{
  services.prometheus = {
    enable = true;
    port = 9090;
    exporters = {
      node = {
        enable = true;
        port = 9191;
        enabledCollectors = [
          "cpu" "meminfo" "loadavg" "filesystem"
          "diskstats" "netdev" "stat" "pressure"
        ];
      };
      blackbox = {
        enable = true;
        port = 9292;
        configFile = pkgs.writeText "blackbox-config.yml" ''
          modules:
            http_2xx:
              prober: http
              timeout: 10s
              http:
                valid_status_codes: [200, 301, 302]
          '';
      };
    };
    scrapeConfigs = [
      {
        job_name = "node";
        static_configs = [
          { targets = [ "localhost:${toString config.services.prometheus.exporters.node.port}" ]; }
        ];
      }
      {
        job_name = "prometheus";
        static_configs = [
          { targets = [ "localhost:${toString config.services.prometheus.port}" ]; }
        ];
      }
      {
        job_name = "grafana";
        static_configs = [
          { targets = [ "localhost:${toString config.services.grafana.settings.server.http_port}" ]; }
        ];
      }
      {
        job_name = "caddy";
        static_configs = [
          { targets = [ "localhost:2019" ]; }
        ];
      }
      {
        job_name = "forgejo";
        static_configs = [
          { targets = [ "localhost:3000" ]; }
        ];
      }
      {
        job_name = "forgejo-runner";
        static_configs = [
          { targets = [ "localhost:3030" ]; }
        ];
      }
      {
        job_name = "website";
        metrics_path = "/probe";
        params = { module = [ "http_2xx" ]; };
        static_configs = [
          { targets = [ "localhost:8000" "localhost:8080" ]; }
        ];
        relabel_configs = [
          { source_labels = [ "__address__" ]; target_label = "__param_target"; }
          { source_labels = [ "__param_target" ]; target_label = "instance"; }
          { target_label = "__address__"; replacement = "localhost:${toString config.services.prometheus.exporters.blackbox.port}"; }
        ];
      }
    ];
  };
}
```

Save the file and exit the editor.

#### 6. Rebuild the system

```
sudo nixos-rebuild switch
```

#### 7. Check service status

```
sudo systemctl status prometheus
```

## Grafana Service (optional)

#### 1. Update Nixos configuration

Run the following:

```
sudo nano /etc/nixos/configuration.nix
```

Update the file to include the following:

```nix
  imports = [
    ./hardware-configuration.nix
    ./service-cloudflared.nix
    ./service-forgejo.nix
    ./service-forgejo-runner.nix
    ./service-grafana.nix
    ./service-openssh.nix
    ./service-prometheus.nix
    ./service-tailscale.nix
    ./service-website.nix
  ];
```

Save the file and exit the editor.

#### 2. Update NixOS service file

Run the following:

```
sudo nano /etc/nixos/service-cloudflared.nix
```

Update the file to include the following:

```nix
  services.cloudflared = {
    enable = true;
    tunnels.default = {
      credentialsFile = "/etc/cloudflared/credentials.json";
      ingress = {
        "example.com" = "http://localhost:8000";
        "dev.example.com" = "http://localhost:8080";
        "git.example.com" = "http://localhost:3000";
        "ops.example.com" = "http://localhost:9000";
      };
      default = "http_status:404";
    };
  };
```

Save the file and exit the editor.

#### 3. Add NixOS service file

Run the following (use the output to replace `TODO` below):

```
head -c 32 /dev/urandom | base64
```

Run the following:

```
sudo nano /etc/nixos/service-grafana.nix
```

Update the file to include the following:

```nix
{ config, lib, pkgs, ... }:

{
  services.grafana = {
    enable = true;
    settings = {
      security.secret_key = "TODO"
      server = {
        http_addr = "127.0.0.1";
        http_port = 9000;
      };
      users.allowSignUp = false;
    };
    provision = {
      enable = true;
      datasources = {
        settings = {
          apiVersion = 1;
          datasources = [{
            name = "Prometheus";
            type = "prometheus";
            access = "proxy";
            url = "http://127.0.0.1:${toString config.services.prometheus.port}";
            isDefault = true;
          }];
        };
      };
    };
  };
}
```

Save the file and exit the editor.

#### 4. Rebuild the system

```
sudo nixos-rebuild switch
```

#### 5. Check service status

```
sudo systemctl status grafana
```

#### 6. Create CNAME record

Open Cloudflare DNS and copy the target used for the other DNS records, then create CNAME records for the `ops` subdomain using the same target.

#### 7. Create tunnel route

Open Cloudflare Tunnels and create tunnel routes for the `ops` subdomain. Enter the subdomain name, select the domain, and enter the service URL (`http://localhost:9000`.

## Next Steps

- [Extra](./self-hosted-server-x)
