# AGENTS.md

Fesh.Revit hosts the [Fesh](https://github.com/goswinr/Fesh) F# scripting editor inside Revit on Windows.
The projects are `Fesh.Revit` (the add-in), `Fesh.Revit.Loader` (loads the build for the runtime of Revit 2025 and later) and `Fesh.Revit.Bootstrapper` (the Velopack app of the installer, which registers `Fesh.addin` with every installed Revit). See [README.md](README.md).

## Testing in Revit

- Revit 2026.5 may hang when it exits. It isn't caused by Fesh or Caddis: it hangs also with neither add-in loaded.
  Revit finishes its journal (`finished recording journal file`), then one thread stays while Windows already reports the process as exited.
  When a test needs Revit closed, kill the Revit you started, not one of the user's:
  `Get-CimInstance Win32_Process -Filter 'ProcessId=<pid>' | Invoke-CimMethod -MethodName Terminate` ends it within seconds, `Stop-Process -Force` and `taskkill /F` don't.
