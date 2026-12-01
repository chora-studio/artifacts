---
type: artifact
category: tutorials
status: active
author: Chora Studio
title: Self-Hosted Server
description: A tutorial for running a self-hosted server.
created: 2026-11-18
updated: 2026-12-01
order: 0
---

# Self-Hosted Server

This is a tutorial for running a self-hosted server.

## Overview

The following provides a brief overview of the tutorial.

### Part 1

The [first part](./self-hosted-server-1) covers the following:

- NixOS Installation
- NixOS Configuration
- SSH Key and Password
- Tailscale Service (optional)

The tailscale service is optional. Adding it will enable remote access to the device when you are not on the same local network as well as SSH-signed git commits (otherwise unavailable with the Cloudflared setup).

### Part 2

The [second part](./self-hosted-server-2) covers the following:

- Cloudflared Service
- Forgejo Service
- Forgejo Runner Service
- Website Service
- Forgejo Actions

After completing this part, your new server will have Forgejo, Caddy, and Cloudflare installed, configured, and running alongside your public website and your self-hosted git repositories.

### Part 3

The [third part](./self-hosted-server-3) covers the following:

- Backup Device (optional)
- Rustic Backup Service (optional)

This part is optional but recommended. A backup device and rustic service will ensure that you can restore your device if something goes wrong.

### Part 4

The [fourth part](./self-hosted-server-4) covers the following:

- Prometheus Service (optional)
- Grafana Service (optional)

This part is optional but recommended. Adding metrics and monitoring to your server will ensure better visibility into the health of your server.

### Extra

[Extra](./self-hosted-server-x) covers the following:

- Helpful Commands
- Troubleshooting

Use this as a cheatsheet or when you run into an issue.

## Prerequisites

The required software, hardware, and services.

### Software

#### Nix (or zstd)

Nix (or `zstd`) is only needed for the initial NixOS installation. Other tools can be used but they are currently not covered in this tutorial.

*Requirements:*

- v2 (or later)

### Hardware

#### Keyboard

You'll need a keyboard for the initial device setup.

#### Monitor

You'll need a monitor and HDMI cable for the initial device setup.

#### ARM-64 Device

This device is your physical server. A Raspberry Pi 4 Model B was used for a test setup but any ARM-64 device that meets the hardware requirements listed below could also be used. Other devices that run NixOS could also be used but they are currently not covered in this tutorial.

*Requirements:*

- 4GB RAM (or more)

#### SD Card

Depending on your device, a micro SD card and converter or a standard SD card. A Raspberry Pi uses a micro SD card, so the converter is needed for the laptop or computer that initially installs NixOS. Other storage devices could also be used but they are currently not covered in this tutorial.

*Requirements:*

- 8GB Storage (or more)

### Services

#### Cloudflare

Cloudflare provides great services but users are required to trust Cloudflare with their identity and the ability to monitor their traffic. Alternative options are being explored but they come with heavy setup and maintenance costs and are therefore currently out of scope for this tutorial. No additional costs or subscriptions are required for this tutorial.

*Requirements:*

- Cloudflare account
- Pre-purchased domain

#### Tailscale (optional)

Tailscale provides great services but users are required to trust Tailscale with their identity and network topology metadata. Alternative options are being explored but they come with heavy setup and maintenance costs and are therefore currently out of scope for this tutorial. No additional costs or subscriptions are required for this tutorial.

*Requirements:*

- Tailscale account

## Next Steps

- [Part 1](./self-hosted-server-1)
