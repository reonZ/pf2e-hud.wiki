# PF2e HUD

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6M2V13)
or [Stripe](https://buy.stripe.com/cN23dy0hd0gW5nq3cc) directly

This module adds a suit of HUD elements for the Pathfinder 2e system on foundry VTT.

![](./images/home.webp)

# Settings

## Party Alliance as Observed 🌎

Consider actors in the `Party` alliance to be observed by players for the sake of extending the tooltip or showing health details in the combat tracker.

NOTE: Not to be confused with the `Party` actor.

## Use Modifiers 👤

Display modifiers instead of the difficulty value in the different HUD elements.

## Show Highest Speed 👤

If no speed was manually selected, the highest one will always be shown by default even if the land speed isn't 0.

## Popup on Cursor 👤 ✅

The module popup will be centered on the position of the cursor when it is first rendered (instead of showing up in the center of the viewport).

## Close Popup on Send-to-Chat

Should the popup be closed when sending an item to chat from the header button.

## Hide Untrained 👤

Should skill actions be hidden from the sidebar if the character isn't proficient with them.

# API

You can access the modules' API directly through the global context `game.hud`.

You will find all the HUD instances and the home made actions such as `rollRecallKnowledge` and `useResolve`.
