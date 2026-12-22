# Scoop bucket

[Scoop](https://scoop.sh) manifests for Mayank Nishad's command-line tools.

```powershell
scoop bucket add mayank https://github.com/Mayanknishad9/scoop-bucket
scoop install agentleak
scoop install reclaimdev
```

| Tool | What it does |
|---|---|
| [agentleak](https://github.com/Mayanknishad9/agentleak) | Finds the API keys and passwords AI coding agents saved in their session logs, and redacts them. |
| [reclaimdev](https://github.com/Mayanknishad9/reclaimdev) | Finds and reclaims disk space used by WSL and Docker disks, package caches and `node_modules`. |

Manifests point at the release binaries and their SHA-256 checksums. Report problems in the tool's own repository.
