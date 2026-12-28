# Fallout 4 Vulkan (DXVK) - Legacy Build

This branch is for graphics cards that the current Fallout 4 Vulkan build does not support on Windows. It is based on **DXVK 2.6.2**, the last DXVK version that accepts the older AMD drivers.

Use it if you have one of these:

* AMD RX 400 / RX 500 (Polaris), RX Vega, Radeon VII, or Vega graphics built into a Ryzen CPU
* AMD RX 5000 / RX 6000, which can be very slow with DXVK 3.x on Windows
* A CPU without AVX2

Your graphics driver must support **Vulkan 1.3**. If your card works with the current build, use that one instead.

## What is included

* The frame governor, optional draw shedding and their HUD counters
* The FO4FSRUpscaler shared texture patches
* The same `dxvk.conf` settings as the current build, including `dxvk.maxFrameRate`

The AVX2 code is left out on purpose so that the DLLs also run on older CPUs. `dxvk.showAvx2` has no effect here.

## Install

Copy `d3d11.dll`, `dxgi.dll` and `dxvk.conf` into the folder that contains `Fallout4.exe`.

## Build

Install the build tools listed in the main branch's README, then run:

```powershell
git clone --recursive --branch dxvk-2.6.2-legacy https://github.com/skonester/dxvk-Fallout4
cd dxvk-Fallout4
.\build_dx11.ps1
```

The DLLs are written to `build_clang\src\d3d11` and `build_clang\src\dxgi`.

DXVK is developed at [doitsujin/dxvk](https://github.com/doitsujin/dxvk). Do not report problems with this build there.
