---
name: mnemosyne-desktop
description: Drive the Mnemosyne OS desktop board, windows, desktops, and interactive apps (God's Eye View, Atlas, Molecule, Vitrine Studio, MnemoClio, MnemoCRM, and more) through os_find and os_run. Use whenever the user asks to open, close, arrange, zoom, rotate, compose a desktop, or control an app inside Mnemosyne OS.
license: MIT
---

# Driving Mnemosyne OS and Apps (`os_find` and `os_run`)

Use `os_find` and `os_run` from the `mnemosyne-actions` MCP server to control
the Mnemosyne OS desktop board and installed apps while the user watches.

Never simulate mouse clicks or bypass the host permission gate. Never run
credit-spending actions (`id$` or `effect: spend`) unless the user explicitly
asked for that result.

## Setup (if `os_find` or `os_run` are missing)

The actions server ships inside the Mnemosyne OS desktop application. If
`os_find` and `os_run` are not loaded in your session, **do not install or
configure anything yourself**:

1. Ask the user to open **Mnemosyne OS**.
2. Have them open **Settings › Agents › Connect my coding agent** and click
   **Antigravity**.
3. Restart the session so the new MCP entries take effect.

On first use, Mnemosyne OS shows an authorization dialog inside the app so the
user can approve the action catalog.

## Core Calls

1. **Discover actions first:** Call `os_find` with the user's request in plain
   words, or call `os_run` with `{ "action": "cartridge.actions", "args": {} }`
   to list installed apps and their action IDs. Pass `cartridgeId` to inspect
   one app's exact parameter schemas.
2. **Chain steps in one call (`cartridge.steps`):** Run 1 to 10 actions on one
   app in a single turn to avoid multi-turn latency:

```json
{
  "action": "cartridge.steps",
  "args": {
    "cartridgeId": "God's Eye View",
    "steps": [
      { "action": "setLayers", "args": { "layerId": "flights", "enabled": true } },
      { "action": "setLayers", "args": { "layerId": "cctv", "enabled": true } },
      { "action": "flyTo", "args": { "locationId": "nyc" } },
      { "action": "controlCctv", "args": { "action": "nearest" } },
      { "action": "status", "args": {} }
    ]
  }
}
```

3. **Run a single action (`cartridge.run`):**

```json
{
  "action": "cartridge.run",
  "args": {
    "cartridgeId": "Atlas",
    "action": "focus",
    "args": { "structure": "heart" }
  }
}
```

Calling an action on a closed app opens its window automatically and waits for
it to become ready.

## Board and Built-In Surfaces

- **Board (`@mnemosyne/board`)**:
  - Read: `windows`, `desktops`, `decor`
  - Windows: `openWindow { id }`, `closeWindow { id }`, `focusWindow { id }`,
    `setWindowMode { id, mode: "fullscreen" | "normal" }`, `arrange`, `fitAll`
  - Desktops: `switchDesktop { desktop }`, `createDesktop { name }`,
    `renameDesktop { desktop, name }`
  - Decor: `addLink { url, label? }`, `addImage { path, kind: "photo" | "sticker" }`,
    `addClock { timezone }`, `removeDecor { id }`
- **Flagship Apps** (use the exact ID returned by `cartridge.actions`, or the
  unique display name):
  - **`God's Eye View`** (`@mnemosyne-plugins/mnemo-gods-eye-view`): `status`,
    `flyTo`, `setLayers` (`flights`, `military`, `cctv`, `satellites`,
    `ais-live-vessels`, `earthquakes`, `weather-radar`, `wind`, `radio`),
    `setOptics` (`normal`, `retro`, `surveillance`, `thermal`, `noir`, `anime`,
    `snow`), `controlCctv`, `controlCockpit`, `trackEntity`, `controlRadio`.
  - **`Atlas`** (`@mnemosyne-plugins/mnemo-atlas`): `structures`, `focus`,
    `explode`, `rotate`, `isolate`, `showSystems`, `showPlace`, `startTour`,
    `heartbeat`, `resetView`, `screen`.
  - **`Molecule`** (`@mnemosyne-plugins/mnemo-molecule`): `status`, `find`,
    `show`, `setStyle`, `spin`.
  - **`Vitrine Studio`** (`@mnemosyne-plugins/artisan-studio`): `pieces`,
    `scenes`, `createScene`, `newScene`, `makeScene` (spends credits),
    `cutoutPieces`, `setMotion`, `showTab`, `showScene`, `previewSite`.
  - Other installed apps (`MnemoClio`, `MnemoCRM`, etc.): inspect live schemas
    via `cartridge.actions { cartridgeId }`.

## Operational Recipes and Refusal Rules

1. **Atlas ordering rule:** Always run `focus` -> `explode` -> `rotate` **last**.
   Changing the view or exploding stops active rotation, and `rotate` is
   refused when `explode` is `40%` or higher (use `15%` as a clean default for
   small structures unless the user asks otherwise). Paired organs like `eye`
   return `AMBIGUOUS`; select `left eye` or `right eye` and inform the user.
2. **Verify before reporting done:** Call a read action (`screen`, `status`,
   `windows`, `scenes`) after mutating state rather than assuming visual state
   from an `ok` acknowledgment alone.
3. **Long-running jobs (`started` / `BUSY`) and `TIMEOUT`:** Never re-launch an
   in-flight job or repeat a timed-out call before reading current state first.
4. **Reopening rebuilt windows:** Wait for `closeWindow` to resolve before
   calling `openWindow`, then re-apply `focus` if needed.
5. **Respect desktop and decor limits:** If `createDesktop` returns
   `DESKTOP_LIMIT` or decor returns `DECOR_FULL`, stop and tell the user rather
   than chaining `openWindow` onto their active desktop or deleting anything.
6. **Stop on first refusal:** On `NOT_OPEN`, `NO_ACTION`, `BAD_ARGS`,
   `STEP_REFUSED`, `NO_*`, `LOCKED`, `LICENSE_*`, `QUOTA_REACHED`,
   `QUIZ_RUNNING`, or `TIMEOUT`, stop chaining calls immediately and report the
   exact refusal code and message. Agents never accept licenses
   (`acceptLicensePack` only opens the prompt for the user).
7. **`AMBIGUOUS` is not a stop:** the refusal lists the candidates. Pick one,
   call again, and tell the user which one you picked.
