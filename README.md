# Desert Ant Labs Scoop bucket

Scoop manifests for Desert Ant Labs tools on Windows.

```powershell
scoop bucket add desert-ant https://github.com/Desert-Ant-Labs/scoop-bucket
scoop install desertant
```

`scoop update desertant` moves to the newest release after that.

desertant needs the Microsoft Visual C++ Redistributable. Install it with
`scoop bucket add extras`, then `scoop install extras/vcredist2022`, or with
`winget install Microsoft.VCRedist.2015+.x64`.

## What is here

| app | what it is |
|---|---|
| `desertant` | [desertant](https://github.com/Desert-Ant-Labs/desert-ant-cli), the Desert Ant CLI: run the models from the terminal, on Windows 10 and 11 on x64 |

Each manifest comes from the release of the repo it names: the release workflow
renders `desertant.json` with the checksum of the Windows zip, and
`Tools/publish-scoop` in that repo copies it here.
