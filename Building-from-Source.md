# Building from source

Nothing to install: the build uses the C# compiler included with Windows (.NET Framework 4).

```powershell
.\scripts\build.ps1      # builds ScreenOff.exe
.\scripts\test.ps1       # self-checks
.\scripts\package.ps1 -Wix "<WiX 3.14 bin folder>" -Version <version>   # dist\ MSI and portable zip
```

Exit ScreenOff before building: a running copy locks `ScreenOff.exe`.

| Folder | Contents |
|---|---|
| `src/` | C# source |
| `scripts/` | Build, test, packaging, icon generator and crash protection scripts |
| `installer/` | WiX setup definition, artwork script, winget manifests and release steps |
| `bucket/` | Scoop manifest |
