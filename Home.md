# Welcome to the WKLib wiki!

The wiki is in WIP state, so if you have any feedback please post it.

## General scheme

- Create one `WKLibAPI` instance per plugin.
- Use the API instance to manage config, windows, and optional mod-tab UI.
- Store config values through `ConfigFolder`, `ConfigFile` and `ConfigValue<T>`.
- Use the UI helpers for keybinds, popups, and basic Imui integration.

## Pages

- [Setup](1.%20Setup.md)
- [Quick start](2.%20Quick%20start.md)
- [Saving and loading values](3.%20Configuration.md)
- [UI and windows](4.%20UI%20and%20windows.md)
- [Input and keybinds](5.%20Input%20and%20keybinds.md)