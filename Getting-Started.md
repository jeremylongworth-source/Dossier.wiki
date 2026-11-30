# Getting started

Build the Windows desktop app from a checkout of [Dossier](https://github.com/jeremylongworth-source/Dossier). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/EvidencePack.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\EvidencePack.Desktop.exe
```

Keep the published folder together. Set `EVIDENCEPACK_PYTHON` to a full Python executable path if Python is outside your PATH.

Dossier needs a separately supplied BagIt verifier script for Create, Verify, and Publish. Set `EVIDENCEPACK_BAGIT_SCRIPT` or select the script in the app. The CLI's directory creation and publication require Windows.

In the desktop app, press **F1** and choose **Load example** to open the bundled sample files.

Follow [create and publish a bag](Create-and-Publish) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Dossier#readme) lists tests that run without research archives.
