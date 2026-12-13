<h1 align="center">Foundry Hiero - Asset Pipeline and Build Packaging Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6f42c1?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Foundry Hiero - asset compiler, build packager, Windows game tools, distributable files</i></p>

<p align="center"><img src="./assets/cover.png" alt="Foundry Hiero on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Open Install Guide</h2>

<p align="center">
  <a href="https://imad2562.github.io/foundry-hiero/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Foundry Hiero

Foundry Hiero is a Windows application from Foundry for compiling game assets and packaging builds into distributable files. It targets developers who build game tools and need a repeatable pipeline between raw source assets and a shippable package.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or faster |
| RAM | 8 GB | 16 GB |
| GPU | DirectX 11 capable | DirectX 12 capable, 4 GB VRAM |
| Storage | 5 GB free, SSD | 20 GB free NVMe SSD |
| Toolchain | .NET Desktop Runtime 6.0 | .NET Desktop Runtime 8.0 |

## Recipes

### Recipe 1: Import a source asset folder into a project

Bring a folder of raw assets under pipeline control.

1. Open **File > New Project** and pick a project directory on a local SSD.
2. Right-click the **Assets** node and choose **Import Folder**.
3. Select the source folder and confirm the import rule preset.
4. Review the detected file types in the **Import Summary** dialog and click **Apply**.

**Gotcha:** Files inside nested folders with duplicate base names collide on import unless you enable **Preserve Directory Structure**.

### Recipe 2: Compile assets to a target platform bundle

Turn imported sources into compiled output for one platform.

1. Open the **Build** menu and choose **Compile Assets**.
2. Select the target platform profile from the dropdown.
3. Set the output directory and enable **Incremental Compile** for repeat runs.
4. Click **Compile** and watch the job log pane for per-asset results.

**Gotcha:** Incremental compile skips unchanged sources by timestamp, so a touched-but-identical file still triggers a full recompile of that asset.

### Recipe 3: Package a build into a distributable file

Wrap compiled output into a single shippable artifact.
​
1. Choose **Build > Package Build**.
2. Pick the compiled bundle from the previous compile run.
3. Choose the package format and set the output filename and version string.
4. Add any runtime redistributables under **Include Files** and click **Package**.

**Gotcha:** Version strings with spaces break the default package manifest naming, so use dots or hyphens instead.

### Recipe 4: Set up a per-platform compile profile

Keep platform-specific settings separate so builds stay reproducible.

1. Open **Project > Profiles** and click **New Profile**.
2. Name the profile after the target platform and select the platform type.
3. Set texture format, compression level, and output paths for that platform.
4. Click **Save**, then assign the profile in the **Compile Assets** dialog.

**Gotcha:** Editing a profile does not retroactively recompile existing bundles; run a clean compile to pick up format changes.

### Recipe 5: Exclude debug assets from a release package

Keep test content out of shipped builds without deleting it.

1. Open the **Assets** panel and select the folders holding debug content.
2. Right-click and choose **Set Build Tags**.
3. Add the tag `exclude-release` and confirm.
4. In the **Package Build** dialog, enable **Apply Tag Filters** before packaging.

**Gotcha:** Tag filters apply only at package time, so the compiled bundle still contains the excluded assets until you recompile with the filter active.

### Recipe 6: Inspect and export a compile log

Diagnose a failed asset or hand a log to a teammate.

1. Open **View > Job Log** after a compile or package run.
2. Filter by severity using the level buttons above the log list.
3. Select a failed entry to see the source path and error detail.
4. Click **Export Log** and save as a `.txt` or `.json` file.

**Gotcha:** The log pane keeps only the current session by default, so export before closing the app or the history is lost.

## FAQ
​
### Can Foundry Hiero compile the same project for more than one platform in a single run?
Yes, add multiple platform profiles to a compile batch in the **Compile Assets** dialog and each profile produces its own bundle.

### Where does Foundry Hiero store compiled output by default?
Compiled bundles land in the `Build/Compiled` folder inside the project directory unless you override the output path per profile.

### Does packaging a build modify the compiled bundle on disk?
No, packaging reads the bundle and writes a separate distributable file, leaving the compiled output untouched.

### Can I run Foundry Hiero builds from a command line?
Yes, the installed CLI accepts a project path and a profile name to trigger compile and package steps for scripted builds.

## Notes

Foundry Hiero is a product of Foundry. Windows, DirectX, and .NET are trademarks of Microsoft Corporation. Asset format support and pipeline behavior depend on the project profiles you configure.

<!-- m:5c7dea9b1d -->
