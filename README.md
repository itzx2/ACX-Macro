# Itz's Macro for Anime Champions X

A Windows x64 desktop macro for solo Marines, Curse City, Fire Clan and Ant Hive raids in Roblox. It follows wave routes, picks cards using your priority list, opens selected chests, and can retry a raid. It includes Smart routing, configurable Roaming, and a built-in route recorder. Discord reward notifications are optional.

Our Discord Server: https://discord.gg/NJhzyCadzS

## Download and requirements

Get the Windows x64 ZIP from [GitHub Releases](https://github.com/itzx2/ACX-Macro/releases). Choose the ZIP listed under **Assets**.

- [Roblox desktop client](https://www.roblox.com/download). Install it if you don’t already play through the desktop app.
- [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download-section). Install it only if it’s missing.

## Get started

1. Extract the entire ZIP and run **Start Macro.cmd** from the extracted folder.
2. Open **Guides** and match the in-game settings, including turning off **My effects** and **Other players' effects**.
3. Select Marines, Curse City, Fire Clan or Ant Hive and a **Route Source** on Main. Start that solo raid and choose its Tier in Roblox, then choose **Attach Roblox** in the macro.
4. Marines, Curse City, Fire Clan and Ant Hive include their Route Starts for Smart routing. To start Curse City routes from your own position, follow **Guides → Save Curse City Route Starts** before recording Wave 1 or Boss movement.
5. Press **F2** to start, pause or resume, **F3** to stop and reset, **F4** to restart the app, and **F6** to record or finish a route draft. Keep the game visible for screen recognition. Start during Wave 1 when possible. At Wave 2, the macro can catch up if it verifies the starting position for Wave 1 or Wave 2. Otherwise Auto and outcome checks continue while it waits for the next stage.

Use **Cards** to set priorities. When the game shows **Vote for the party's card**, the macro submits your vote once and waits for the party to advance. To use abilities while the macro waits for the next wave, the next stage or the Boss to die, turn on keys 1–5 under **Ability Spammer** on Main and tick the waves to use them at. Choose a **Route Source** for each map in **Main**. In **Recorder**, inspect the view-only Default Routes or create, record, and share a Custom Profile. **Routes** lists Default Routes and Roaming by map.

To record routes for another raid, use **Add placeholder map** in the Recorder's Map library. Give it a name and choose 3 or 4 waves, because wave recognition reads the in-game counter as 1/3–3/3 or 1/4–4/4. Recorder and Routes then show only that map's waves. While nothing is running, you can change its wave count or delete it from the Map library. Deleting asks first and removes the map's Custom Profiles, Route Source and roaming. Marines (4 waves), Curse City (3 waves) and Fire Clan (3 waves) are built in and cannot be changed or deleted.

In **Recorder → Route Starts**, you can save your own Stages 1–3 and Boss Route Starts for Curse City, Fire Clan and Ant Hive. Curse City includes a spawn-escape Pre-route. Fire Clan and Ant Hive use Wave 1–3 and Boss routes from the supplied recordings and start without Pre-route movement.

## Curse City Route Starts and recording

1. Choose Curse City in Recorder and stop automation. During Stage 1, 2 or 3, move to the position and facing where Wave 1 movement should begin.
2. Under **Recorder → Route Starts**, press **Save Stages 1–3 Route Start**. The app prepares the camera and captures that target. One reference serves all three numbered stages.
3. At the Boss, move to the intended Boss starting position and facing, then press **Save Boss Route Start**. Stand in the street within a short walk of where the Boss stage starts you, because Smart routing recognizes the Boss street only near the saved position. Check that both references show **Saved**. They persist across app restarts.
4. Enable the global **Smart routing** switch. In Recorder, create or duplicate a Custom Profile and enable Smart routing on Wave 1 and Boss. Tick **Use Default** on Pre-route to use the Curse City spawn escape.
5. To record Wave 1, return to the numbered-stage spawn and press Record or F6. Camera preparation runs, followed by the resolved Pre-route, alignment to your saved Route Start, and a three-second countdown. Boss preparation uses the camera and alignment. Recording Pre-route uses the camera and countdown.
6. F6 finishes the draft. Return to its matching start and use **Test route**, then **Save as active route**. Select the profile as **Route Source** on Main for raid playback. For later waves, start at the previous wave's fighting position.

Without a saved reference, Smart routing is skipped and the Process Log gives the reason. If alignment times out after 30 seconds of active time during a raid, the Wave 1 route still plays from where you stand and the Boss route is skipped while Auto and outcome checks continue. Recording or testing a draft stops if alignment fails.

The Default Pre-route plays the recorded spawn escape at Stages 1–3. See its inputs and timings in Recorder. Curse City also ships Default Routes for Wave 1–3 and the Boss. Create Custom Routes for those segments.

## Local files

The desktop app stores its profile, routes, and captures under `%LOCALAPPDATA%\ItzsMacroACX`. When you open the macro, it removes older diagnostic screenshots and keeps the newest 10 across Smart routing, run and card captures, and diagnostic and result images. Each new screenshot rotates the oldest diagnostic out. Each Smart routing Route Start also keeps up to 10 captures from its latest attempt that did not align, so the failure can still be diagnosed. Saved route previews, selected alignment references, settings, and logs are preserved. Configure a Discord webhook in **Settings** if you want notifications. If the macro stops working after you change something, **Settings → Restore defaults** puts settings, card priority, roaming and Route Starts back to how ACX ships, and can reset your Smart routing calibration too. Your Custom Profiles, recordings, placeholder maps and webhook stay.

For a bug report, open **Settings** and press **Export logs**. It saves one ZIP with the app log, every run's events and commands, stall and interrupt images, Smart routing captures and Route Starts, the Process Log, an `about.txt` with the version and map, and a copy of your profile. Your Discord webhook URL is removed, and the WebView browser folder is left out. The Process Log shows where the ZIP was saved and its size. Attach the ZIP and say which stage and wave went wrong. Keep webhook URLs and other private profile files out of reports.

The ZIP also includes PC and dependency checks and recent runs' Roblox display snapshots. Run history stays on disk after you close ACX. The Process Log starts fresh when you reopen it, and diagnostic screenshots rotate, so export soon after a failure. If ACX cannot open, run the following in PowerShell from the extracted folder to save a dependency report without starting Roblox or the macro UI.

```powershell
Start-Process -FilePath .\ItzsMacro.exe -ArgumentList '--compatibility-report compatibility.json' -Wait
```
