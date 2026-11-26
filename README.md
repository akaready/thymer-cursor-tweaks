# Cursor Tweaks

Forge your text cursor. Cursor Tweaks replaces Thymer's caret with a canvas-rendered one you can shape, colour, animate and set on fire.

> **A port, with thanks.** Cursor Tweaks is a port of [**Cursor-Smith**](https://github.com/Sadsnake1/cursor-smith), created by [**SadSnake1**](https://github.com/Sadsnake1) and released under the MIT licence. The cursor engine — the spring physics, the particle systems, the frame governor, the lot — is their design and their work. This repository adapts it to Thymer's very different editor and settings surface. If you like it, go star [the original](https://github.com/Sadsnake1/cursor-smith) and [buy them a coffee](https://www.buymeacoffee.com/sadsnake1).

Open **Plugin: Cursor Tweaks** from the command palette — the only command the plugin registers. Everything applies live.

Plugins are made with 🤍 for the Thymer community. Free to use, fork, and hack on under the <a href="LICENSE" target="_blank" rel="noopener noreferrer">MIT licence</a>.

Plug-ins take effort, hours, and credits to build. If you find them helpful for you and your workflows, a star ⭐ on the repo, a <a href="https://buymeacoffee.com/akaready" target="_blank" rel="noopener noreferrer">coffee</a> ☕, and a link back to <a href="https://akaready.com" target="_blank" rel="noopener noreferrer">@akaready</a> 🔗 all go a long way. Optional of course, but always appreciated.

Enjoy! 🙏

<p align="left">
  <a href="https://buymeacoffee.com/akaready" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40" alt="Buy me a coffee">
  </a>
</p>

![Cursor Tweaks plugin UI](./cursor-tweaks.png)

&nbsp;

## 📦 Install

**Recommended:** In Thymer, open **Plugins → Add plugin → Install from URL**, paste `https://github.com/akaready/thymer-cursor-tweaks`, then **Load Plugin** → **Install**. Updates appear under **Plugins → Check for updates**.

**Plugins Manager:** Use the [Thymer Plugins Manager](https://github.com/ahpatel/thymer-plugins-manager) and install via [this repo's URL](https://github.com/akaready/thymer-cursor-tweaks) for automatic updates.

**Manual:** copy <a href="plugin.js" target="_blank" rel="noopener noreferrer"><code>plugin.js</code></a> and <a href="plugin.json" target="_blank" rel="noopener noreferrer"><code>plugin.json</code></a> from this repo into Thymer's plugin editor.

&nbsp;

## 🔁 Settings Sync ("This device" vs "All devices")

The settings panel header shows a scope pill. By default a device follows the shared, synced settings (`○ All devices`). The moment you change something, the change applies to **this device only** — the pill lights up (`● This device`) and two buttons appear: **↑ apply these settings to all devices** (one tap) and **↺ discard device changes** (tap twice) to go back to the synced settings. If your edits bring the device back to an exact match with the synced settings, the pill clears itself. Devices that haven't been touched follow pushes from other devices live.

## ✨ What It Does

- **Three cursor styles** — Box, Line (with optional I-beam serifs), and Underline (with adjustable bar thickness).
- **Smooth movement** — the cursor eases and glides between positions instead of jumping, with adjustable glide, catch-up speed, and an optional adaptive boost while typing fast.
- **Motion smear** — a four-corner spring drags the cursor's shape along its line of travel, optionally tapering to a comet-tail point.
- **Customisable blinking** — matches Thymer's own caret cadence by default, read live from Thymer's stylesheet rather than hardcoded, so the two feel like the same cursor. Turn matching off to set the speed and the on/off balance by hand. The cursor holds solid while you type and across every click — a caret caught mid-blink is the one thing that can't tell you where you just clicked. Breathing mode makes it shrink and swell instead of vanishing.
- **Colour** — separate colours for dark and light appearance, or a 2–4 stop gradient ramp (one per appearance). Adjustable thickness, opacity and glow.
- **After effects** — popping letters (with optional rainbow), a fading pixel trail, backspace disintegration, thunderstrike lightning on Enter, drifting or orbiting stardust, a Speed Demon heat ramp with fire sparks, an energy beam with an aurora variant, and a CRT phosphor trail.
- **Torch** — a spotlight that darkens everything but a pool of light around the cursor, following the caret or the pointer, optionally breathing in sync with the blink.
- **Presets** — six built-in looks to start from, save your own, and share any of them as a compact code.

## ⌨️ Use

The panel opens on a big on/off switch: turn it off and you get Thymer's own caret back. The panel stays fully editable while it's off, and everything you change applies the moment you switch it back on.

Below that is a preview box. Type in it to try any setting without touching your notes — it stays pinned to the top of the panel as you scroll, so you can watch a change land while you make it. Nothing typed there is saved.

Under **Troubleshooting** there is a **Diagnose caret** button. It records what the engine reads from the caret for five seconds and copies the result to your clipboard; attach that when reporting anything about cursor position.

### Presets

**Starting points** are the six built-in looks — Jell-O, Torch-Crt, mr.Blue, FairyDust, DarkMatter and old_Joe. They are read-only: **Load** one, tweak it, then save it under your own name. (They are rendered from the plugin rather than written into your settings, so a fresh device never gets a config write it didn't ask for.)

**Your presets** support Load, Edit, Copy and Delete. *Edit* loads a preset and pre-fills its name in the save field, so saving overwrites it.

**Sharing** — every preset has a **Copy** button that puts a share code on your clipboard. Send it to anyone; they paste it into the import field. A code carries only the settings that differ from the defaults, so a typical preset is around 90 characters and even one that changes every single option stays well under Discord's 2000-character message limit. Codes copied before 2.3.0 were the full snapshot and ran to ~2900 characters; they still import.

Imported codes are fully validated before they touch your settings, so a code from a stranger can only ever set look options. A code referring to a setting your version doesn't have — because it was made with a newer build — is refused outright rather than imported as a partial look.

A preset covers every look and effect setting, but only records the ones you actually changed — anything you left alone follows the plugin's default, and so will track it if that default is ever retuned in a later release. (The six built-ins have always worked this way.) A preset deliberately does **not** store the plugin's on/off state or the two caret-hiding options, so loading one can never leave you without a cursor.

&nbsp;

## ⚙️ How It Works in Thymer

Thymer paints its own caret as a real DOM element, `div.listview-caret-self`, and restamps `data-x` / `data-y` on it every time the caret moves. Cursor Tweaks reads that element's rect as its primary source — it is exact, correct on blank rows, and maintained by Thymer itself — then hides it with `opacity: 0` (never `display: none`, which would zero the rect we depend on) and draws a replacement on a `position: fixed` canvas clipped to the focused panel's scroller.

Everywhere outside the editor — the command palette, search boxes, rename fields, plugin panels — it falls back to a pure-DOM path built on `document.activeElement`, `window.getSelection()` and Range rects, with an offscreen mirror for `<input>` and `<textarea>`. That is what makes the cursor app-wide, and it matters more here than it did upstream: the native caret is hidden globally, so a surface this path missed would have no caret at all.

Because of that, the tick loop carries a watchdog. If the engine throws on five consecutive frames it stops itself, removes the caret-hiding CSS so Thymer's own caret comes back, and tells you. `onUnload` drops those classes in a `finally` for the same reason.

### Performance

The renderer is governed. It shifts between four gears — full rate while something is genuinely moving, ~30fps for blink fades and stardust, ~30fps for the energy shimmer alone, and a 100ms heartbeat otherwise — and skips the clear-and-redraw entirely when the painted picture would be identical to the last one. Clears are tracked to the exact region the previous frame touched rather than the whole viewport. On a settled editor it costs essentially nothing.

## 🚫 Not Ported

Two upstream features do not exist here:

- **Vim mode** (per-mode cursors and the status-bar indicator) — it hangs entirely off a host-provided Vim adapter, and Thymer has no Vim mode.
- **Bracket tether** — it needs a text-document model that Thymer's plugin SDK does not expose.

Multi-cursor secondary carets are also absent: there is no API for them.

&nbsp;

## 📊 Anonymous Usage Counter

This plugin pings a <a href="https://www.goatcounter.com/" target="_blank" rel="noopener noreferrer">privacy-respecting counter</a> on first install and once per day of active use. It exists so I can see which plugins are worth continuing to invest in — both "did anyone install it" and "is anyone still using it after a week." Combined with the coffee donations, this is what tells me whether to keep building. It tracks the plugin slug only, no other telemetry or user data, and you can see exactly what I see on the <a href="https://thymer-plugins.goatcounter.com" target="_blank" rel="noopener noreferrer">public dashboard</a>.

**Opt out:** Do Not Track, or `localStorage.setItem('tps-telemetry-opt-out','1')` in the console.

## ⚖️ Licence

MIT, same as the original. See [LICENSE](LICENSE) — it carries SadSnake1's copyright alongside the port's.
