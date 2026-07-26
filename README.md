# Dell XPS 15 9570 — Rebuild & Local AI Lab

Diagnosed, upgraded, and rebuilt a memory-starved 2018 laptop into a
Linux/DevOps lab with a self-hosted LLM.

## Problem
8GB RAM on Windows 11 — constant swapping, unusable under load.

## Hardware
- RAM: 2x4GB -> 2x16GB DDR4-2666 (verified dual-channel at 2667MHz in BIOS)
- Storage: Samsung 970 EVO Plus 500GB NVMe (existing)
- Boot loop after swap: resolved by firmer reseat of both modules

## Rebuild
- Full backup, disabled BitLocker, built Win11 USB installer
- Deleted all partitions, clean install, activated via digital license
- Drivers delivered via Windows Update

## Lab stack
- WSL2 + Ubuntu (15GB allocated)
- Ollama running llama3.2:3b locally
- Git + VS Code

## Debug: Ollama crash (exit 0xe06d7363)
Server died on model load. Read %LOCALAPPDATA%\Ollama\server.log —
log showed 29/29 layers offloaded to GPU via Vulkan, then termination.
Root cause: stale NVIDIA driver. Installed 582.66. Resolved.

## Result
Verified local inference with Wi-Fi disabled.