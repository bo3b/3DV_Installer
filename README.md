# 3D Vision Installer

Installs the NVIDIA **3D Vision Driver** on any modern NVIDIA display driver after **425.31** (including 5xx and 6xx+ DCH drivers on Windows 10/11), restoring DirectX 9 stereoscopic 3D support, installing the USB IR emitter driver, and fixing NVIDIA Control Panel stalls.

## Usage

1. Extract `3DV_Installer.7z` so that `3DV_Installer.exe`, `3DVisionDriver\`, and `Extras\` sit side-by-side in the same folder.
2. Run **`3DV_Installer.exe`** (it requests Administrator privileges via UAC).
3. Wait for all 7 stages to complete — no reboot or 3D Vision Setup Wizard is required.

## What It Does

1. **USB IR Emitter Driver** — Stages and installs `NV3DVisionUSB.Driver\nvstusb.inf` via `pnputil.exe` so the USB emitter works whether plugged in now or later.
2. **DCH `Resource.dat` Fix** — Copies `Extras\Resource.dat` to `C:\ProgramData\NVIDIA\Resource.dat`. DCH drivers stopped bundling this file, causing the original 3D Vision installer to abort without it.
3. **Version Patching** — Uses `Extras\rcedit.exe` to patch `NvSCPAPI.dll` and `NvSCPAPI64.dll` file/product versions to match the currently installed NVIDIA display driver (`7.17.1X.XXXX`, e.g. `7.17.16.1062` for 610.62) so 3D Vision `setup.exe` passes its driver version check.
4. **Silent 3D Vision Install** — Runs `3DVisionDriver\setup.exe /s` to silently install the 3D Vision runtime without launching the interactive wizard.
5. **NVIDIA Control Panel Stall Fix** — Deploys `_nvstapisvr.dll` and `_nvstapisvr64.dll` into the active `NVDisplay.ContainerLocalSystem` plugin folder in `DriverStore` and waits for `\\.\pipe\stereosvrpipe` to come online.
6. **Stereo3D Registry Parameters** — Populates `HKLM\SOFTWARE\WOW6432Node\NVIDIA Corporation\Global\Stereo3D` with sensible defaults and hotkeys, marks the wizard/medical check complete, and selects 3D Vision hardware glasses instead of red/cyan Discover anaglyph.
7. **Enable 3D** — Runs `nvstlink.exe /enable`.

---

## Backstory: NVIDIA Control Panel Stalls on DCH & 600+ Drivers

When 3D Vision is installed on DCH drivers newer than **452.06**, opening the NVIDIA Control Panel normally introduces multi-second freezes on every page transition or stereo call.

### Why It Stalls
- The Control Panel stereo client (`NvSCPAPI*.dll`) talks to a background stereo server over the named pipe `\\.\pipe\stereosvrpipe`.
- That pipe server lives in `nvstapisvr64.dll`, which runs as an optional plugin (`_nvstapisvr64.dll` — the leading underscore marks optional plugins) inside the **`NVIDIA Display Container LS`** Windows service (`NVDisplay.ContainerLocalSystem`).
- Starting after **452.06**, NVIDIA stripped 3D Vision plumbing out of the base display driver, removing the `PluginFolderPath` registry value that the 3D Vision installer used to locate the container's plugin folder. Meanwhile, DCH drivers relocated `Display.NvContainer` into a `SYSTEM`-owned `DriverStore` folder (`C:\Windows\System32\DriverStore\FileRepository\nv_dispi.inf_amd64_<hash>\Display.NvContainer\plugins\LocalSystem`).
- With `_nvstapisvr64.dll` never deployed, nobody serves `\\.\pipe\stereosvrpipe`, and every Control Panel stereo query blocks until its pipe connection times out. (Earlier debugging notes: [MTBS3D thread](https://www.mtbs3d.com/forum/viewtopic.php?p=192917).)

### What Changed Again in 600+ Drivers
- **452.06 through 5xx drivers** passed all container flags directly on the service command line (`HKLM\SYSTEM\CurrentControlSet\Services\NVDisplay.ContainerLocalSystem` → `ImagePath`):
  ```text
  ...\Display.NvContainer\NVDisplay.Container.exe -s NVDisplay.ContainerLocalSystem ... -d C:\Windows\System32\DriverStore\FileRepository\nv_dispi.inf_amd64_<hash>\Display.NvContainer\plugins\LocalSystem -r ...
  ```
- **600+ drivers (NvContainer v1.48+, e.g. 610.62)** moved those flags out of `ImagePath` into a per-line response file referenced via `-arg`, using `<ExeDir>` as a placeholder for `NVDisplay.Container.exe`'s folder:
  - `ImagePath`:
    ```text
    ...\Display.NvContainer\NVDisplay.Container.exe -arg <ExeDir>\arguments.txt
    ```
  - `arguments.txt`:
    ```text
    -d
    <ExeDir>\plugins\LocalSystem
    ```

### How `FixControlPanelStalls` Handles Both
1. **Locate the plugin directory** (`ResolveContainerPluginDir` in `Installer.cs`):
   - First looks for `-d` directly on `ImagePath` (452.06–5xx).
   - If not present inline, looks for `-arg`, expands `<ExeDir>` from the container `.exe` path, reads `arguments.txt`, and extracts `-d` from there (600+).
2. **Temporarily unlock DriverStore ACLs**:
   - Enables `SeTakeOwnershipPrivilege` / `SeRestorePrivilege`, temporarily takes ownership of `plugins\LocalSystem` for `Administrators`, grants `FullControl`, copies `_nvstapisvr.dll` and `_nvstapisvr64.dll` in, and restores the original `SYSTEM` owner and ACL in a `finally` block.
3. **Hot-load without reboot**:
   - `NVDisplay.Container.exe` actively watches `plugins\LocalSystem` for directory changes, verifies the NVIDIA Authenticode signature on `_nvstapisvr64.dll`, loads it within ~1 second, and opens `\\.\pipe\stereosvrpipe`.

### Important Notes for Future Changes
- **Do not run `rcedit` on `nvstapisvr*.dll`**: `NVDisplay.Container.exe` uses secure signature verification when loading plugins (`NvcPluginLoadHelper`). Modifying `nvstapisvr64.dll` breaks its NVIDIA digital signature and causes the container to reject it. Only `NvSCPAPI*.dll` needs version patching.
- **Keep `FixControlPanelStalls` ordered after `Run3DVInstaller`**: Because the container hot-loads `_nvstapisvr64.dll` the moment it lands in `plugins\LocalSystem`, `setup.exe /s` should finish first so supporting 3D Vision files (`nvwl64.dll`, `nvstres64.dll`) and registry keys are already installed.

---

## Building & Releases

- **CI Build** (`.github/workflows/ci_build.yml`): Runs automatically on pushes to `master` — publishes a self-contained single-file `.NET 8` `win-x64` executable, unpacks `NVidia\3DVision.exe` + `NVidia\NV3DVisionUSB.Driver` into `3DVisionDriver\`, and archives `3DV_Installer.7z`.
- **Publish Release** (`.github/workflows/create_release.yml`): Triggered manually via GitHub Actions (`workflow_dispatch`) with a tag and release name to build and attach `3DV_Installer.7z` to a GitHub Release.
