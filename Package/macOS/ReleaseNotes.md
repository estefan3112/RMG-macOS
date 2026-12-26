Unofficial macOS build of Rosalie's Mupen GUI for Apple Silicon, with the mupen64plus-core dynarec. Based on RMG v0.9.2.

Plugins: paraLLEl-RDP/RSP, GLideN64, SoftRDP, RSP HLE, RSP CXD4, RMG-Audio, RMG-Input, RMG-Input-GCA. Slang shader presets (e.g. koko-aio) via librashader in paraLLEl-RDP.

New in this release
Based on upstream RMG v0.9.2, which includes the paraLLEl-RSP fix for Gauntlet Legends, World Driver Championship and Stunt Racer 64.
SoftRDP, the accurate software renderer, is now available on macOS. Set Scale to 2 in its settings for a sharper picture.
GLideN64: MSAA no longer crashes RMG on macOS. Anti-aliasing up to 4x is available in the GLideN64 settings.
GLideN64: threaded video works on macOS. It works best together with Frame buffer → Copy color buffer to RDRAM → Asynchronous.
GLideN64: the async shader compilation option is hidden on macOS, because macOS's OpenGL 4.1 can't support it.
MoltenVK: VSync in paraLLEl-RDP really waits for finished frames (since macos-v0.9.1-4).
Vulkan drivers
On macOS 26 (Tahoe) and newer, RMG uses KosmicKrisp, LunarG's conformant Vulkan 1.4 driver built on Metal 4. On older macOS it uses MoltenVK.
To choose the driver yourself, go to Settings → Interface → Emulation → Vulkan driver: Automatic, MoltenVK or KosmicKrisp. KosmicKrisp is greyed out where it isn't supported. Restart RMG after changing it.
Tips for smooth play on smaller Macs
Heavy shader presets (koko-aio with Ambilight or the PAL vintage presets) cost the most GPU time. A lighter preset (e.g. crt-cgwg-fast) or a lower upscaling factor helps the most.
A scaled ("looks like") display resolution makes macOS render more pixels than the screen shows. An unscaled resolution, or a smaller window, lowers the GPU load.
In GLideN64, RSP HLE is much lighter than paraLLEl-RSP. Use paraLLEl-RSP only for games that need it, such as Gauntlet Legends.
If a game misbehaves on KosmicKrisp, switch to MoltenVK in the settings and tell us which game it was.

The app is signed and notarized. Drag RMG.app from the DMG into Applications.
