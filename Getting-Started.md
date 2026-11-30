# Getting started

Build the Windows desktop app from a checkout of [Dossier](https://github.com/jeremylongworth-source/Dossier). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/EvidencePack.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\EvidencePack.Desktop.exe
```

Keep the published folder together. Set `EVIDENCEPACK_PYTHON` to a full Python executable path if Python is outside your PATH.

## Check your setup

In the desktop app, press **F1** and choose **Check setup**. This checks
whether the configured Python is version 3.11 or later and the bundled
engine file is present. If Python is missing, install it and reopen the
app. Run `python --version` in PowerShell to see which version Windows
finds. If you need to use a different interpreter, set its full path and run
the app from the same PowerShell window.

```powershell
$env:EVIDENCEPACK_PYTHON = 'C:\Path\To\python.exe'
```

[Python downloads for Windows](https://www.python.org/downloads/windows/)

### Select a BagIt verifier

Dossier needs a BagIt verifier for **Create**, **Verify**, and **Publish**.
Download the BagIt 1.9.0 source ZIP and extract it. Choose **Pick verifier script** and select the extracted **bagit.py**. **Check
setup** shows whether that file is available. You can also set
`EVIDENCEPACK_BAGIT_SCRIPT` before launching. The CLI's directory creation
and publication require Windows. [BagIt 1.9.0 release](https://github.com/LibraryOfCongress/bagit-python/releases/tag/v1.9.0)

## Try the example

Press **F1** and choose **Load example** to open the bundled sample files.

Follow [create and publish a bag](Create-and-Publish) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Dossier#readme) lists tests that run without research archives.
