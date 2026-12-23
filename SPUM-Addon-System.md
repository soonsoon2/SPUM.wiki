# Add-on packs

Add-on packs add parts and ready-made units to SPUM. They are sold on the Unity Asset Store. Current add-on version: **3.1.2** (Unity 6000.0 ~ 6000.3, Built-in Render Pipeline).

| Pack | Asset Store |
|---|---|
| Pixel Units - SPUM Bundle Pack Basic | [link](https://assetstore.unity.com/packages/2d/characters/pixel-units-spum-bundle-pack-basic-192104) |
| 2D Retro Heroes - SPUM Premium Addon Pack | [link](https://assetstore.unity.com/packages/2d/characters/2d-retro-heroes-spum-premium-addon-pack-192747) |
| 2D Monster ORC - SPUM Premium Addon Pack | [link](https://assetstore.unity.com/packages/2d/characters/2d-monster-orc-spum-premium-addon-pack-197211) |
| 2D Monster Undead - SPUM Premium Addon Pack | [link](https://assetstore.unity.com/packages/2d/characters/2d-monster-undead-spum-premium-addon-pack-200884) |
| 2D Elf - SPUM Premium Addon Pack | [link](https://assetstore.unity.com/packages/2d/characters/2d-elf-spum-premium-addon-pack-217136) |
| 2D Modern Pack - SPUM Premium Addon Pack | [link](https://assetstore.unity.com/packages/2d/characters/2d-modern-pack-spum-premium-addon-pack-266333) |
| SPUM : Ultimate Resource Bundle Pack (effects, maps, Sample Village; no SPUM Manager) | [link](https://assetstore.unity.com/packages/2d/characters/spum-ultimate-resource-bundle-pack-345828) |

# Apply an add-on

1. In Unity open **Window → Package Manager → My Assets**, select the pack, then **Download** and **Import**.
2. The pack goes to `Assets/SPUM/Resources/Addons/<pack name>`. Each pack has a `README.txt` and an `Index.json`.
3. Open the SPUM scene and press **Play**. The pack appears as a tab in each part list.
4. If the pack does not appear, select **SPUM_Manager** in the Hierarchy and press **REGENERATE DATA & LOAD PACKAGES** in the Inspector.

**Without SPUM Manager.** The prefab units in a pack work on their own. Since 3.1.2 each pack also includes the base parts (Legacy, Ver121, Ver300) its prefabs use, so they display correctly without SPUM Manager. To edit those units or make new ones, you need SPUM Manager 1.7.0 or later.

**With the free version.** Add-on packs use the same folders as SPUM 1.9.0, so you can import them into the free version too. The base parts that come with the pack replace the free version's smaller Legacy set.

# Old add-on versions

Add-ons before 3.0.0 used the old folder system. If you update from them, delete the old pack folders and import 3.1.2. See [Update SPUM](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment#update-spum).
