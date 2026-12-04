# Herdr Focus to Hover

![Herdr Focus to Hover: the pane under the pointer gets the keyboard](social.png)

Focus follows the mouse in the [Herdr](https://herdr.dev) desktop app. With a tab split into several panes, the pane under the pointer gets the keyboard: move the mouse to another pane and type, no click needed. It works like `follow_mouse` in Hyprland (and Omarchy), `focus_follows_mouse` in kitty and `pane_focus_follows_mouse` in WezTerm.

- **At once.** The pane gets the keyboard as soon as the pointer moves into it, like Hyprland. Give it a `delay` if you'd rather have the pointer rest for a moment first (see below).
- **Only real moves count.** Pick a pane with the keyboard and the focus stays there until you move the mouse again. A pane that grows under a still pointer (because another one closed) doesn't take the focus either.
- **Only when Herdr is the active window.** Hovering over Herdr while you're typing in another app changes nothing.
- **Clicks still work.** Clicking, selecting, scrolling and opening links in a terminal work as before.
- **The same header.** The mod is Herdr's own pane header with focus to hover added, so your panes look exactly as they did.

## Install

Needs Herdr 0.1.20 or newer. Clone this repository and link the mods into Herdr's home:

```sh
git clone https://github.com/jankeesvw/herdr-focus-to-hover.git ~/Documents/github.com/jankeesvw/herdr-focus-to-hover
ln -s ~/Documents/github.com/jankeesvw/herdr-focus-to-hover/mods/focus-to-hover ~/.config/herdr-app/mods/focus-to-hover
ln -s ~/Documents/github.com/jankeesvw/herdr-focus-to-hover/mods/sheet-pane-hover ~/.config/herdr-app/mods/sheet-pane-hover
cp ~/Documents/github.com/jankeesvw/herdr-focus-to-hover/layouts/main-hover.json ~/.config/herdr-app/layouts/
herdr-app do layout.switch --name main-hover
```

`main-hover` is Herdr's own `main` layout (0.1.20) with its `sheet-pane` header swapped for `sheet-pane-hover`: the same header with focus to hover added. `focus-to-hover` is the same for Herdr's older `pane` header, for layouts that still use it. `ctrl-shift-l` switches back to any other layout. Layout options (pane gaps and the like) are saved per layout, so set yours again on `main-hover`.

Herdr doesn't notice changes inside a symlinked mod folder, so after a `git pull` restart Herdr (or make the link again) to load the new version.

### Updating from an earlier version

`main-hover` now uses `sheet-pane-hover`, so after a `git pull` add its link (the second `ln -s` above) and copy the layout again; without the link, the panes lose their header and focus to hover stops.

### Your own layout

In a layout of your own, point the pane header of the tab block at `focus-to-hover` (or `sheet-pane-hover` for the look of Herdr's current `main`):

```json
{ "id": "main", "type": "block", "content": { "tab": "active",
  "pane": { "header": { "content": { "mod": "focus-to-hover" }, "height": 30, "position": "top", "reveal": "always" } } } }
```

The header can sit at the top or the bottom and can be revealed on hover; focus to hover works over the whole pane either way. For `sheet-pane-hover`, give the header `"program_background": true, "height": 32` as Herdr's `main` does, so it takes the program's colour. To have the pointer rest before the pane gets the keyboard, so sweeping across a pane on the way to somewhere else leaves the focus where it was, give it a `delay` in milliseconds: `"content": { "mod": "focus-to-hover", "props": { "delay": 150 } }`.

## How it works

A Herdr mod only hears the pointer over its own elements, and terminals are Herdr's, not a mod's ([herdrdev/herdr-app#415](https://github.com/herdrdev/herdr-app/issues/415)). A pane header is the one mod Herdr draws on every pane, so this header lays an invisible layer behind itself that reaches across the whole pane; the pane's frame clips it to the pane. The layer doesn't block anything, so the terminal underneath still gets every click and scroll, while the header hears the pointer enter and move. When the pointer moves in, it runs `pane.focus` for its pane. All of it is in `follow.js`, the same file in both mod folders (Herdr won't import from outside a mod's folder), which you can copy into a header mod of your own.

## Known limits

- It needs pane frames with a header, so it works in layouts whose tab block has a `pane.header` (Herdr's `main` does).
- A mod can't see whether a mouse button is held. Dragging a selection from one pane into another moves the focus to that pane.

## License

MIT (`LICENSE`). The headers are copies of the `pane` and `sheet-pane` mods, and `layouts/main-hover.json` of the `main` layout, that ship with [Herdr](https://herdr.dev); that code keeps Herdr's Apache License 2.0 (`LICENSE-APACHE`).
