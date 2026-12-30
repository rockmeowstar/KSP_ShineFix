# Automatic materials for KSP part authors

[Orbital Scout reference craft](../examples/OrbitalScout/README.md) includes a one-seat IVA, an MLI tank and a fixed solar wing. A radial foil tank and a vacuum engine complete the assembly. All five slots opt in by material name alone.

Assign a dedicated material in Unity before exporting the .mu. Set the **material name**, keeping a regular KSP shader and a main texture. No ShineFix dependency, ModuleManager patch or part ID is required.

| Material name | Suggested shader | Result with ShineFix enabled |
| --- | --- | --- |
| `ShineFix_Window` | `KSP/Specular` | The entire material slot uses standard reflective glass and the player's window opacity. With transparency off, the pane is opaque. |
| `ShineFix_Body` | `KSP/Bumped Specular` | Standard body finish using the authored texture and specular alpha. Respects Enable body reflections. |
| `ShineFix_SolarPanel` | `KSP/Specular` | Solar cells, shininess 0.95, specular #e7e7e7. Use white diffuse alpha for cells and black for seams. |
| `ShineFix_Engine` | `KSP/Emissive/Specular` | Polished nozzle metal, shininess 0.82. Use diffuse alpha for the specular mask. Assign a heat map to `_Emissive` and drive `_EmissiveColor` with a throttle animation. |
| `ShineFix_Foil` | `KSP/Bumped Specular` | Soft MLI finish, shininess 0.35, specular #404040. Keep the foil tint in RGB and wrinkles in the normal map. |

Solar and foil remain active when body reflections are disabled. Both use the stock specular texture convention. Save the alpha channel when exporting. Keep backs, hinges and frames on separate slots.

## Transparent windows and visible interiors

Enable **Enable window transparency** in ShineFix. This activates the same exterior interior system as the bundled cabin profiles. With a crewed part, add the usual KSP configuration inside PART, replacing the example name with your own loaded IVA:

```cfg
INTERNAL
{
    name = MyCabinInternal
}
```

Set CrewCapacity to the number of actual seats. Check the cabin in the editor and in flight at 20%, 50% and 80% opacity. Toggle transparency off and back on. The pane should close and the exterior cabin should disappear, then return together. The material alone cannot create missing IVA geometry.

For example, assign `ShineFix_Window` only to the pane triangles. Keep the frame on its own material. Leave a clear opening behind the pane. A visible cabin requires a matching INTERNAL and correctly aligned IVA geometry. Use a custom profile for painted windows sharing an atlas with the hull, selective masks or special lighting controls.

Names are case-insensitive. Unity instance suffixes are accepted. Keep the same material names on variants that should opt in. Explicit glass and surface profiles take priority. These defaults target KSP and Deferred shaders. Custom recolor and PBR shaders retain their own handling. Without ShineFix the model uses its authored KSP materials.
