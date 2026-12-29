VKD3D-proton 3.2.0 + automatic Wave32-on-Wave64 emulation (64-bit only)

## WHAT IT DOES
  On GPUs whose minimum subgroup size is above 32 (AMD Polaris / Vega) every compute / mesh / task
  shader with more than 32 threads gets Wave32 semantics emulated by dxil-spirv, and [WaveSize(32)]
  shaders with more than 32 threads are allowed to run instead of failing pipeline creation.
  On RDNA and newer nothing changes.

## HOW TO VERIFY IT IS ACTIVE (vkd3d.log)
  Always, at startup:
     "Wave32 emulation: ACTIVE for compute-like shaders with more than 32 threads (WaveLaneCountMin = 64)..."
  Only when a [WaveSize(32)] shader with >32 threads gets compiled:
     "Wave32 emulation: allowing [WaveSize(32)] shader <hash> (<n> threads) on wave64 hardware."
  If the ACTIVE line is missing, these are not the DLLs being loaded.

## SWITCH IT OFF (A/B testing)
  VKD3D_DISABLE_WAVE32_EMULATION=1      (log then says "DISABLED")

## IMPORTANT: SHADER CACHE
  Shaders already in vkd3d's disk cache are NOT recompiled. Anything cached by stock vkd3d-proton
  (or by an earlier build) keeps its old SPIR-V. For a proper test i recommend to clean it first.

## Build
```
meson setup --cross-file build-win64.txt --buildtype release --strip --prefix $HOME/vkd3d-out --bindir x64 --libdir x64 build.64
       meson configure build.64 -Dc_args='-DPATHCCH_NONE=0x00000000' -Dcpp_args='-DPATHCCH_NONE=0x00000000'   (only because Ubuntu 24.04 mingw-w64 is 11.0.1; Debian 13 has 12+)
       ninja -C build.64 install
```
