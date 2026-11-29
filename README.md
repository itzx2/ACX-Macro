# Itz's Macro for Anime Champions X

A Windows x64 desktop macro for solo Marines and Curse City raids in Roblox. It follows wave routes, picks cards using your priority list, opens selected chests, and can retry a raid. The v1.1 app adds Smart routing for Marines stage and Boss starts, configurable Roaming, and a built-in route recorder. Discord reward notifications are optional.

## Download and requirements

Get the versioned `ACX-Macro-v…-win-x64.zip` from [GitHub Releases](https://github.com/itzx2/ACX-Macro/releases). Choose the ZIP listed under **Assets**.

| Dependency | What you need |
| --- | --- |
| Windows | A Windows x64 PC |
| Roblox | Install the Roblox desktop client and sign in to play |
| Microsoft Edge WebView2 Runtime | Use the installed runtime or download the Evergreen Runtime if it is missing |
| .NET runtime, AutoHotkey, and OpenCV | The ZIP includes the self-contained .NET host, the compiled AutoHotkey engine and observer, and OpenCV for Smart routing |
| App assets | Card artwork and recognition images, guides, Smart routing references, and third-party notices are included |

A separate AutoHotkey, .NET SDK, or Python installation is unnecessary. [Microsoft WebView2 Runtime download](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)

## Get started with v1.1

1. Extract the entire ZIP and run **Start Macro.cmd** from the extracted folder.
2. Open **Guides** and match the in-game settings, including turning off **My effects** and **Other players' effects**.
3. Select Marines or Curse City in the macro and start that solo raid in Roblox, choose **Attach Roblox** in the macro, then press **F2**. Keep the game visible for screen recognition.
4. Use **F2** to pause or resume, **F3** to stop and reset, **F4** to restart the app, and **F6** to record or finish a route draft.

Use **Cards** to set priorities and **Recorder** or **Routes** to manage movement. Built-in movement and Smart routing are calibrated for Marines. Curse City uses three waves per stage. Record and activate Curse City movement in Routes when needed. Without a recording, Auto and outcome checks continue. See each release's notes for its supported features and known limits.

## Local files

The desktop app stores its profile, routes, and captures under `%LOCALAPPDATA%\ItzsMacroACX`. When you open the macro, it removes older diagnostic screenshots and keeps the newest 10 across Smart routing, run and card captures, and diagnostic and result images. Each new screenshot rotates the oldest diagnostic out. Saved route previews, selected alignment references, settings, and logs are preserved. Configure a Discord webhook in **Settings** if you want notifications.

For a bug report, include the version, stage and wave, and a relevant screenshot or log excerpt. Keep webhook URLs and private profile files out of reports.
