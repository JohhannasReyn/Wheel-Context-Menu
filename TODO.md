# To do

Ideas and known gaps that are not in the current release.

## Raised in review, still open

- Programs that are not per-monitor DPI aware: convert the hook's
  coordinates so clicks land correctly on scaled displays. Explorer is
  fine; this matters only for programs added from the Advanced tab.
- Saved orders: reuse an order when only a file name in a label differs
  ("Extract to ...", "Add to ..."), and clear out orders that are never used
  again. Today each rearranged menu adds a stored value that nothing
  removes.
- Owner-drawn items: draw them properly, instead of "Item N" in submenus and
  the standard menu at the top level, and show the icons such programs draw
  themselves.
- Submenus that haven't been read yet wait 150 ms of rest before they are
  read, since reading one runs the owner's code (WM_INITMENUPOPUP) and can
  stall on "Send to" and the like. Consider a setting, or following
  SPI_GETMENUSHOWDELAY for users who prefer the standard menu's timing.

## Later

- Last choice note: fade it out or hide it once it is old enough to be
  noise.
- Custom items: pass the right-clicked file or folder to the command.
- Stacked submenus: keep deep rings on screen.
- Expansion animations are made for the wheel. Give the list shapes their
  own (a slide in from the side) instead of the wheel's grow and fan.
- Naming a saved config: typed characters arrive as WM_CHAR without the
  wheel taking the focus, so an IME composition (Chinese, Japanese, Korean
  input) doesn't work there yet.
- Saved configs: export and import them as a file, to move them to another
  PC or share them. Twelve slots; Save is greyed when all are used.
