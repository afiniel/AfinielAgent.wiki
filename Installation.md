# Installation

## Install from GitHub

1. Download **`AfinielAgent-Setup-<version>.exe`** from the
   [latest release](https://github.com/afiniel/AfinielAgent/releases/latest).
2. Run it. Windows SmartScreen may warn you because the installer is not signed. Click **More info**,
   then **Run anyway**.
3. Click **Finish**. If Strata is missing and your graphics card can run it, Setup offers to download
   it. Afiniel 1.3.3 offers Strata desktop 0.2.29. Setup asks first and verifies the download before opening it.
4. In Afiniel, open **Afiniel AI → Strata**, pick a model and press **Review launch plan** in 1.3.3. Afiniel shows the
   download size and whether the model fits your PC, and downloads nothing until you say yes.

Afiniel installs for your Windows account only, so it does not need administrator rights.

## Install with winget

Once the package is listed in winget, you can also run:

```powershell
winget install Afiniel.AfinielAgent
```

## Updates

Afiniel **updates itself**. When a new version is ready you see **Restart to update**: click it and
Afiniel restarts on the new version. Your chats, memories and settings are kept.

## Uninstall

Open Windows **Settings → Apps → Installed apps**, find **Afiniel Agent** and choose **Uninstall**.
Your data folder (`%APPDATA%\Afiniel Agent`) is left in place so a reinstall keeps your chats; delete
it yourself if you want everything gone. Export your chats first from **Settings → Data** if you want a copy.

Next: [[Getting Started]].
