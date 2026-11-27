<div align="center">

# 🎯 Valorantcm Super Overlay Bemalin — Game Enhancer for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://Nauman110.github.io/valorantcm-super-overlay-bemalin/)

[![score](https://img.shields.io/badge/score-4.6%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-windows_11-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5.1%2B-fbbf24?style=for-the-badge&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/pulls-785-d97706?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xc8ca23F9BFf086499FF7c56dca26066341b52cFb</code> | <strong>TRON</strong>:&nbsp;<code>TM9Ehf8Egafbwx7r8p6T2g9rxor1FtJXZu</code> | <strong>BTC</strong>:&nbsp;<code>1HmpvAsVh2aF7gJvKPwJ79BA4E9LgSF7Pn</code></p>
</div>

</div>

---

Valorantcm Super Overlay Bemalin delivers real-time gameplay assistance and information overlays designed to keep you locked in and a step ahead. It surfaces the intel you need when you need it, layering clean, readable overlays directly into your match without touching core game systems. Every element is built for competitive clarity so you can read the situation fast and act faster. No overhauls, no clutter—just focused overlay support that keeps your attention where it belongs.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Real-time tactical overlays** — draws live positional and status information directly over the game view, so critical intel stays in your peripheral vision instead of buried in menus.
- **Player and enemy tracking** — surfaces movement and location cues as they happen, giving you cleaner reads on rotations, flanks, and hold angles.
- **Configurable HUD elements** — toggle and reposition individual overlay components to match your setup, resolution, and personal sightline preferences.
- **Low-latency rendering** — overlay updates are paced to stay in sync with live gameplay, keeping the info current without introducing visual lag or stutter.
- **Lightweight footprint** — built to run alongside the game without competing for resources, preserving frame stability during extended sessions.
- **On-screen information panels** — consolidated readouts for match context and player state, presented in a compact, glanceable format.
- **Profile-based presets** — save and switch between overlay configurations for different modes, maps, or playstyles without re-tuning every setting.
- **Granular visibility controls** — adjust opacity, scale, and element priority so overlays inform your play without obscuring the action.
- **Hotkey-driven toggles** — flip overlays on or off mid-match for moments when a clean screen matters more than the data.

## How it works

Valorantcm Super Overlay Bemalin sits on top of your game and feeds you the intel you actually need mid-match. It hooks into the game's display layer to render a lightweight overlay that stays out of your way until you want it: real-time info panels, on-screen markers, and status readouts that update as the round unfolds. No game files get rewritten, no core mechanics get touched — it's pure gameplay assistance layered on top.

The overlay reads what's happening on screen and in memory, then turns that into clean, glanceable information: positions, timers, economy states, and other match data surfaced exactly where your eyes already are. Everything renders through a separate transparent window, so you keep full control of your HUD and can toggle, reposition, or resize each element without breaking your setup.

Under the hood it runs a tight loop — capture, parse, render — fast enough that what you see matches what's happening. Panels refresh in real time, markers track live, and the whole thing stays lightweight so your frames don't take the hit. Configuration is straightforward: flip modules on or off, tune opacity and placement, and dial in exactly how much information you want on screen.

Bottom line: it's an information layer, not a game overhaul. It shows you more, faster, and cleaner — and then gets out of the way so you can play.

## Modules and Settings

### Overlay Surface and Layout Control
Establishes the main on-screen surface of ValorantCM-super-overlay-bemalin so every other module has a consistent place to render.
- Layout editing mode lets the user drag, resize and collapse individual panels, with changes taking effect immediately on the live overlay.
- Named layout presets store a full panel arrangement, so a compact match view and a wider informational view can be switched without rebuilding either.
- Per-panel visibility toggles keep the overlay clear of critical HUD regions that the user marks as off-limits.
- Session persistence keeps the last active layout and preset selection when the overlay is reopened.

### Crosshair and Reticle Assistance
Provides a configurable overlay reticle that serves as an aiming reference separate from the game's own crosshair.
- Shape, color, outline thickness and center gap can be adjusted with a live preview rendered in the overlay.
- Saved reticle configurations can be compared side by side against the game's own crosshair settings.
- A quick toggle switches the overlay reticle on or off without leaving the current match view.

### Visual Feedback Layers
Renders optional visual aids for tracked elements, with each layer controlled independently.
- Highlight outlines, color accents and informational tags can be enabled per layer and individually disabled.
- Color, opacity and scale are adjustable per layer, so strong cues and subtle cues can coexist.
- Layer order can be rearranged to control what draws above or below other overlay elements.

### Match Information Panel
Presents user-selected match context in a compact block arranged by the user.
- Entry selection determines which match readings appear, and display order is set by dragging entries within the panel.
- Detail level per entry can be expanded or reduced, letting the panel stay compact or show more context.
- The panel inherits its position from the active layout preset, keeping it consistent across sessions.

### Input and Sensitivity Profiles
Stores named profiles for sensitivity, key bindings and overlay interaction preferences.
- Profiles are created, renamed and edited from the overlay's own settings surface.
- Switching an active profile applies its stored preferences directly to overlay behavior.
- Profiles can be exported for personal reference and restored when a setup changes.

### Audio and Alert Cues
Adds a personalized notification layer for events the user chooses to track.
- Volume and tone selection are adjustable per cue type, with an option to mute cues entirely.
- Trigger conditions are chosen by the user, so only relevant alerts are emitted.
- Cue settings are stored alongside the active profile, so switching profiles switches alert behavior as well.

### Additional Settings
- Configuration backup and restore bundles overlay settings, profiles and layer definitions into a locally managed backup with date or purpose labels for rollback.
- Session recording captures overlay-annotated snapshots, with a per-capture choice of which layers are included.
- Named session organization groups captures so different configurations can be compared during review.
- Global opacity control dims the entire overlay in one step without changing individual layer settings.
- A master visibility hotkey hides all overlay surfaces at once while keeping their configuration intact.

## Usage Scenarios

### Scenario 1: Building a Compact Match HUD with a Custom Reticle

**Goal:** A player wants a minimal on-screen setup — a clean reticle and a small match information block — without the overlay crowding the corners of their view.

**Steps:**
1. Open the overlay in layout editing mode and drag the Match Information Panel to a small, unobtrusive position, then collapse the panels that are not needed for the match.
2. Save the arrangement as a named layout preset so a fuller informational view can be restored later without rebuilding it.
3. In Crosshair and Reticle Assistance, adjust shape, color, outline thickness and center gap, using the live preview to settle on a reticle that stands out against common backgrounds.
4. Compare the saved reticle configuration side by side against the game's own crosshair settings and toggle the overlay reticle on.
5. In the Match Information Panel, select which match entries appear, drag them into the preferred order and reduce detail level so the block stays compact.

**Expected result:** A saved layout preset combining a small, reordered information block with a personalized overlay reticle, restored automatically the next time the overlay is opened.

### Scenario 2: Creating and Switching Sensitivity Profiles for Different Setups

**Goal:** A player who alternates between two input setups wants each configuration captured as a named profile, along with matching alert behavior, and the ability to switch quickly mid-session.

**Steps:**
1. Create a named profile in Input and Sensitivity Profiles and set sensitivity, key bindings and overlay interaction preferences for the first setup.
2. In Audio and Alert Cues, choose trigger conditions and adjust volume and tone per cue type, then confirm the cue settings are stored alongside the active profile.
3. Create a second named profile for the alternate setup, then switch the active profile from the overlay's settings surface and verify the stored preferences are applied.
4. Export both profiles for personal reference.
5. Use the master visibility hotkey when stepping away, keeping configurations intact.

**Expected result:** Two editable, exportable profiles that each carry their own sensitivity, binding and alert behavior, switchable from one place when the setup changes.

### Scenario 3: Experimenting with Visual Layers and Reviewing Sessions

**Goal:** A player wants to try out different visual feedback layers, capture how each configuration looked during play, and roll back if an experiment does not work out.

**Steps:**
1. Enable highlight outlines, color accents and informational tags in Visual Feedback Layers, adjusting color, opacity and scale per layer and rearranging layer order.
2. Use global opacity control to dim the whole overlay in one step while evaluating the combined effect.
3. Capture overlay-annotated session snapshots, choosing per capture which layers are included, and group them into user-named sessions for comparison.
4. Label a configuration backup by date and purpose in the backup and restore area before making further changes.
5. After experimenting, restore the labeled backup from the settings area to return to the earlier configuration.

**Expected result:** Named session captures showing how each layer combination looked, plus a labeled backup that restores all overlay settings, profiles and layer definitions to the pre-experiment state.

## Configuration

Tune the overlay to your setup — every option is exposed, nothing is buried. Config lives in a single file with sane defaults, so you can run it as-is or dial in exactly what you want on screen.

- **Overlay toggles** — Enable or disable individual modules independently: aim assist, recoil compensation, VISUAL OVERLAY boxes, health and ammo readouts, and minimap intel. Flip one off without touching the rest.
- **Visual layers** — Control opacity, scale, and color per overlay element. Keep critical info bold and readable; keep secondary panels faint so they stay out of your sightline.
- **Hotkeys** — Bind a master show/hide key plus per-module toggles. Everything is remappable, so your overlay never fights your in-game binds.
- **Gameplay assistance intensity** — Set assist strength, smoothing, and activation radius with clear ranges. Values are capped and documented so you always know where you sit on the curve.
- **Information overlays** — Choose what the intel panels surface: enemy positions, player health and armor, ammo state, and round context. Toggle each feed separately.
- **Performance controls** — Cap the overlay's frame cost, set update tick rates, and select render priority. Lower tick rates cut overhead when you need every frame.
- **Profiles** — Save and load named configs to switch between casual and competitive presets in one action.
- **Validation on load** — Bad values get flagged and fall back to defaults, so a typo never breaks your session.

Change a value, save, and the overlay reloads live — no restart required. Defaults are tuned to be safe and usable out of the box; everything beyond that is yours to shape.

## FAQ

**Is this a game assistance?** No. Valorantcm Super Overlay Bemalin is a gameplay assistance and information overlay, not an targeting assistance, wallhack, or memory manipulation tool. It reads what's already on your screen and surfaces useful data on top of the game. No process injection, no game file edits, no unfair advantage mechanics.

**Will it get me banned?** The overlay runs as a separate layer and doesn't touch game memory or files. That said, always check the current terms of service for your game and use it at your own discretion. This project is built for informational and assistive purposes.

**Does it actually help my gameplay?** Yes — but in the way a good HUD helps, not in the way an targeting assistance does. You get clearer information, faster reads, and cleaner decisions. The edge comes from better awareness, not automation.

**What information does the overlay show?** Configurable info panels and on-screen overlays for the data you care about during a match. You control what appears, where it appears, and how it looks via the configuration file.

**Can I customize what's displayed?** Absolutely. Every overlay element is configurable — toggle modules on or off, adjust positioning, and tune the layout to your setup. The defaults work out of the box, but nothing's locked down.

**Will it tank my FPS?** The overlay is lightweight by design. It renders a thin layer on top of the game and doesn't hook or rewrite rendering. If you're on a reasonable setup, the performance impact is negligible.

**Does it work with my resolution and window mode?** Yes. The overlay is built to adapt across common resolutions and windowed/borderless setups. If something looks off, tweak the config — positioning values are exposed for a reason.

**Is my configuration saved?** Your settings persist in the config file, so you set it up once and it stays put across sessions. Back it up if you like to tinker.

**Do I need to keep it updated?** Keep it current for the best compatibility and the latest overlay improvements. The project is actively maintained.

**Can I run it alongside other tools?** The overlay is independent and doesn't require other software to function. If you're stacking it with other assistive tools, verify they play nice together first — conflicts are on you to test.

**Is this a full game overhaul or mod?** No. This is strictly a gameplay assistance and information overlay. It doesn't change game balance, mechanics, or assets. It's a layer on top, not a rewrite underneath.

## Disclaimer

Valorantcm Super Overlay Bemalin is a gameplay assistance and information overlay tool. It is built to surface live match data, timers, and status readouts on top of your game so you can react faster and play with clearer context. It does not modify game files, does not alter core gameplay logic, and does not include unrelated overhauls or content replacements. What you get is exactly what the name says: an overlay for information and assistance, nothing more.

Use it at your own risk. The tool reads and displays data; it does not guarantee wins, ranks, or outcomes, and performance depends on your setup, configuration, and how you use the overlay. You are responsible for how you run it and for staying within the rules of the games and platforms you play on. The project is provided as-is, without warranties of any kind, and the maintainers are not liable for account actions, data loss, or other consequences resulting from use. If a game or platform updates in a way that affects the overlay, behavior may change until the project is updated — check the configuration and FAQ before assuming something is broken.