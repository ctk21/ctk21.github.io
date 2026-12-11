---
layout: post
title: Handling resource leaks with VS Code and remote dev containers
date: 2026-12-10
description: Workarounds for handling resource leaks with VS Code and remote dev containers.
tags:
  - vscode
---

You're happily set up with VS Code remote with a dev container. Things are working great; you can open and close the laptop. Sessions restore, your agent is coding away, and life is good.

Then things start hanging or crashing in the VS Code container, or you just can't connect. You have to unwedge Podman manually. There are VS Code helpers all over the place and things are just very broken. It turns out you are not alone and you might be experiencing a known VS Code remote bug with resource leakage [vscode-remote-release#11261](https://github.com/microsoft/vscode-remote-release/issues/11261).

Given the pain of recovering from this, I attempted to put some workarounds together:
 - a script (posted [here](https://gist.github.com/ctk21/9ab4d0aa1e301416feb969ad2fd5fc82)) which attempts to detect leaked VS Code helpers (with the help of Codex) and provides a quick way to kill them;
 - using Podman `--pids-limit` in your `devcontainer.json` to increase the number of available processes:
 ```json
 {
   "runArgs": [
    "--pids-limit=4096"
  ]
 }
 ```

Neither of these workarounds fixes the underlying issue, but they do provide a way to keep the problem under control.

## Known issues

 - It appears that sometimes old helpers can persist that retain a VS Code IPC listener.

## Technical appendix

The script is attempting to detect VS Code helpers you no longer need. It classifies a VS Code helper as a candidate for removal based on the following criteria:
 - It runs the matching Dev Containers Node script as your user and shares
  this script's mount and network namespaces.
 - It has one VS Code IPC listener. SSH agent, X11, and GPG forwarding are
   optional. Other Unix listeners must have a replacement at the exact path.
 - Each listener's socket path now reaches a verified replacement listener.
 - A newer helper runs the same Node script, or both IPC and SSH agent paths
   redirect to verified replacements for a single replacement helper with a different UUID.

You can then clean up processes that are identified as candidates for removal.

## My environment

| Component | Version |
| --- | --- |
| Remote host OS | Ubuntu 26.10 |
| Podman (remote host) | 5.8.6 |
| Container OS | Ubuntu 26.04 |
| VS Code | 1.149.0 |
| Remote - SSH extension | 0.128.0 |
| Dev Containers extension | 0.489.0 |
