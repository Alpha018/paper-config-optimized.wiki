# Version Compatibility

This repository supports the **Minecraft 1.21.x** and **26.x** series. Mojang switched to year-based version numbers after 1.21.11; 26.1 is the first release under the new scheme.

## Support Status

| Version | Status | Notes |
|---|---|---|
| **1.21.1** | Fully Tested | Hand-tuned baseline |
| **1.21.2** | Fully Tested | Hand-tuned |
| **1.21.3** | Fully Tested | Hand-tuned |
| **1.21.4** | Fully Tested | Hand-tuned, reference for 1.21.5+ |
| **1.21.5** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.6** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.7** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.8** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.9** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.10** | Generated | Based on 1.21.4; `disable-teleportation-suffocation-check` removed |
| **1.21.11** | Generated | Based on 1.21.4 values with the schema updated: `paper-global.yml` at `_version: 31` (adds `anticheat.obfuscation` and `update-checker`), keys added or removed in `paper-world-defaults.yml` and `spigot.yml`, `disable-teleportation-suffocation-check` removed |
| **26.1.1** | Generated, boot-validated | Paper 26.1.1 generated the base files; 1.21.11 values applied; no Purpur build exists for this version, so `purpur.yml` comes from 26.1.2 |
| **26.1.2** | Generated, boot-validated | Paper and Purpur 26.1.2 generated the base files; 1.21.11 values applied |
| **26.2** | Generated, boot-validated | Paper and Purpur 26.2 generated the base files; 1.21.11 values applied |
| **26.3** | Generated, boot-validated | Paper and Purpur 26.3 generated the base files; 1.21.11 values applied |

**Fully Tested** — The configuration was applied to a running server and verified for correctness, performance impact, and the absence of deprecated/removed keys.

**Generated, boot-validated** — The server software of that exact version wrote its own default files, the 1.21.11 values were applied to every key that still exists, and the server was started with the result. Keys removed in 26.x were dropped and keys added in 26.x keep the server default. The server accepted the files and kept every value. In addition, each version ran through the `itzg/minecraft-server` image with the files fetched from a config repository: Paper 26.1.1, 26.1.2, 26.2 and 26.3 (`PAPER_CONFIG_REPO`) and Purpur 26.1.2, 26.2 and 26.3 (`PURPUR_CONFIG_REPO`). All seven started without errors or configuration warnings, reported 20.0 TPS at idle and after a spawn command batch, and stopped cleanly. The four Paper runs also restarted once with the same result. No player joined, no sustained load test was run, and the spawn batch was not checked for how many entities it created. Purpur 26.1.1 does not exist and was not tested. `pufferfish.yml` is copied unchanged from 1.21.11 and was not regenerated, because validation ran on Paper and Purpur only. Neither server logged an error for the file.

**Generated** — The configuration was derived from the 1.21.4 baseline with known incompatible keys removed and, where the schema changed (1.21.11), keys added or removed to match it. It should work correctly but has not been validated against a live server of that exact version.

## Server software compatibility

Each config file in the stack is only loaded by the server software that owns it:

| File | Required software |
|---|---|
| `server.properties` | Any (vanilla, Paper, Spigot, Purpur) |
| `bukkit.yml` | CraftBukkit, Spigot, Paper, Purpur |
| `spigot.yml` | Spigot, Paper, Purpur |
| `paper-global.yml` | Paper, Pufferfish, Purpur |
| `paper-world-defaults.yml` | Paper, Pufferfish, Purpur |
| `pufferfish.yml` | Pufferfish, Purpur |
| `purpur.yml` | Purpur only |

If you run **Paper** without Purpur, `purpur.yml` is silently ignored. If you run **Spigot** without Paper, both paper and pufferfish configs are ignored. The configs are safe to include regardless — unused files cause no harm.

## Older Minecraft versions

Versions prior to 1.21 are not currently supported. The configuration key schemas change between major versions, and backporting requires full retesting.

If you would like to contribute configs for an older version, open an issue or PR following the [[Contributing guidelines|Contributing]].
