Unofficial macOS build of [Rosalie's Mupen GUI](https://github.com/Rosalie241/RMG) for Apple Silicon, with the mupen64plus-core dynarec.

Plugins: paraLLEl-RDP/RSP, GLideN64, RSP HLE, RSP CXD4, RMG-Audio, RMG-Input, RMG-Input-GCA. Slang shader presets (e.g. koko-aio) via librashader in paraLLEl-RDP.

### New: KosmicKrisp Vulkan driver
- On **macOS 26 (Tahoe) and newer**, RMG now uses [KosmicKrisp](https://www.lunarg.com/), LunarG's conformant Vulkan 1.4 driver built on Metal 4. On older macOS it uses MoltenVK as before.
- To choose the driver yourself, go to **Settings → Interface → Emulation → Vulkan driver**: Automatic, MoltenVK or KosmicKrisp. KosmicKrisp is greyed out where it isn't supported. Restart RMG after changing it.
- paraLLEl-RDP now plays at a steady 60 fps on KosmicKrisp in a window with VSync on.

### Tips for smooth play on smaller Macs
- Heavy shader presets (koko-aio with Ambilight or the PAL vintage presets) cost the most GPU time. A lighter preset (e.g. crt-cgwg-fast) or a lower upscaling factor helps the most.
- A scaled ("looks like") display resolution makes macOS render more pixels than the screen shows. An unscaled resolution, or a smaller window, lowers the GPU load.
- If a game misbehaves on KosmicKrisp, switch to MoltenVK in the settings and tell us which game it was.

The app is signed and notarized. Drag RMG.app from the DMG into Applications.
