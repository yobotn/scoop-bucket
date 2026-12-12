# yobotn Scoop bucket

[![Tests](https://github.com/yobotn/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/yobotn/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/yobotn/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/yobotn/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifests for apps by [yobotn](https://github.com/yobotn).

| App | What it does |
|---|---|
| [RigSweep](https://rigsweep.com/) | Frees RAM, CPU and disk on Windows dev machines: leftover dev servers and agent CLIs, `node_modules`, Rust `target` folders, package caches. Every change is reversible. |
| [Keeprun](https://keeprun.app/) | Windows process manager for internal Node, .NET and Python apps: runs them under a Windows service, restarts them when they crash and brings them back after a reboot. No Docker, WSL or Hyper-V. |

## Install

```powershell
scoop bucket add yobotn https://github.com/yobotn/scoop-bucket
scoop install yobotn/rigsweep
scoop install yobotn/keeprun
```

RigSweep and Keeprun install for all users with their own installers, which ask for admin rights.

Manifests are updated automatically when a new release is published.
