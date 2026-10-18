**Language:** [Русский](Руководство-по-макросам) | English

---
---
# Warframe Game Settings
---

Almost all in-game settings are left at their default values. Listed below are only the settings that differ from the defaults and may potentially affect how certain macros work.

This configuration was used while developing and testing the project's scripts. It is not mandatory for all users, but if you encounter problems, these settings are worth checking.

---
### Keyboard / Mouse

- **Look Sensitivity:** `5`
- **Aim Sensitivity:** `5`
- **Aim Sensitivity (Scoped):** `5`
- **Archwing - Look Sensitivity:** `5`
- **Archwing - Aim Sensitivity:** `5`
- **Archwing - Aim Sensitivity (Scoped):** `5`
- **Auto Switch Weapon on Empty:** `Off`
- **Reload with context action input:** `Off`

---
### Interface

- **Show health over enemies:** `Off`

---
### Video

- **Display Resolution:** `1920 × 1080`
- **Field of View:** `90`
- **Graphics Settings:** `Set graphics options to their lowest values or disable them where possible.`

---
### Accessibility

- **Fire manual trigger weapons continuously:** `On`
- **Enable Screen Shake:** `Off`
- **Enable HUD Motion:** `Off`

The following options have custom colors selected in the **Customize HUD Colors** submenu:

- **Selected Ability**
- **Unselected Ability**

For both options, the **Infested** palette is selected: row 5, column 1.

---
---
# Macro Settings
---

You can configure macros in any text editor, including Windows Notepad. However, for a more convenient way to edit AHK scripts, **[Visual Studio Code](https://code.visualstudio.com/download)** is recommended, along with the **[AHK++ extension](https://marketplace.visualstudio.com/items?itemName=mark-wiemer.vscode-autohotkey-plus-plus)**, which provides syntax highlighting, suggestions, and other useful tools.

### Key Bindings

When entering keys in macro settings, use **lowercase letters** and do not add `Shift` or `Caps Lock`. For keys with a dedicated name, such as `Enter`, `Alt`, `Insert`, `Delete`, `NumPad`, and so on, you can find the correct key name [here](https://www.autohotkey.com/docs/v1/KeyList.htm).

> In some cases, AutoHotkey may not handle certain keys correctly. If an action does not work or behaves incorrectly, try specifying the key's **scancode** instead of its name.  
> For example, the `Ё` key on a Russian keyboard layout corresponds to the backtick key `` ` `` on an English layout. For keys like these, using a scancode may help avoid keyboard-layout-related issues.  
> You can find a key's scancode using the **KeyInfo** utility, available from the system tray menu whenever a macro is running. Open it and press the key to identify its scancode.

## Settings.ahk

`Settings.ahk` is the project's main file for shared settings. Configuring it correctly is important for most macros to work properly.

---
### Basic Settings

This section configures the main keys used to control scripts:

- **ReloadScriptKey** (`Insert` by default) — restarts the script so that changes to its settings take effect.
- **StopScriptKey** (`Delete` by default) — closes the script.
- **Suspend** (`Home` by default) — temporarily disables or re-enables the macros' hotkeys.

All three settings can be changed in `Settings.ahk`. The keys listed above are the default values.

**Suspend** is useful when you need to type something in the in-game chat. For example, if `E` activates a macro function, pressing it while typing may trigger the function instead of entering the letter. Press `Suspend` to temporarily disable the hotkeys, type your message, and press it again to re-enable them.

Note that `ReloadScriptKey` and `StopScriptKey` continue to work regardless of whether `Suspend` is enabled.

> **Tip:** You do not need to close and relaunch the script every time you adjust a macro. Change the relevant setting in the script file, save it, and press the reload key (`Insert` by default). The script will restart, allowing you to test the change immediately. This is useful when fine-tuning values for your PC and in-game settings.

---
### FPS

Set `SettingFPS` to the **lowest FPS you typically reach during gameplay**, including dips, rather than your average or maximum FPS.

Some macro actions depend on how quickly the game runs. At very low FPS, certain key presses may not be processed in time. The macros are designed to work at **60 FPS or higher**.

For example, if you usually get 144 FPS but it can drop to 90 during demanding moments, set this value to `90`.

---
### In-game Settings

All actions used by a macro (such as firing, aiming, and others) must be assigned to keyboard keys in Warframe's settings.

If an action is assigned to a mouse button, assign the same action to a keyboard key as well. You do not need to change your usual controls—you can continue using the mouse as normal.

In `Settings.ahk`, specify the keyboard keys assigned to these actions in the game.

<img width="934" height="577" alt="Example1EN" src="https://github.com/user-attachments/assets/3ba3ebf7-5df2-4df6-91de-19453e064f7d" />

**You do not have to use the same keys as those listed in my `Settings.ahk`.** You can either change the script's key settings to match your in-game controls or remap the in-game controls to match the values in my file.

Also note that `EmoteAgreeKey` and `EmoteAgreeKey2` represent the same in-game action assigned to two different keyboard keys. Both keys must be configured in the game's settings and in `Settings.ahk`.

<img width="911" height="48" alt="Example2EN" src="https://github.com/user-attachments/assets/bd83264c-e472-4de5-a3e1-6c2f96baa0a3" />

---
### Common Functions

The **Common Functions** section contains additional features that are available regardless of which main macro is currently running.

Their functionality is described below.

If you do not need a particular function, leave its key setting empty to disable it.

---
### Interface

This section configures the appearance of the macro interface, including its screen position, transparency, background blur, and scale.

> **Note:** To hide the macro interface, set either `GUI Position X` or `GUI Position Y` to a value greater than `1`, such as `2`, `3`, or `4`. The interface will be moved off-screen and will no longer be visible.

---

## Configuring Individual Macros

After configuring `Settings.ahk`, you can configure each individual macro using the settings and description located at the beginning of its `.ahk` file.

These sections usually explain the macro's behavior, additional options, how it works, and any usage recommendations.

> ⚠️ **Important:** If the same setting appears both in an individual macro and in `Settings.ahk`, the value in the individual macro always takes priority.

The default key for starting and stopping macros is `StartKey`, defined in `Settings.ahk`. If a particular macro uses it differently, this will be explained in that macro's description.

---
---
# Additional Functions
---

These functions are **always available**, regardless of which main macro is currently running.

---
### Madurai Ability Buff

Quickly switches to Operator mode, triggers the Madurai Focus passive **Power Transfer**, activates the **Molt Vigor** Arcane, and  then returns to the Warframe.

This function streamlines the buffing sequence, allowing you to prepare your next Warframe ability without performing every step manually.

`cameraSTB` - determines how far the camera is raised back up after applying the buff. Adjust this value according to your mouse sensitivity in Warframe.

**Key:** `mAbilityBuffKey`

---
### Energy Drain

Works in Operator mode and quickly drains the Operator's energy, allowing you to activate the **Eternal Onslaught** Arcane.

The following options can also be enabled:

- `AddAbilityED1` — uses an Operator ability once before draining energy to activate the **Eternal Eradicate** Arcane.
- `MagusMeltED1` — builds charges of the **Magus Melt** Arcane while draining energy.

> **Note:** `MagusMeltED1` may not work correctly below 100 FPS. When enabled, the energy-draining process also becomes visibly slower and more noticeable.

**Key:** `EnergyDrainKey`

---
### Magus Anomaly

Allows you to continuously trigger the effect of the **Magus Anomaly** Arcane.

The behavior is controlled by `MagusAnomalySpam`:

- `False` — press the activation key to turn the function on; press it again to turn it off.
- `True` — the function runs only while the activation key is held down.

**Key:** `MagusAnomalyKey`

---
### Cancel Animation

Almost instantly cancels the transference animation between the Operator and the Warframe.

For the function to work correctly, you must be standing **on a flat surface**, with no obstacles directly in front of your character.

> ⚠️ **Important:** This mechanic relies on quirks (bugs) in the game's animation behavior. The Warframe developers may fix this behavior in the future, in which case the function may stop working or behave differently.

**Key:** `CancelAnimationKey`

---
### SkipArchGun

Allows you to quickly deploy the **Archgun**, skipping its normally lengthy animation.

This function relies on quirks (bugs) in the game. After the Archgun is summoned quickly, a hidden **15-second timer** starts. When the timer expires, the game checks whether the Archgun is equipped.

If the Archgun is not equipped when the timer expires, the game may lock the melee weapon key. This can prevent you from using melee attacks, dismounting from the Archwing, and performing other actions associated with that key.

To remove this lock, equip and then put away any fishing spear. Therefore, make sure you have a fishing spear in your gear before using this function.

If you do not want to keep track of the timer, you can stow the Archgun after summoning it quickly and then summon it again using the normal method. This cancels the hidden timer and prevents the key lock from occurring.

The function also has a `RepairArchGun` setting. When enabled, it additionally fixes the Archgun's reload behavior after the quick summon. When disabled, the Archgun is summoned slightly faster, but only one magazine may be available afterward. This mode can be useful for speedruns, for example, when a single magazine is sufficient.

> **Note:** Quick summoning relies on game bugs rather than Warframe's intended mechanics, so its behavior may depend on the current game version. In some patches, the bug stopped working for players who joined a mission as clients, then started working again after later updates. The developers may eventually fix the bug completely or change how it behaves.

**Key:** `SkipArchGunKey`

---
### Dialogue Skip

Speeds up missions by skipping lengthy dialogue between mission stages. When activated, the macro interrupts the current dialogue so the mission can proceed to the next stage sooner.

`DialogueSkipScale` - is the game's UI scale. It is used to correctly identify the position of the menu button that skips dialogue. Set it to match the UI scale selected in Warframe's settings.

**Key:** `DialogueSkipKey`

---
### Switching Macros

Allows you to switch to any other macro in the project's main folder while in-game.

Instead of closing the current macro, opening the project folder, and launching another file manually, press the assigned key and select the desired macro from the list that appears.

**Key:** `SwitchingMacrosKey`

---
### Eidolons Shield Calculator

While any project macro is running, you can open the **Eidolons Shield Calculator** from the system tray menu.

This is a utility for calculating Operator damage against Eidolons while taking different buffs and conditions into account.

It can be useful when configuring your loadout and checking how much damage the Operator will deal with different combinations of buffs.

---
---
# Diagnostics and Testing
---

This section contains tools for checking how AutoHotkey works on your PC. If macros behave inconsistently, some actions do not work as expected, or other issues occur, use these tests to check how the scripts perform on your system.

To display test results, `DebugGUI` must be enabled in `Settings.ahk`. Results will appear in the debug interface.

---
### InputTest

This test measures how quickly AutoHotkey simulates key presses in the game.

**How to run the test:**

1. Temporarily assign a key to `InputTestKey` in `Settings.ahk`.
2. Launch Warframe and press the assigned key.
3. Wait for the test to finish, then check the result in `Debug GUI`.

**How to interpret the result:**

- **Below `0.500`** — ideal.
- **From `0.500` to `0.800`** — normal (common on most systems).
- **From `0.800` to `1.000`** — acceptable.
- **Above `1.000`** — macros may become unreliable because key presses are not processed quickly enough. Such values are usually seen on very weak or old computers.

---
### PixelSearchTest

This test checks whether the speed of searching for on-screen objects with `PixelSearch` depends on Warframe's frame rate. This matters because when the game's FPS drops, searches may run less frequently, potentially affecting macro behavior.

**How to run the test:**

1. Temporarily assign a key to `PixelSearchTestKey` in `Settings.ahk`.
2. Set Warframe's FPS limit to **30 FPS**.
3. Run `PixelSearchTest` and wait for the test to finish.
4. Check the average scan time in `Debug GUI`.

**How to interpret the result:**

With the game limited to 30 FPS, a single frame takes approximately `33.33 ms`. For comparison, frame times at other FPS values are:

| FPS | Frame Time |
| ---: | ---: |
| 30 | 33.33 ms |
| 60 | 16.67 ms |
| 120 | 8.33 ms |
| 144 | 6.94 ms |
| 240 | 4.17 ms |

- **Poor result:** the average scan time is approximately `33.33 ms`. This suggests that `PixelSearch` speed is likely tied to the game's FPS. If the frame rate drops during a mission, search speed may also decrease.
- **Good result:** the average scan time is noticeably less than `33.33 ms`, even with the game limited to 30 FPS. This suggests that the search is likely running independently of Warframe's frame rate.

> Windows and graphics driver behavior can affect the result. In particular, on systems with NVIDIA graphics cards, the **MPO (Multiplane Overlay)** mechanism may affect image processing in Windows. Depending on your system configuration, `PixelSearch` may be tied to the game's FPS or may operate independently of it.

**The purpose of this test** is to check whether `PixelSearch` can search frequently enough regardless of Warframe's FPS.

---
---

**Language:** [Русский](Руководство-по-макросам) | English
