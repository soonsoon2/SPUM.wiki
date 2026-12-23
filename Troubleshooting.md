# Troubleshooting

Check your versions first: SPUM 1.9.0 needs **Unity 6000.0 ~ 6000.3 (Built-in Render Pipeline)** (the free version runs from Unity 2022.3), and add-ons should be **3.1.2**. The version is at the top of `Assets/SPUM/README.txt` and on the SPUM screen (VER 190).

### Script errors after import, for example `'SPUM_Prefabs' does not contain a definition for 'UnitTypeChanged'` or `'isRideHorse'`

Two SPUM versions are mixed in the project, usually an old SPUM or old free version next to a newer one.

1. Back up `Assets/SPUM/Resources/Units`. In free 1.0.2 the units are in `Assets/Resources/SPUM/SPUM_Units`; they cannot be opened in 1.9.0, so copy the whole project first if you want to keep using them.
2. Delete `Assets/SPUM`, and `Assets/Resources/SPUM` if it exists.
3. Import SPUM 1.9.0 again (paid: **Tools → SPUM → Clean Install** also works), then the add-ons.

### Many script errors on Unity 2021 or older

Open the free version with Unity 2022.3 ~ 6000.3, and the paid version with Unity 6000.0 ~ 6000.3 (Built-in Render Pipeline).

### `Button does not contain a definition for 'onClick'` or other UI errors

The uGUI package is missing or a script in your project is also named `Button`. Install **uGUI** (com.unity.ugui) in the Package Manager, or rename your own `Button` class.

### The part list is empty, or an add-on does not show up

Select **SPUM_Manager** in the Hierarchy of the SPUM scene and press **REGENERATE DATA & LOAD PACKAGES** in the Inspector. Each pack folder in `Assets/SPUM/Resources/Addons` needs its `Index.json`.

### `Animator.GotoState: State could not be found` when previewing animations

The unit's animation data is out of date. Press **REGENERATE DATA & LOAD PACKAGES**, then load the unit and save it again with **EDIT UNIT**. If you updated from an old version, see [Update SPUM](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment#update-spum).

### Buttons do not react, or input errors appear

SPUM supports both the Input Manager and the Input System. Check **Edit → Project Settings → Player → Active Input Handling**. *Both* always works. With *Input System Package (New)* make sure the Input System package is installed.

### The screen layout is broken, or the exporter shows a gray image

Set the Game view to 1920×1080 (Full HD) or larger.

### A unit loaded from a code or from another project has missing parts

The parts come from a package that is not installed in this project. Install the same add-on packs, then press **REGENERATE DATA & LOAD PACKAGES**.

Still stuck? Open an [issue](https://github.com/soonsoon2/SPUM/issues) with your Unity version, SPUM version and the first error in the Console, or write to soonsoon@soonsoons.com.
