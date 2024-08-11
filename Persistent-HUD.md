Owned Character & NPC actors can be set as persistent, the HUD isn't linked to any specific token and remains on screen at all time. A persistent actor can be automatically or manually set/unset.

When the actor is unset (automatically or manually) it will try to revert to the user's assigned actor, because of that and the `Auto-Set Actor` setting, you can tune the module to accommodate a behaviour of your liking.

i.e. `Auto-Set Actor` set to `On Token Selection` and not manually setting the persistent actor as a player will always show the players' assigned actor (main character) until one of the companions is selected, at that time, the companion will be set as the persistent actor until unselected.

![](./images/persistent-hud/highlighted.webp)

Refer to [Token HUD](https://github.com/reonZ/pf2e-hud/wiki/Token-HUD) for the highlighted sections on the image above.

![](./images/persistent-hud/menus.webp)

![](./images/persistent-hud/extra-menus.webp)

# Shortcuts

![](./images/persistent-hud/shortcuts.webp)

The persistent HUD allows you to create convenient custom shortcuts to access actor functionalities swiftly. You can drag & drop roll-option toggles, elemental blasts, strikes, actions, stances, consumables and spells from the sidebars directly onto a slot to automatically create a shortcut, what the shortcut does depends on the type dropped.

## Strikes & Blasts

![](./images/persistent-hud/strikes-and-blasts.webp)

Strikes and elemental blasts occupy an entire slot. You can toggle between variants. You can toggle between attack and damage buttons. You can also open the attack popup from the system by clicking on the vertical ellipsis.

To have the shortcut display the variant of a strike/blast (e.g. thrown attack of a dagger) by default, simply hold `Ctrl` while creating the shortcut.

## Consumables

![](./images/persistent-hud/consumables.webp)

Consumable shortcuts will normally dissapear whenever the consumable is no longer in the actor's inventory, you can however create a favorite consumable shortcut (indicated by the star top left corner of the shortcut).

Favorite consumable shortcuts remain in the shortcut slots even if the item no longer exists. Whenever a new consumable matching the shortcut is added back to the actor's inventory, it will be tracked in that shortcut. This is particularly useful for actors that create temporary consumables each day such as Alchemists.

To create a favorite consumable shortcut, simply hold `Ctrl` when creating the shortcut.

# Portrait Customization

![](./images/persistent-hud/portrait-editor.webp)

If you click on the HUD portrait, a menu window will open allowing you to customize the displayed image for this actor, you can change the used image and zoom/move it around to get a more satisfying result to show.

NOTE: this is a global change for the actor, all users who have access to it (owners) will share the same customization.

# Settings

## Enabled 👤 🔃 ✅

Enables this HUD element on your client.

## Auto-Set Actor 👤 🔃 (Disabled)

Whenever no persistent actor has been set, the currently selected token actor or the current combatant actor will automatically be set as persistent.

NOTE: Will completely disable the `Token HUD` feature if set to `On Token Selection`.

## Keep Last Persistent 👤 ✅

When using `Auto-Set Actor`, should the last valid actor be kept as persistent instead of being unset.

NOTE: It will still revert to your assigned actor if you have one and `On Token Selection` is chosen.

## Font Size 👤 (14)

The HUD element dynamically scales with the font size.

NOTE: The module was designed to use a font size of 14.

## Sidebars Font Size 👤 (14)

Sidebars opened by this HUD scale with the font size.

NOTE: The module was designed to use a font size of 14.

## Sidebars Max Height 👤 (100)

Sets the sidebars max height as a percentage of the allotted height space.

NOTE: The allotted space is the space between the top of the viewport and the top of the persistent HUD.

## Multi Columns Sidebars 👤 (5)

When a sidebar's height is bigger than its max-height, it will be split into up to x columns.

NOTE: Firefox has a weird quirk of forcing horizontal scrolling when using this feature.

## Shortcut Slots 👤 (4)

The number of shortcut slots available.

NOTE: The module was designed to have 4 slots.

## Use Owner Shortcuts (GM-Only) 👤 ✅

If you haven't made any manual changes to a character owned actor, its owner shortcuts will be used.

## Auto-Fill NPCs 👤 ✅

If you haven't made any manual changes, the shortcut slots will automatically be filled.

## Auto-fill Actions 👤 ✅

Should NPC actions that cost 1 to 3 actions be added after the attacks.

## Auto-fill Reactions 👤 ✅

Should NPC reactions be added after the attacks.

## Auto-Fill Preference 👤 (Actions -> Spells -> Consumables)

The priority order for the remaining slots.

## Disable Flash 👤

Disables the portrait flash effect when selecting a token linked to the currently set persistent actor.

## Confirm Action/Spell Shortcut 👤 ✅

Should spell and action shortcuts require confirmation before being used.

## Consumable Shortcut 👤 (Confirm Before Use)

What clicking on a consumable shortcut should do.

## Close Sidebar on Send-to-Chat 👤 (Disabled)

Should the sidebar be closed when sending an item to chat.

## Close Sidebar on Spell Cast 👤 (Disabled)

Should the sidebar be closed when casting a spell.

## Close Sidebar on Skill Roll 👤 (Disabled)

Should the sidebar be closed when rolling a skill.

## Alliance Button 👤

Show the alliance/disposition button on the HUD.

## Hold Shift for Effects 👤 ✅

Requires holding the shift key to interact with effect icons.

# Keybindings

## Set Persistent Actor 👤

Set the selected token's actor as persistent.
