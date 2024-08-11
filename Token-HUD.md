![](./images/token-hud/both.webp)

When left clicking on an owned token, the token HUD will show up, it is filled with the most important information about the token actor. Different actor types will have slightly different layouts.

NOTE: if the clicked token actor is the same as the persistent actor or if its actor sheet is opened, the HUD will not show up for it.

![](./images/token-hud/legend.webp)

The different fields/icons in the HUD can be interacted with to update the actor data, use actions or roll checks. They all have tooltips labeling their use.

For more details about the [Sidebars](https://github.com/reonZ/pf2e-hud/wiki/Sidebars).

![](./images/token-hud/speed.webp)

If an actor has multiple speeds, clicking on the speed icon will cycle to the next available speed and remember your choice.

# Important

if the `On Token Selection` option for the `Persistent HUD` `Auto-Set Actor` setting is chosen, this HUD is automatically disabled.

# Settings

## Enabled 👤 🔃 ✅

Enables this HUD element on your client.

## Display Mode 👤 (Exploded)

Select the mode of display of the token HUD between the exploded or grouped layout.

## Scale With Token 👤

Should the HUD have its dimensions scaled with the token it is attached to instead of having fixed dimensions.

NOTE: Sidebars opened from this HUD won't scale with the token.

## Font Size 👤 (14)

The HUD element dynamically scales with the font size.

NOTE: The module was designed to use a font size of 14.

## Sidebars Font Size 👤 (14)

Sidebars opened by this HUD scale with the font size.

NOTE: The module was designed to use a font size of 14.

## Sidebars Max Height 👤 (100)

Sets the sidebars max height as a percentage of the allotted height space.

NOTE: The allotted space is the whole viewport height.

## Multi Columns Sidebars 👤 (5)

When a sidebar's height is bigger than its max-height, it will be split into up to x columns.

NOTE: Firefox has a weird quirk of forcing horizontal scrolling when using this feature.

## Full Close on Click 👤

When enabled, clicking anywhere on the board will close thr HUD entirely. When disabled, it will take you out of any input field or close the sidebar first.

## Close on Send-to-Chat 👤 (Disabled)

Should the HUD/sidebar be closed when sending an item to chat.

## Close on Spell Cast 👤 (Disabled)

Should the HUD/sidebar be closed when casting a spell.

## Close on Skill Roll 👤 (Disabled)

Should the HUD/sidebar be closed when rolling a skill.

## Alliance Button 👤

Show the alliance/disposition button on the HUD.
