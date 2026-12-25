# Move Raid Manager Changelog

## Unreleased

- Fixed: the move-mode drag overlay now updates immediately if the raid manager shows or hides outside a group roster change, and always spans the full panel height instead of shrinking to the toggle button's height.

## v2.3.8

- Fixed: hiding the raid manager while dragging it now cleanly ends the drag instead of leaving it active.
- Fixed: `/moverm reset` now stops any active configuration-window drag before re-centering.
- Fixed: out-of-range saved coordinates or window positions can no longer persist across sessions.

## v2.3.7

- Fixed: dragging the raid manager or its configuration window when the UI scale or frame size is temporarily unreadable can no longer send it off screen or outside the allowed coordinate range.
- Fixed: clicking out of the Y box mid-edit now restores the saved coordinate instead of leaving unapplied text behind, and closing the configuration window releases keyboard focus from the Y box.

## v2.3.6

- Updated for World of Warcraft: Midnight (12.1.7).

## v2.3.5
- Fixed: the yellow move-mode preview now matches the real party-leader panel height (it was 1 px too tall on Midnight, and 20 px too tall on the classic versions). Raid leader and assist layouts are taller than that preview, so park those with a manual margin.
- Fixed: Forever now previews its own party-leader panel height (319 px, because that client hides its difficulty row) instead of Midnight's 359 px, so the yellow preview no longer overshoots by 40 px. Midnight keeps 359 px and the classic versions 175 px.
- Fixed: a saved setting containing a NaN or infinite value (the manager's position, the window's position, or the Hide/Strata pick) now heals to the default instead of leaving the manager, the window or its pickers unusable.

## v2.3.4
- The manager (in move mode) and the configuration window now move the moment you press the mouse button, with no dead zone before they start following the cursor. The expand/collapse strip still needs a short drag first, so a plain click on it keeps working.

## v2.3.3
- Fixed: on every version except Midnight and Forever, the `always` Hide setting now also hides the expanded panel's buttons, not just its background.
- Pressing Escape in the Y box now cancels the edit and shows the saved value again.
- Expanding and collapsing the manager at its saved spot no longer touches the game's own placement at all.

## v2.3.2
- The manager now works in World of Warcraft: Midnight (12.1.5). Nothing changes in game.

## v2.3.1
- Fixed: the Forever version installs correctly again. Nothing changes in game.

## v2.3.0
- The "hide when collapsed" checkbox is now a Hide picker: `never` keeps the manager fully visible (the default), `when cursor away` fades it out while it is collapsed and the cursor is elsewhere (hovering brings it back), `always` hides it at all times, even on hover. Your existing fade choice carries over automatically.
- The strata picker now shows digits 2–9, lowest to highest, so every entry fits the dropdown.
- Each row has a little info icon beside it — hover it for a tooltip explaining that row.
- The window now sizes its dropdowns from their entries and centers every row, so all the controls line up.
- Move mode works outside groups now (the drag surface no longer depends on the hidden toggle strip), and a yellow box below the green one previews the taller leader/assist version — a fixed preview derived from Blizzard's own panel layout, shown immediately even solo on a fresh install, draggable like the rest.
- The download is now organized by game family (Classic, Mainline and Forever) instead of by expansion — nothing changes in game.

## v2.2.0
- The manager now works in World of Warcraft: Forever (beta).

## v2.1.0
- Everything now works while fighting: moving the manager, typing coordinates, toggling autohide, changing strata and moving the config window all apply instantly mid-combat and in Mythic+ / rated PvP, with no errors.
- Fixed: hovering the collapsed expand button reveals the manager again (only the window body woke it before).
- Fixed: the autohide now kicks in right after a UI reload mid-fight, like it always used to.

## v2.0.0
- Unified all game versions into a single addon with per-version layout matching.
- New: `/moverm` now opens a configuration window with a Y-coordinate box, a "hide when collapsed" checkbox and a strata picker. `/moverm reset` restores every setting to the game's defaults, including the config window's own position (the window stays open, move mode stays on); any other input opens the window.
- New: a "move manager" button in the config window turns on move mode — drag the manager itself up and down, with a green box marking its exact spot. The expand/collapse toggle stays clickable while moving, and dragging from the toggle itself moves too. The box follows expand/collapse and roster rebuilds.
- Changed: out of the box the raid manager now keeps the game's own strata; previously every login forced it to the LOW strata even if you never touched the setting. The strata picker simply starts on the game's own value.
- Fixed: changing the strata no longer affects the raid frames when they are anchored to the raid manager; the strata now moves only the raid manager itself.
- Fixed: the custom position no longer uses an override of the game's own placement calls, so expanding and collapsing the raid manager in combat can't get it stuck.
- Combat-safe updates: configuration changes made while fighting (or in Mythic+ / rated PvP) no longer risk errors — they are remembered quietly and applied when the fight ends. The raid manager also keeps working after a UI reload mid-fight.
- Fixed: after `/moverm reset` the Y box could show `0.0000` instead of the game's `-140`.
- The custom vertical position now survives expanding and collapsing the raid manager more robustly, on every version of the game.
- The collapsed toggle arrows now use the same show/hide calls the game itself uses.
- Existing settings carry over automatically: your saved position, fade and strata choices keep working exactly as before.
