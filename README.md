# scoop-bucket

[![Tests](https://github.com/mselmanyildirim/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/mselmanyildirim/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/mselmanyildirim/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/mselmanyildirim/scoop-bucket/actions/workflows/excavator.yml)

Personal bucket for [Scoop](https://scoop.sh), the Windows command-line installer.
This is not an official Scoop bucket. Manifests are kept up to date automatically.

## Install

```pwsh
scoop bucket add msy https://github.com/mselmanyildirim/scoop-bucket
scoop install msy/<app>
```

Use the `msy/` prefix: some apps here may also exist in other buckets.

## Apps

| App | Notes |
| --- | --- |
| [hex](https://github.com/anomalyco/hex) | Local push-to-talk voice dictation. Proposed to Extras in [ScoopInstaller/Extras#19273](https://github.com/ScoopInstaller/Extras/pull/19273). |
| [mpc-be](https://sourceforge.net/projects/mpcbe/) | Same as Extras' `mpc-be`, but playlist tabs and playback history survive updates. Proposed in [ScoopInstaller/Extras#19412](https://github.com/ScoopInstaller/Extras/pull/19412). |

## Switching to an official bucket

When an app here is accepted into an official bucket, it will be removed from this one. To switch, reinstall it; your persisted data is kept:

```pwsh
scoop uninstall <app>
scoop install extras/<app>
```
