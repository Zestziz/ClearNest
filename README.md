# ClearNest

A calmer way to see what is using your Windows storage, review cleanup candidates, and decide what to remove.

![ClearNest storage overview](docs/shots/01-home.png)

## What it does

- Shows free and used space for your drives.
- Finds temporary files, browser and app caches, crash reports, and other cleanup candidates.
- Labels safe items separately from items that need your review.
- Includes a folder by folder space map and a largest files list.
- Waits for your confirmation before cleanup.

## Run locally

Requires Windows 10 version 2004 or later and the .NET 10 SDK.

```powershell
dotnet run --project src/ClearNest
```

For made-up demo data that does not inspect or modify files on your PC:

```powershell
dotnet run --project src/ClearNest -- --demo
```

## Screens

| Overview | Review | Space map |
| --- | --- | --- |
| ![Drive overview](docs/shots/01-home.png) | ![Cleanup review](docs/shots/03-results.png) | ![Space map](docs/shots/05-space-map.png) |

## Project notes

ClearNest is an evolving project that includes code derived from [Roomy by krezio](https://github.com/krezio/roomy). ClearNest-authored changes are copyright © 2026 Zestziz and licensed under MIT. The original Roomy MIT notice is preserved in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

The app is a Windows WPF project. Main screens live in `src/ClearNest/MainWindow.xaml`; shared colors and controls live in `src/ClearNest/Themes/Styles.xaml`.

Screenshots use the built-in demo data.
