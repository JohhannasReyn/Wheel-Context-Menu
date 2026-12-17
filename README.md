# Wheel Context Menu

A [Windhawk](https://windhawk.net/) mod that shows classic Windows context
menus as a half wheel around the cursor. The item on the centre line, or the
one under the cursor, is highlighted, and items fade out toward the top and
bottom of the arc.

The wheel can be spun, scrolled, typed into and rearranged, and it remembers
what you chose last.

![Wheel Context Menu in use](images/demo.gif)

## Install

**From Windhawk** (once the mod is in the catalog): search for
"Wheel Context Menu" and install it.

**From source:**

1. Open Windhawk and choose **Create a New Mod**.
2. Replace the template with the contents of
   [`wheel-context-menu.wh.cpp`](wheel-context-menu.wh.cpp).
3. Compile, then enable the mod.

It needs Windows 10 or 11 and targets `explorer.exe` by default.

## Using it

### Mouse

| Action | Result |
|---|---|
| Scroll inside the wheel | Step one item |
| Move above or below the centre band | With "Tilt to spin" turned on, spins the wheel; further out is faster |
| Scroll outside the wheel | Dismiss |
| Click a label | Choose it |
| Click on empty space inside the wheel | Go back out of a submenu, or close the menu at the top level (can be set to choose the highlighted item, do nothing, or close the menu) |
| Click outside the wheel | Dismiss |
| Press and pull a label | Rearrange; the order is remembered for that menu |
| Right-click inside the wheel | Open the standard menu |
| Highlight an entry with a submenu (scroll to it or point at it) | With "Expand submenus on hover" turned on, its submenu opens at once and closes as the highlight moves on. Scrolling stays on the menu you are in; move the cursor out towards the submenu, or into it, to work in it, and back over the parent to return |

### Keyboard

| Key | Result |
|---|---|
| Type a name | Jump to the matching item |
| Up / Down | Previous / next item (wraps round) |
| Left / Right | Top / bottom of the list |
| Enter | Choose |
| Backspace | Edit what you typed, or go back out of a submenu |
| Esc | Close |

### Submenus

Submenus can be shown three ways:

- **Replace the wheel** swaps the wheel's contents for the submenu.
- **Stack outward** adds each submenu as a new ring outside its parent.
- **Alternate** takes turns between an inner and an outer ring, so the wheel
  never grows past two rings.

## Settings

Everything can be set on the mod's Settings tab in Windhawk. Most of it can
also be changed on the spot from **Menu options**, the last entry in the
menu. A choice made there holds until you change that same setting in Windhawk,
which then takes over again.

Menu options also ends with **Manage configs**: save the current choices
as a config, load one, rename one, or delete one. Saving asks for a name:
type it and press Enter (Esc keeps "Profile 1", "Profile 2" and so on), and
**Rename config** changes it later. Load also offers **Restore defaults**
(the mod's shipped settings) and **Use Windhawk settings** (drops every
choice made in the menu). Loading, restoring and deleting ask "Are you
sure?" first, opening on No. Config names must differ from each other.

The same actions are on the mod's Settings tab under **Saved configs**: pick
an action, a slot (1 to 12) and, for Save or Rename, a name, then save the
settings. The action runs once, when the next menu opens. That page can't
list the slots, so check their names in the menu under Manage configs.

| Setting | What it does |
|---|---|
| Shape | The wheel, a regular list in a box, or a sliding list (the wheel straightened into a column). All three keep every feature |
| Opens toward | Side the arc opens on; it flips by itself at a screen edge |
| Opens on | Item highlighted on open: first, last choice, or Paste after Cut/Copy |
| Recent choices on top | Moves your last few choices to the top |
| Submenus | Replace, stack outward, or alternate |
| Expand submenus on hover | The highlighted entry's submenu opens at once; on by default. Keeps the parent menu on show (Stack outward or Alternate; not Replace), so the menu under the cursor never moves |
| Submenu expansion time | How long the opening animation runs (50 to 450 ms from Menu options; any value in Windhawk) |
| Submenu expansion animation | Fade in, grow out from the parent, fan out from the entry, or none |
| Click on empty space | What a click inside the wheel but off any label does: choose the highlighted item, nothing, close, or go back |
| Show the last choice | A greyed, non-selectable note of what you last chose from a wheel and how long ago: off, top of the list, bottom of the list, or centre of the wheel |
| Theme | Dark, light, or match Windows |
| Use the Windows accent color | Colors the outline and highlight with your accent |
| Tilt to spin, speed, response, dead band | Whether and how mouse movement spins the wheel (off by default) |
| Item spacing | Degrees between items in the wheel; row height in the list shapes |
| Text size | Size of the menu text; the rest of the menu scales with it |
| Show menu icons | Shows the icons the menu's own items carry |
| Wrap long lists | Let long lists wrap round instead of stopping at the ends |
| Fade out after | Seconds of no input before the wheel fades away |
| Label and edge opacity | How solid the labels are at the centre and toward the ends |
| Text, label and highlight color | Hex colors that override the theme |
| Hidden items | Menu items to leave out, by name, with `*` wildcards |
| Custom items | Extra entries that open a program, document or URL |
| Copy / Paste item names, Never highlight on open | Names used for the Paste-after-Copy behavior and for items that are never pre-highlighted (Delete by default) |
| Saved configs, Config slot, Config name | Save, load, rename or delete a saved config from this page; runs once when the next menu opens |

The copy, paste and delete names default to English. Change them if Windows
is set to another language.

## Windows 11

Explorer's modern context menu is not a classic menu, so the wheel only
appears where the classic one would: after "Show more options", with
Shift + right-click, or everywhere once the classic menu is restored.

Two ways to restore it:

- The **Classic context menu on Windows 11** mod from the Windhawk catalog.
  It works without registry changes and is the recommended route.
- The registry tweak. Since the November 2026 update for 25H2 two keys are
  needed, both with an empty default value, then restart Explorer:

  ```
  HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32
  HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}\InprocServer32
  ```

  Windows updates have undone this tweak before and may again. If the
  modern menu comes back, check both keys. With logging turned on (the
  mod's Advanced tab), the mod notes at startup when it finds only one of
  the keys, or neither.

## Other programs

Only `explorer.exe` is targeted by default. Any program that shows classic
menus through `TrackPopupMenu` can be added from the mod's Advanced tab in
Windhawk. Programs that draw their own menus, such as browsers, Office and
most Electron apps, are not affected. A program that is not per-monitor DPI
aware may misjudge clicks on a scaled display.

## Other context menu mods

Mods that replace the same menus, such as Custom Cached Context Menu, hook
the same functions. With two of them enabled, whichever hook runs first
takes the menu, so use one at a time.

## Known limits

- Icons that a program draws itself (owner-drawn) are not shown.
- A menu whose top level has owner-drawn items with no readable text is
  shown as the standard menu instead. Inside a submenu such items show as
  "Item N".
- Custom items cannot see which file was right-clicked.
- Stacked submenus can run past the screen edge when a menu is deep.

## How it works

The mod hooks `TrackPopupMenu` and `TrackPopupMenuEx`. When a program asks
for a popup menu, the mod reads the items from the menu handle, shows the
wheel in a layered window drawn with Direct2D, and runs it on the calling
thread until you choose or dismiss. Keys come from that thread's own message
queue, as they do for a real menu. Mouse input comes from a low-level hook
that lives on a small thread of its own, so a slow menu handler never holds
up the mouse. The chosen command is then handed back
exactly as the real menu would have returned it. Submenus are read only when
you enter them, after their owner has been told they are about to open, so
lazily filled menus such as "Open with" work.
