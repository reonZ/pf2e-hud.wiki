# PF2e HUD

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6M2V13)
or [Stripe](https://buy.stripe.com/cN23dy0hd0gW5nq3cc) directly

This module adds a suit of HUD elements for the Pathfinder 2e system on foundry VTT.

![](./images/home.webp)

> [!WARNING]
> I will not add any support for third party modules, don't bother asking.

# Settings

## Health Status Entries 🌎

Comma separated strings representing the different divisions of a creature's health state from worst to best. Leave empty to disable. The first and last entries are used respectively for `0%` and `100%` while the other entries in between represent a section of the health.

The health status will also be colorized depending on the current percentage, it is independent from the status entries themselves in that it is directly based on the current/max ratio and not on which entry is currently selected.

> [!NOTE]
> Stamina max/current is added to the health max/current to calculate the health status while temporary HP aren't used at all.

Default: `Dead, At Death's Door, Not Feeling Good, Seen Better Days, Barely Hurt, Perfectly Fine`

## Party Alliance as Observed 🌎

Consider actors in the `Party` alliance to be observed by players for the sake of extending the tooltip or showing health details in the combat tracker.

> [!IMPORTANT]
> Not to be confused with the `Party` actor.

## Use Modifiers 👤

Display modifiers instead of the difficulty value in the different HUD elements.

## Show Highest Speed 👤

If no speed was manually selected, the highest one will always be shown by default even if the land speed isn't 0.

# API

You can access the modules' API directly through the global context `game.hud`.

You will find all the HUD instances and the home made actions such as `rollRecallKnowledge` and `useResolve`.
