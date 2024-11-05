![](./images/persistent-hud/shortcuts.webp)

The persistent HUD allows you to create convenient custom shortcuts to access actor functionalities swiftly. You can drag & drop roll-option toggles, elemental blasts, strikes, actions, stances, consumables and spells from the sidebars directly onto a slot to automatically create a shortcut, what the shortcut does depends on the type dropped.

# Strikes & Blasts

![](./images/persistent-hud/strikes-and-blasts.webp)

Strikes and elemental blasts occupy an entire slot. You can toggle between variants. You can toggle between attack and damage buttons. You can also open the attack popup from the system by clicking on the vertical ellipsis.

To have the shortcut display the variant of a strike/blast (e.g. thrown attack of a dagger) by default, simply hold `Ctrl` while creating the shortcut.

# Consumables

![](./images/persistent-hud/consumables.webp)

Consumable shortcuts will normally dissapear whenever the consumable is no longer in the actor's inventory, you can however create a favorite consumable shortcut (indicated by the star top left corner of the shortcut).

Favorite consumable shortcuts remain in the shortcut slots even if the item no longer exists. Whenever a new consumable matching the shortcut is added back to the actor's inventory, it will be tracked in that shortcut. This is particularly useful for actors that create temporary consumables each day such as Alchemists.

To create a favorite consumable shortcut, simply hold `Ctrl` when creating the shortcut.

# Shortcut Sets

You can switch between multiple shortcuts sets using keybinds or the slider button in the menu.

You can also setup a set to be used automatically (the first set isn't automatable):

-   whenever an effect is present on the actor
-   whenever a provided macro returns `true`

# Settings

## Shortcut Slots 👤 (4)

The number of shortcut slots available.

> [!NOTE]
> The module was designed to have 4 slots.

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

## Confirm Action/Spell Shortcut 👤 ✅

Should spell and action shortcuts require confirmation before being used.

## Consumable Shortcut 👤 (Confirm Before Use)

What clicking on a consumable shortcut should do.

## Must Draw Consumable 👤

Forces consumables to be carried before being able to use their shortcut. This doesn't affect scrolls that were dragged from the spells, only actual consumable items from the inventory.
