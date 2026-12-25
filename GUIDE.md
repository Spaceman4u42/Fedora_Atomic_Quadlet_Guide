# Fedora Atomic & Bazzite Rootless Podman Quadlet Guide

## 1. Create Unit Directory
Place `.container` units in `~/.config/containers/systemd/`.

## 2. Example Service Unit
```ini
[Unit]
Description=Local AI Worker

[Container]
Image=docker.io/library/python:3.13-slim
Volume=%h/.local/share/lucy:/data:Z

[Service]
MemoryHigh=3G
MemoryMax=4G
Restart=always

[Install]
WantedBy=default.target
```

## 3. Reload & Start
Run `systemctl --user daemon-reload` and `systemctl --user start <name>.service`.
