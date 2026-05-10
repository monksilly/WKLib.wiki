# Welcome to the WKLib wiki!

The wiki is in WIP state, so if you have any feedback please post it.

## General scheme

- Create one `WKLibAPI` instance per plugin.
- Use the API instance to manage config, windows, and optional mod-tab UI.
- Store config values through `ConfigFolder`, `ConfigFile` and `ConfigValue<T>`.
- Use the UI helpers for keybinds, popups, and basic Imui integration.

## Pages

* [Setup](1F_Setup.md)
- [Quick start](Quick%20start.md)
- [Saving and loading values](Configuration.md)
- [UI and windows](UI%20and%20windows.md)
- [Input and keybinds](Input%20and%20keybinds.md)