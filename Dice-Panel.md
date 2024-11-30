![](./images/dice-panel/panel.webp)

This HUD adds an extra panel just above the chat input field to roll arbitrary dice with convenience. Depending on which key (`Shift` or `Ctrl`) is held while clicking, the behaviour will differ.

-   [None]: The die will be rolled right away and displayed in chat
-   [Ctrl]: The die will be rolled right away and displayed in chat as a `Private` roll
-   [Shift]: Will update the chat and give it focus subsequently
    -   If nothing is present in the chat, a new `/r 1dx` will be added to it
    -   If the chat consists of a `/r 1dx` syntax, its dice will be updated with the clicked one
    -   If anything else is found in the chat:
        -   If it ends with a `[[/r 1dx]]` syntax, its dice will be updated with the clicked one
        -   If no `[[/r 1dx]]` is found at the end of the message, a new one will be generated

# Settings

## Enabled 👤 ✅

Enables this HUD element on your client.
