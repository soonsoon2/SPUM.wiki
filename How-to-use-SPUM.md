This page follows SPUM Manager **1.9.0** (paid and free). The screens come from the free version; the paid version has more parts and a horse button.

# Screen layout

Open `Assets/SPUM/Scene/SPUM_Scene.unity` and press **Play**. Set the Game view to 1920×1080 to get the layout below.

![SPUM main screen](https://github.com/soonsoon2/SPUM/wiki/images/190/01_main.png)

| Area | What it does |
|---|---|
| Left column | **RANDOM COLOR** (when on, random also picks colors) · **SAVE UNIT** (becomes **EDIT UNIT** while you edit a loaded unit) · **LOAD UNIT** · **NEW UNIT** · **UNIT CODE** |
| Top of the preview | Unit name (used as the prefab name) and the number of saved units |
| Beside the preview | **+ / −** zoom · body button (normal unit) · horse button (paid version only) |
| Under the preview | Current clip and its length · **TIME** (scrub through the clip) · **SPEED** (playback speed) |
| Bottom tabs | **CONCEPT** (concept generator) · **ANIM STATE** (clips per state) · **ANIM PRESET** (saved animation sets) |
| Right side | Part cards · **RANDOM** (all unlocked parts) · **RESET** (remove all unlocked parts) |

# Parts

The part cards are, from the top left: **Eye, Hair, Facial hair, Helmet, Clothes, Pants, Armor, Back, Weapon (one hand), Weapon (other hand)**. A card's icon turns red when that part is worn.

| Button | What it does |
|---|---|
| Card picture | Opens the part list for that slot |
| **C** | Change the color of the worn part |
| **R** | Pick a random part for this slot |
| **D** | Remove the part |
| Lock (blue) | Lock the slot. **R**, **D**, **RANDOM** and **RESET** leave locked slots alone. |
| **M** (Hair card) | Turn the hair mask on or off, for hair worn under a helmet |

**Choose a part.** Press the card picture. The list has one tab per package (for example **LEGACY**, **VER300** or an add-on). Press a part to wear it, then press **CLOSE**.

![Part list](https://github.com/soonsoon2/SPUM/wiki/images/190/02_part_select.png)

If a package or add-on is missing from the tabs, see [Troubleshooting](https://github.com/soonsoon2/SPUM/wiki/Troubleshooting).

# Colors

Press **C** on a worn part.

![Color picker](https://github.com/soonsoon2/SPUM/wiki/images/190/03_color.png)

* **TYPE 1 / TYPE 2** switch between two picker styles.
* Pick from the color field or type a HEX code (for example `712626`). **COPY** copies the HEX code.
* The slots at the bottom keep colors you use often. Press an empty slot to save the current color, and a filled slot to use it.
* Press **SELECT** to apply the color, or **X** to close.

# Preview and animation

* **+ / −** zoom the preview.
* **TIME** shows one moment of the current clip. **SPEED** slows down or speeds up playback.
* **ANIM STATE** shows the seven states: IDLE, MOVE, ATTACK, DAMAGED, DEATH, DEBUFF and OTHER. Press a state to see its clips, preview them, or add your own clips to that state.

![Animation states](https://github.com/soonsoon2/SPUM/wiki/images/190/04_anim_state.png)

* **ANIM PRESET** saves the current unit's animation set as a preset. Press **ADD** to make one. You can rename a preset and apply it to other units.

![Animation presets](https://github.com/soonsoon2/SPUM/wiki/images/190/05_anim_preset.png)

The free version has 14 clips: idle, move, normal/bow/magic attack and skill, damaged, death, stun, concentrate, buff and sit.

# Concept generator

The **CONCEPT** tab (SPUM CG, added in 1.8.0) builds a character from filters.

![Concept generator](https://github.com/soonsoon2/SPUM/wiki/images/190/06_concept.png)

1. Choose **THEME**, **RACE**, **GENDER**, **CLASS** and **STYLE**. **ALL** selects every option in a row; the red **D** clears the row.
2. **FIX BODY** keeps the current body. **STYLE ALLOW EMPTY** lets a slot stay empty when the style has no part for it.
3. Press **GENERATE**, and again for another result. **RESET** clears the filters.

The generator uses only parts that are installed in your project. In the free version the results use the free human parts.

# Save, load and edit

**Save.** Press **SAVE UNIT**. A message shows the saved name, the unit count goes up, and a new empty unit starts. The prefab is saved as `Assets/SPUM/Resources/Units/<unit name>.prefab`.

![Saved](https://github.com/soonsoon2/SPUM/wiki/images/190/08_saved.png)

**Load and edit.** Press **LOAD UNIT** to see your saved units.

![Load unit data](https://github.com/soonsoon2/SPUM/wiki/images/190/09_load.png)

* Press a unit to load it. **SAVE UNIT** changes to **EDIT UNIT**; make your changes and press it to save over the same prefab.
* The red **X** on a unit deletes it.
* **<** and **>** change pages.
* **BATCH PROCESS MODE** switches to batch mode, where you can apply the selected animation preset to all saved units.

**New unit.** **NEW UNIT** clears the editor and starts a new unit. Save your current unit first.

# Unit code

**UNIT CODE** turns the current unit into a text code, so you can share it or keep it outside Unity.

![Unit code](https://github.com/soonsoon2/SPUM/wiki/images/190/07_unit_code.png)

* The window opens with the current unit's code. Press **Copy** to copy it.
* To rebuild a unit from a code, paste the code, press **Load**, then **Apply**.
* A code can only rebuild parts that are installed in your project.

# Sample scene

`Assets/SPUM/Sample/Scene/Sample.unity` places your saved units in a small scene.

![Sample scene](https://github.com/soonsoon2/SPUM/wiki/images/190/10_sample.png)

1. Save at least one unit in the SPUM scene.
2. Open the Sample scene and press **Play**. Saved units are placed automatically.
3. Click a unit to select it and show its animation buttons, then click the ground to move it there.

Without playing, select **PlayerManager** in the Hierarchy and use its Inspector buttons: **CREATE UNIT** places saved units, **Align UNIT** lines them up, **CLEAR UNIT** removes them, and **CAPTURE UNITS** saves a picture to `Assets/SPUM/ScreenShots`. If that folder does not exist yet, create it first.

To use a unit in your own scene, see [Use characters in your game](https://github.com/soonsoon2/SPUM/wiki/Export-SPUM-characters).
