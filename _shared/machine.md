# This machine - what runs and what does not

The owner's Windows PC (`C:\Users\sagar singh\Desktop\CactIQ`).

- **No Node and no Python.** `npm test` cannot run here: say so. Run it only where Node 20+ exists.
- Shells: PowerShell and Git Bash. Run scripts with `powershell -ExecutionPolicy Bypass -File <script>`.
- Chrome is installed; screenshots use headless Chrome on the real GPU.
- Serve a showcase: `start.bat`, or `powershell -File kit\tools\serve.ps1 -NoOpen` from the project. It starts at port
  8765 and takes the next free port if busy, then prints it. BuildIQ-site's own `tools\serve.ps1` starts at 8770.
- Screenshots: `kit\tools\shoot-cdp.ps1 -Views <name> -Out <dir> -Url <url> [-W 1600 -H 900] [-Mobile]`.
  **One view per call** (several views in one call repeat the first image). Kill headless Chrome between shots, or
  window sizes go wrong. Headless Chrome will not go narrower than about 504 px.
- Frame-time numbers count only from headed Chrome on the real GPU, never headless.
