# Requirements

* **Paid version: Unity 6000.0 ~ 6000.3 (Built-in Render Pipeline).** Tested with Unity 6000.0 and 6000.3.
* **Free version: Unity 2022.3 ~ 6000.3 (Built-in Render Pipeline).** Tested with Unity 2022.3, 2023.2, 6000.0, 6000.3 and 6000.5.
* **Required Unity packages:** uGUI and 2D Sprite. The paid package installs them for you when you import it. The free project already has them.
* **Input:** works with the old Input Manager, the Input System, or both.
* **Platforms:** the SPUM maker runs in the Unity Editor on Windows and macOS. Saved prefabs can be used in builds for any platform Unity supports.

Older Unity versions (2019–2021) are not supported by SPUM 1.9.0. The paid version and the add-on packs need Unity 6000.0 or later.

# Install the paid version

1. Buy [2D Pixel Unit Maker - SPUM](https://assetstore.unity.com/packages/2d/characters/2d-pixel-unit-maker-spum-188715) on the Unity Asset Store.
2. In Unity, open **Window → Package Manager**, choose **My Assets**, and select **2D Pixel Unit Maker - SPUM**.
3. Press **Download**, then **Import**. Unity adds the required packages (uGUI, 2D Sprite) automatically.
4. Open `Assets/SPUM/Scene/SPUM_Scene.unity` and press **Play**.

**Clean install.** If an old SPUM was in the project, or something looks broken, use **Tools → SPUM → Clean Install**. It reinstalls SPUM cleanly and opens the SPUM scene when it finishes.

# Install the free version

**Option A — open the `Unity` folder as a project**

1. Download [soonsoon2/SPUM](https://github.com/soonsoon2/SPUM) (Code → Download ZIP) or clone it.
2. In Unity Hub choose **Add project from disk**, select the `Unity` folder inside it, and open it with Unity 2022.3 ~ 6000.3 (Built-in Render Pipeline). With Unity 2023.2, use Option B: the Input System package in this project does not compile there.
3. Open `Assets/SPUM/Scene/SPUM_Scene.unity` and press **Play**.

**Option B — add it to your own project**

1. Download `SPUM_1.9.0_Free.unitypackage` from [Releases](https://github.com/soonsoon2/SPUM/releases).
2. Drag the file into your project and press **Import**.
3. Open `Assets/SPUM/Scene/SPUM_Scene.unity` and press **Play**.

# Check the install

* SPUM's files are in `Assets/SPUM`. Parts are in `Assets/SPUM/Resources/Addons/<pack>`, and each pack has an `Index.json`.
* There is no install button any more (older versions had "Install Resources Data").
* If the parts list is empty or an add-on does not appear, select **SPUM_Manager** in the Hierarchy and press **REGENERATE DATA & LOAD PACKAGES** in the Inspector. The Console shows the packages it loaded.
* SPUM's screen is laid out for 1920×1080. Set the Game view to 1920×1080 (or Full HD) for the best result.

# Update SPUM

* **Back up your units first:** `Assets/SPUM/Resources/Units`.
* **Paid 1.7.0 or later → 1.9.0:** delete the old `Assets/SPUM` folder (keep your backup), then import 1.9.0, or use **Tools → SPUM → Clean Install**. Put your units back in `Assets/SPUM/Resources/Units`.
* **Paid 1.6.x or earlier:** these versions kept parts in `Assets/Resources/SPUM`. Delete both `Assets/SPUM` and `Assets/Resources/SPUM`, then install 1.9.0. Units from these versions use an old format and may not open; if a unit shows missing parts, make it again.
* **Free 1.0.2 → free 1.9.0:** delete `Assets/SPUM` and `Assets/Resources/SPUM`, then install the free 1.9.0. Characters made with 1.0.2 are stored in `Assets/Resources/SPUM/SPUM_Units`, so this step deletes them, and they cannot be opened in 1.9.0. To keep using them, copy the whole project first or install 1.9.0 in a new project.
* **Free 1.9.0 → paid 1.9.0:** back up your units, move the project to Unity 6000.0 ~ 6000.3 if it uses an older version, then import the paid SPUM into the same project. Units made with the free version open in the paid version.
