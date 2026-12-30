## ReStock fix: see-through recesses ([#16](https://github.com/rockmeowstar/KSP_ShineFix/issues/16))

ShineFix now preserves the original draw order when it replaces an opaque body shader. The back of the extended ladder stays visible with body reflections on. The same fix covers the Magnetometer Boom and Communotron 88-88.

| Before: hangar visible through the ladder bay | After: solid back wall |
|---|---|
| ![Before: runway markings visible through the recess](https://raw.githubusercontent.com/rockmeowstar/KSP_ShineFix/2.0.31/assets/2.0.31/ladder-before.png) | ![After: the recess has a solid back wall](https://raw.githubusercontent.com/rockmeowstar/KSP_ShineFix/2.0.31/assets/2.0.31/ladder-after.png) |

## Material names for part authors

| Material name | Effect with ShineFix |
|---|---|
| `ShineFix_Window` | Reflective glass with adjustable transparency |
| `ShineFix_Body` | Adjustable body reflections |
| `ShineFix_Foil` | Soft foil reflections |
| `ShineFix_SolarPanel` | Glossy solar cells |
| `ShineFix_Engine` | Polished metal with support for animated glow |

**Enable:** Name the material in Unity, export the `.mu`, and install ShineFix. No patch required.

[Authoring guide](https://github.com/rockmeowstar/KSP_ShineFix/blob/2.0.31/docs/MATERIALS.md) · [Orbital Scout example](https://github.com/rockmeowstar/KSP_ShineFix/tree/2.0.31/examples/OrbitalScout)

## Update

Replace `GameData/000_ShineFixDynamic` with the folder from the release ZIP. Keep your existing dependencies. The example craft is optional.
