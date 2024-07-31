![](./images/token-tooltip/small.webp)

The token tooltip exists in 2 versions: a small one that is available for all tokens on the scene showing the health status and the distance, and an extended version that will display more details for owned/observable tokens.

![](./images/token-tooltip/extended.webp)

It gives at-a-glance information about the hovered token actor such as the current health, armor class, saves, movement speed or if the actor has any immunities/resistances/weaknesses.

The distance is accompanied by a small icon indicating which other token is currently used to calculate it: assigned actor, persistent actor, selected token or targeted token. A line will also be drawn between both tokens to make it easier to identify it.

# Settings

## Party as Observed 🌎

Consider actors in the `Party` alliance to be observed by players for the sake of extending the tooltip.

NOTE: Not to be confused with the `Party` actor.

## Health Status 🌎

Comma separated strings representing the different divisions of a creature's health state from worst to best. Leave empty to disable. The first and last entries are used respectively for `0%` and `100%` while the other entries in between represent a section of the health.

The health status will also be colorized depending on the current percentage, it is independent from the status entries themselves in that it is directly based on the current/max ratio and not on which entry is currently selected.

NOTE: Stamina max/current is added to the health max/current to calculate the health status while temporary HP aren't used at all.

Default: `Dead, At Death's Door, Not Feeling Good, Seen Better Days, Barely Hurt, Perfectly Fine`

## Enabled 👤 ✅

Enables this HUD element on your client.

## Extended Tooltip 👤 (Never)

If/when the extended version of the tooltip should be used.

## Tooltip Delay 👤 (250)

Delay in milliseconds before the tooltip shows up on screen.

## Position 👤 (Top)

Select a preferred side for the tooltip to be displayed, if not possible, the module will try first on the opposite side, otherwise on one of the remaining two.

## Font Size 👤 (14)

The HUD element dynamically scales with the font size.

NOTE: The module was designed to use a font size of 14.

## Display Distance 👤 (In Feet)

Will display the distance between the hovered token and one that is inferred automatically.

## Draw Distance 👤 (4)

Draw a line of this thickness between the hovered token and the `distance` target.

## Dead Actor 👤 (No Tooltip)

What type of tooltip should be displayed when hovering over a dead actor.
