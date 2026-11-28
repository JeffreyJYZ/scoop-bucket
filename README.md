# scoop-bucket

Scoop bucket for [crust](https://github.com/JeffreyJYZ/crust), a Bun-native desktop-app framework that uses the OS WebView.

## Install

```powershell
scoop bucket add jyz https://github.com/JeffreyJYZ/scoop-bucket
scoop install crust
```

`crust.exe` is shimmed as `crust`. Both x64 and arm64 Windows release binaries are published; Scoop picks the right one.

## Update

```powershell
scoop update crust
```

`scoop update` installs the version in the bucket manifest. `bucket/crust.json` declares `checkver` against the GitHub releases API and `autoupdate` URL templates, and the scheduled `checkver` workflow in this repo runs `checkver.ps1 -u` daily and commits any new version and hashes. No release-time edit is needed. Scoop reads each asset's SHA-256 from the GitHub release API during the bump and verifies it again on download. If a release changes asset naming, edit the two `architecture.*.url` templates in `bucket/crust.json` by hand.

To bump immediately, run the `checkver` workflow with `workflow_dispatch`, or on Windows:

```powershell
& "$env:USERPROFILE\scoop\apps\scoop\current\bin\checkver.ps1" crust <path-to-this-repo>\bucket -u
```
