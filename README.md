# Itz's Macro for Anime Champions X

A Windows x64 desktop macro for solo Marines and Curse City raids in Roblox. It follows wave routes, picks cards using your priority list, opens selected chests, and can retry a raid. It includes Smart routing, configurable Roaming, and a built-in route recorder. Discord reward notifications are optional.

Our Discord Server: https://discord.gg/NJhzyCadzS

## Download and requirements

Get the Windows x64 ZIP from [GitHub Releases](https://github.com/itzx2/ACX-Macro/releases). Choose the ZIP listed under **Assets**.

| Dependency | What you need |
| --- | --- |
| Windows | A Windows x64 PC |
| Roblox | Install the Roblox desktop client and sign in to play |
| Microsoft Edge WebView2 Runtime | Use the installed runtime or download the Evergreen Runtime if it is missing |
| .NET runtime, AutoHotkey, and OpenCV | The ZIP includes the self-contained .NET host, the compiled AutoHotkey engine and observer, and OpenCV for Smart routing |
| App assets | Card artwork and recognition images, guides, Smart routing references, and third-party notices are included |

A separate AutoHotkey, .NET SDK, or Python installation is unnecessary. [Microsoft WebView2 Runtime download](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)

## Get started

1. Extract the entire ZIP and run **Start Macro.cmd** from the extracted folder.
2. Open **Guides** and match the in-game settings, including turning off **My effects** and **Other players' effects**.
3. Select Marines or Curse City and a **Route Source** on Main. Start that solo raid and choose its Tier in Roblox, then choose **Attach Roblox** in the macro.
4. For Curse City Smart routing, follow **Guides → Save Curse City Route Starts** before recording Wave 1 or Boss movement. Marines includes both references.
5. Press **F2** to start, pause or resume, **F3** to stop and reset, **F4** to restart the app, and **F6** to record or finish a route draft. Keep the game visible for screen recognition.

Use **Cards** to set priorities. When the game shows **Vote for the party's card**, the macro submits your vote once and waits for the party to advance. Choose a **Route Source** for each map in **Main**. In **Recorder**, inspect the view-only Default Routes or create, record, and share a Custom Profile. **Routes** lists Default Routes and Roaming by map.

To record routes for another raid, use **Add placeholder map** in the Recorder's Map library. Give it a name and choose 3 or 4 waves, because wave recognition reads the in-game counter as 1/3–3/3 or 1/4–4/4. Recorder and Routes then show only that map's waves. While nothing is running, you can change its wave count or delete it from the Map library. Deleting asks first and removes the map's Custom Profiles, Route Source and roaming. Marines (4 waves) and Curse City (3 waves) are built in and cannot be changed or deleted.

Marines ships with Route Starts for Smart routing. In **Settings**, save a Stages 1–3 Route Start and a Boss Route Start for Curse City. Its Default profile includes the spawn-escape Pre-route, Wave 1–3 routes, and a Boss route that plays without Smart routing. Auto and outcome checks continue for segments with no movement. See the release notes for current verification limits.

## Curse City Route Starts and recording

1. Choose Curse City on Main and stop automation. During Stage 1, 2 or 3, move to the position and facing where Wave 1 movement should begin.
2. In Settings, press **Save Stages 1–3 Route Start**. The app prepares the camera and captures that target. One reference serves all three numbered stages.
3. At the Boss, move to the intended Boss starting position and facing, then press **Save Boss Route Start**. Stand in the street within a short walk of where the Boss stage starts you, because Smart routing recognizes the Boss street only near the saved position. Check that both references show **Saved**. They persist across app restarts.
4. Enable the global **Smart routing** switch. In Recorder, create or duplicate a Custom Profile and enable Smart routing on Wave 1 and Boss. Tick **Use Default** on Pre-route to use the Curse City spawn escape.
5. To record Wave 1, return to the numbered-stage spawn and press Record or F6. Camera preparation runs, followed by the resolved Pre-route, alignment to your saved Route Start, and a three-second countdown. Boss preparation uses the camera and alignment. Recording Pre-route uses the camera and countdown.
6. F6 finishes the draft. Return to its matching start and use **Test route**, then **Save as active route**. Select the profile as **Route Source** on Main for raid playback. For later waves, start at the previous wave's fighting position.

Without a saved reference, Smart routing is skipped and the Process Log gives the reason. If alignment times out after 30 seconds of active time during a raid, the Wave 1 or Boss route is skipped while Auto and outcome checks continue. Recording or testing a draft stops if alignment fails.

The Default Pre-route plays the recorded spawn escape at Stages 1–3. See its inputs and timings in Recorder. Curse City also ships Default Routes for Wave 1–3 and the Boss. Create Custom Routes for those segments.

## Local files

The desktop app stores its profile, routes, and captures under `%LOCALAPPDATA%\ItzsMacroACX`. When you open the macro, it removes older diagnostic screenshots and keeps the newest 10 across Smart routing, run and card captures, and diagnostic and result images. Each new screenshot rotates the oldest diagnostic out. Each Smart routing Route Start also keeps up to 10 captures from its latest attempt that did not align, so the failure can still be diagnosed. Saved route previews, selected alignment references, settings, and logs are preserved. Configure a Discord webhook in **Settings** if you want notifications.

For a bug report, open **Settings** and press **Export logs**. It saves one ZIP with the app log, every run's events and commands, stall and interrupt images, Smart routing captures and Route Starts, the Process Log, an `about.txt` with the version and map, and a copy of your profile. Your Discord webhook URL is removed, and the WebView browser folder is left out. The Process Log shows where the ZIP was saved and its size. Attach the ZIP and say which stage and wave went wrong. Keep webhook URLs and other private profile files out of reports.
