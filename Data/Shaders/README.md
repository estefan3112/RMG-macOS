# Bundled shaders

These RetroArch slang shaders are bundled with RMG for the paraLLEl-RDP
shader presets. They come unchanged from
[libretro/slang-shaders](https://github.com/libretro/slang-shaders)
(commit `3685eda59ffd2ebe1b12cc4640581dc23552ce88`), keeping its folder layout so the presets work as is.

| Preset | Author | License |
|---|---|---|
| `crt/crt-easymode.slangp` | EasyMode | GPL (see `crt/shaders/crt-easymode.slang`) |
| `crt/crt-cgwg-fast.slangp` | cgwg, Themaister | GPL-2.0-or-later (see `crt/shaders/crt-cgwg-fast.slang`) |
| `bezel/koko-aio/koko-aio-ng.slangp` (and its presets) | kokoko3k | GPL-3.0 (see `bezel/koko-aio/LICENSE`) |

`bezel/koko-aio/koko-aio-ng.slangp` has one change compared to upstream, taken from
[estefan3112/koko-aio-slang](https://github.com/estefan3112/koko-aio-slang): the background
textures (`bg_under`, `bg_over`, `backdrop`) use `clamp_to_edge`, so the background isn't
mirrored and repeated in windows wider than the background picture.
`bezel/koko-aio/textures/background_over.png` is replaced with an N64-themed
background by estefan3112 (same size and transparent screen area as the original).

The `*_RMG.slangp` presets in the koko-aio folder are RMG's own presets
(by estefan3112), based on koko-aio's `Monitor-Ambilight-immersive`,
`Tv-NTSC_Generic-AA_sharp-Selective` and `tv-PAL-my-old` presets, with
bezel and background settings added.

More shaders: any `.slangp` preset from the full slang-shaders collection
can be chosen with *Custom* in the paraLLEl-RDP settings.
