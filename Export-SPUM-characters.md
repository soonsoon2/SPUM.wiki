# Use the prefab in code

Every unit you save is a prefab in `Assets/SPUM/Resources/Units`. The `SPUM_Prefabs` component on it plays animations by **state** and **clip index**.

| State | Used for |
|---|---|
| `IDLE` | Standing |
| `MOVE` | Walking or running |
| `ATTACK` | Attacks and skills |
| `DAMAGED` | Getting hit |
| `DEBUFF` | Stun and other debuffs |
| `DEATH` | Dying |
| `OTHER` | Buff, sit, concentrate and others |

The clip index is the clip's position in that state's list. You can see the lists in the **ANIM STATE** tab of the SPUM scene.

1. Drag a saved unit prefab into your scene.
2. Add a script like this to the unit (the root object, or a parent of it):

```csharp
using UnityEngine;

public class MyUnit : MonoBehaviour
{
    SPUM_Prefabs unit;

    void Start()
    {
        unit = GetComponentInChildren<SPUM_Prefabs>();
        if (!unit.allListsHaveItemsExist()) unit.PopulateAnimationLists();
        unit.OverrideControllerInit();          // call once before playing animations
        unit.PlayAnimation(PlayerState.IDLE, 0);
    }

    public void Walk()   => unit.PlayAnimation(PlayerState.MOVE, 0);
    public void Attack() => unit.PlayAnimation(PlayerState.ATTACK, 0);
    public void Die()    => unit.PlayAnimation(PlayerState.DEATH, 0);

    // SPUM units face left. Flip the unit to face right.
    public void FaceRight(bool right) =>
        unit.transform.localScale = new Vector3(right ? -1 : 1, 1, 1);
}
```

For a complete example with click-to-move, see `Assets/SPUM/Sample/Script/PlayerObj.cs` and `PlayerManager.cs` in the [sample scene](https://github.com/soonsoon2/SPUM/wiki/How-to-use-SPUM#sample-scene).

Older SPUM versions used Animator parameters such as `RunState` and `Attack`. In 1.7.0 and later, use `PlayAnimation` as shown above.

# Move units to another project

The other project needs SPUM too, because the prefabs use SPUM's scripts and part images.

1. Install the same SPUM version in the other project (see [Install](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment)). Install the same add-on packs if your units use them.
2. Copy your unit prefabs (with their `.meta` files) into `Assets/SPUM/Resources/Units` of the other project.

You can also right-click a unit prefab, choose **Export Package…**, keep **Include dependencies** on, and import that package in the other project. Do not import it into a project that has a different SPUM version.

# Sprite sheet and GIF (beta)

The sprite sheet exporter saves each animation of a unit as a sprite sheet image, and optionally as a GIF.

1. Open `Assets/SPUM/Sprite_SheetExporter(Beta)/Scene/SPUM_SheetExporter.unity`.
2. Set the Game view to at least 1920×1080. If it is smaller, the Inspector shows a warning and an **OK Change resolution now.** button.
3. Select **SPUM_ExporterManager** in the Hierarchy and set the unit prefab in the Inspector.
4. Choose the options (image name, separate files per clip, scale, frame rate, GIF export and GIF background), then press **Make Sprite Images**. **RELOAD CLIP DATA** reloads the unit's clips.
5. Images are saved in `Assets/SPUM/ScreenShots`, GIFs in `Assets/SPUM/ScreenShots/GifExports`.

To use a sheet in Unity: set **Texture Type** to *Sprite (2D and UI)* and **Sprite Mode** to *Multiple*, then slice it in the **Sprite Editor** by cell count and set the pivot at the character's feet.

The exporter is a beta tool and its options may change.
