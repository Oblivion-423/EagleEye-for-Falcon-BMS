# EagleEye-for-Falcon-BMS-4.38u2
Variable-power cockpit scope for the F-15A/B/C/D in Falcon BMS.
Eagle Eye adds an 8×–32× variable-power scope to the left or right HUD frame of the F-15A/B/C/D. The live view and first-focal-plane reticle scale together. Setup requires the verified Falcon BMS **4.38.2 x64** build.

## Install

1. Close Falcon BMS. Extract the entire ZIP, then run `EagleEye-Setup.exe` from the extracted folder.
2. Select the Falcon BMS folder that contains `Bin`, `Data`, and `User`. Click **Check** to see which cockpits setup will cover. **Expanded diameter multiplier** defaults to **3.5×** and accepts values from **1.5× to 5.0×**. Setup writes this value into the cockpit model during installation.
3. Under **Eyepiece Display**, select the **Scope mount** and click **Install / Update**. Start the game with the Falcon BMS Launcher and enable **DRAW MIRRORS** in the game's graphics settings.
4. To uninstall, close BMS, open setup, select the same BMS folder, and click **Uninstall**. Setup restores the original files and keeps your settings. To change the expanded diameter of an installed scope, uninstall and reinstall with the new value.

Setup checks the base data and installed theaters for supported F-15 cockpit definitions, including `F-15AB`, `F-15C`, `F-15C AGRS`, and `F-15C-type`. **Include legacy F-15AB** uses the local base F-15AB cockpit and clickable controls in supported theaters that ship an older model. Uninstalling restores their original files. **Check** reports unverified or modified cockpit definitions.

## Use the scope

- Press **Ctrl+Shift+Page Up** to zoom in or **Ctrl+Shift+Page Down** to zoom out. A tap changes magnification by 1×. Holding the shortcut for about 0.35 seconds starts repeating in 1× steps, and releasing it keeps the current magnification.
- In the Falcon BMS Launcher, bind a controller axis to **Range Knob**. With the default input mode, moving the knob takes over zoom control. The keyboard shortcuts remain available.
- Move your head toward the scope's mounting side and hold beyond the trigger distance for about 0.18 seconds to expand the eyepiece. Use head tracking or BMS's middle-mouse translation. The default trigger distance is **100 mm**. Move back to about **23 mm** below the trigger distance to begin collapsing the enlarged view.
- Center your eye behind the eyepiece for a nearly full circular view. Moving off center produces a crescent-shaped shadow over the scene and reticle. Moving forward or aft away from the default eye position narrows the view from the edges.
- To change controls or display settings, close BMS, select your BMS folder in setup, and click **Save Settings** after making changes. The settings take effect the next time you start BMS. **Install / Update** keeps the installed cockpit coverage, expanded diameter, and saved zoom bindings.

## Setup options

| Option | What it does |
|---|---|
| Keyboard + BMS Range Knob | Default mode. Lets you record separate keyboard shortcuts for Zoom In and Zoom Out. |
| Keyboard Only | Uses the keyboard shortcuts recorded in setup. |
| BMS Range Knob Axis | Maps the knob position to 8×–32×. Bind the axis in the Falcon BMS Launcher. |
| BMS MAN RANGE Buttons | Uses the existing MAN RANGE Knob Up / Down bindings. If a binding is missing from the F-15 key file, Eagle Eye uses the matching binding from the general key file with the same name. Existing F-15 bindings take precedence, and conflicts are logged. |
| Custom Buttons | Click **Record Input** for each direction and press the desired controller button or keyboard shortcut. |
| Custom Controller Axis | Click **Record Axis**, then move the desired axis through its full travel to bind it. |
| Reverse zoom axis | Reverses the direction that increases magnification. |
| Scope mount | Selects the left or right HUD frame and sets the direction used to trigger expansion. The default is right. |
| Lean distance to expand | Sets the lateral trigger distance toward the scope from 10 to 400 mm in 1 mm steps. |
| Render live view only when expanded | Shows a matte eyepiece in the normal view and renders the live scene after the eyepiece expands. Saving this setting updates the eyepiece model, so close BMS first. |
| Show live view in the mounting-side eye only (VR) | On by default. The eye on the scope's side sees the live view. The other eye sees the housing and matte eyepiece. Turn this off to show the live view in both eyes. |
| Dynamic eyepiece shadow | On by default. The shadow follows your head position. Turn it off for a full circular view. |
| Eye relief offset | With **Dynamic eyepiece shadow** on, adjusts the ideal eye position from -300 to +300 mm in 1 mm steps. Positive moves it forward. The default is 0 mm. |

When you save settings from an older release that stored distances in centimeters, setup converts them to millimeters at the same physical distances.

## Performance and compatibility

**Eagle Eye can increase GPU load and reduce frame rates on lower-performance PCs.** Enable **Render live view only when expanded** under **Eyepiece Display** to reduce rendering load while you are in the normal cockpit view.

Eagle Eye uses the F-15 cockpit mirror rendering pass. The stock rear-view mirrors in affected cockpits are unavailable while Eagle Eye is active.

Uninstall Eagle Eye before updating BMS. If a managed file has changed, setup reports the conflict and keeps its recovery record. Runtime logs are stored in `User/Logs/EagleEye-<PID>.log`.

Installation and restoration were tested offline. Earlier in-game testing in the Korea theater's F-15C covered keyboard controls, the native Range Knob axis, live eyepiece zoom, and rightward expansion using the middle mouse button. Other variants, theaters, and the rear seat still need individual in-game verification.
