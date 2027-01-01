# ForzaVR: VR mod for Forza Horizon 5 (PC)

![Forza Horizon 5 VR launcher](../media/fh5vr_launcher.png)

ForzaVR lets you play **Forza Horizon 5** (PC) in a PC VR headset. Each eye gets its own view, so you get
true 3D depth and real-world scale from the cockpit. Your head movement drives the camera. Menus, replays and
other cameras show on a floating flat screen.

FH5VR is free and was released alongside the [ForzaVR](https://github.com/mamadjanteixeira/ForzaVR) mods for Forza Motorsport and Forza Horizon 6.

> ForzaVR is an unofficial fan project. It isn't made, supported or endorsed by Microsoft, Turn 10 Studios or
> Playground Games. "Forza" and "Forza Horizon 5" are trademarks of Microsoft. Use the mod at your own risk.

## Features

- True stereoscopic 3D rendering
- Head tracking with positional movement
- Adjustable seating positions saved per car
- Customisable HUD and cockpit shake
- Foveated rendering and adjustable render scale
- Floating virtual screen for menus, replays and external cameras
- OpenXR support
- Dedicated launcher with automatic installation and removal

## Online play

The mod changes graphics settings, the camera and rendering. It doesn't change the game's physics, cars or results. It
does load a file into the game, though, and no one can promise how the game's online services will treat that.
Play online at your own risk.

## Before you play

Run the game normally once, save your graphics settings and close the game before setup.

> [!WARNING]
> **Restart the game every time you change the upscaler or anti-aliasing settings.**
> Save your changes, exit the game completely and relaunch it from FH5VR.

If shadows jump or move too abruptly, turn them off in the game's graphics settings.

**Disable Screen Space in VR** (on by default) turns off the game's Screen Space Reflections (SSR) while VR runs, because they shift as you move your head. The game's own setting stays as you set it and applies again on the monitor. Untick it to use them in VR. Reflections can then differ between eyes. Ray tracing is not affected.

If you lose depth after switching from DLSS to TAA, switch back to DLSS. Check each eye while parked. If objects are missing, lighting differs between eyes or depth still looks wrong, close the game, select **Mono** and restart. For dark lines around the wheel or arms, try the highest **SSAO Quality** setting. This can lower the frame rate.

## Install

1. Download the latest ZIP with `fh5vr` in the filename from the [Releases page](https://github.com/mamadjanteixeira/ForzaVR/releases).
2. Extract the entire zip into its own folder. Open `fh5vr.exe`. Windows may flag an unfamiliar publisher. Only proceed if you trust the source.
3. Check **Game folder**. If Start is disabled, click **Browse** and select the folder that contains the game's exe. For the Xbox app you can also select the game's main folder, the one with `Content` inside. For Steam use the game's original folder inside `steamapps\common`.

## Play

1. Connect the headset, select its OpenXR runtime and put it on. For Virtual Desktop, connect to the PC first. If SteamVR is your OpenXR runtime, the launcher can start it through Steam.
2. Press **START VR + FORZA HORIZON 5**. If FH5VR needs to install or update `dxgi.dll`, approve the Windows prompt on your desktop before VR starts. If the game folder already contains a different `dxgi.dll`, you can cancel or let FH5VR back it up and replace it. Then wait for the headset check.
3. FH5VR sets the headset resolution, windowed mode and SDR. Where available it also sets UI scale to 100%, unlocks frame rate and turns motion blur off. In **Stereo** it also turns the game's DLSS frame generation off. These settings persist until restored. The launcher records changed values next to the game's settings.
4. Leave the launcher open for hotkeys. For 3D, switch to the cockpit camera that shows the steering wheel. Menus, replays and every other camera appear on a floating flat screen. Press **Ctrl+Space** to recenter (you can change this key).
5. Close the game when done. If the host is still running, press **Stop VR**.

The game window on your monitor fits the available desktop space and keeps the headset picture's proportions.
Drag it where you want it. FH5VR remembers its position separately from the launcher and centres it if the monitor is disconnected.

## Hotkeys

These work while the launcher is open and the game has focus in VR. Allow half a second after switching windows.
You can change every key in the launcher under **Hotkeys**. These are the defaults:

| Keys | Action |
|---|---|
| **Ctrl+Space** | Recenter the view in the seat |
| **Ctrl + Up / Down** | Move the seat forward / back (1 cm per press) |
| **Ctrl + Left / Right** | Move the seat left / right |
| **Ctrl+Shift + Up / Down** | Move the seat up / down |
| **Ctrl+H** | Hide or show the HUD while driving |

If you updated from version 0.9.2 or older, you keep the keys you had: **Shift+Alt** with **W/S**, **A/D** and **Q/E** for the
seat, and your own HUD key. Press **Reset hotkeys** to get the ones above.

To change a hotkey, click its box and press the new keys. **Delete**, **Backspace** or **Esc** turns it off.
**Reset hotkeys** brings the defaults back. Choose keys the game doesn't use, because the game may not receive them any more.

**Wheel, button box or controller:** click the box in the column **Wheel or controller** and press the button, or two or more
buttons of the same device together, for example **LB** and **D-pad up**. The key beside it keeps working.

- The game gets the button too. Choose one that does nothing in the game, or clear it in the game's own controls.
- On a controller the game uses every button, so take two together that do no harm while you drive.
- Holding a seat button keeps moving the seat, as with a key.
- *Not connected* means the device is off or unplugged. The hotkey works again when it is back.

## Launcher settings

Start with **Stereo** and **100%** render scale. **Mono** keeps head tracking and shows the same view to both eyes. Restart the game after changing mode or render scale.

**HUD distance** sets how far ahead of you the HUD appears while driving in **Stereo**. It fills the same part of your view at any distance; **Panel size** changes that. The default is 2 m.

Seat adjustments are saved per car when the game identifies it. A car you have not adjusted has the seat 9 cm forward. The screenshot shows custom HUD settings. The default HUD shortcut is **Ctrl+H**. Hover over any setting for details.

## Updating

Download the new zip using **New update available**. Close the game, host and old launcher, then extract the zip into a new folder. Open `fh5vr.exe` in the new folder.

Your settings are kept. They're stored in `%LOCALAPPDATA%\forzavr\fh5vr\`, not in the ForzaVR folder.

## Uninstall

1. Close the game, then click **Uninstall mod** in the launcher.
2. Click **Restore game settings** if you want the game's old resolution back for flat-screen play.
3. Delete the ForzaVR folder. To remove settings and logs as well, delete `%LOCALAPPDATA%\forzavr\fh5vr\`.

## Troubleshooting

**Start failed or the headset check timed out.**
Read the launcher footer. Hover over shortened messages for the full text. Check the active OpenXR runtime, reconnect the headset and try again. For an inverted image with SteamVR, close the game and host, start SteamVR manually and wait until the headset is ready before pressing Start. The automatic warmup still needs verification on more setups.

**The game settings are missing or unreadable.**
Run the game normally, save its graphics options and close it. Check that the selected game folder matches the store you use. If setup already changed settings, close the game before using **Restore game settings**.

**The image looks washed out or the launcher warns about HDR.**
Turn HDR off in the game and restart. FH5VR blocks unsupported colour requests. A warning can mean the game requested HDR even though output stayed SDR.

**The headset image is missing or scaled down.**
Reduce **Render scale** and restart. The runtime limits the size of headset images. If image transfer has stopped, close and restart the game.


**The headset shows only a flat screen while driving.**
Check the camera first. VR works only in the cockpit camera that shows the steering wheel. The dashboard, hood, bumper and chase cameras stay flat, and the launcher shows *Flat screen (other camera)* under **Status**. Switch with the game's camera button.

If it stays flat in the right camera, close the game and start it again from the launcher. Each time the game starts, the mod looks up what it needs inside the game and checks it against the saved profile, which can take a few seconds. If it still happens, [report it](#reporting-a-problem) with a debug log.

**"Restart the game for stereo".**
The game was already running when you started VR, or you changed the mode while playing. Forza Horizon 5 only makes room
for the second eye while it starts. Close the game and press **START VR + FORZA HORIZON 5**.

**"Stereo failed: both eyes show one image".**
The mod couldn't draw the left eye on your setup and shows the same image to both eyes so you can keep
playing. Try **Mono** mode, and please report it with a debug log.

**The headset says "The game runs on a different GPU than the headset".**
The game and the headset runtime must use the same graphics card. On laptops or PCs with integrated graphics,
set Forza Horizon 5 to **High performance** in *Windows Settings → System → Display → Graphics*.

**The picture stutters after changing the upscaler or anti-aliasing.**
Save the new setting, close Forza Horizon 5 completely and start it again from FH5VR.

**The VR overlay shows the full frame rate, but the graphics card is always at 99%.**
VR overlays, such as the one in the Oculus Debug Tool, measure the program that sends the pictures to the headset, not the
game. They show your headset's full rate and plenty of headroom even when the game is slower. While driving in VR, turn on
the game's own frame rate display, or look at **Game fps** under **Status** in the launcher:

- **Below your headset's rate:** the graphics card is at its limit. See *Low or uneven frame rate* below.
- **The same as your headset's rate:** all is well. The game waits for the headset, and the graphics card is just busy.
- **Above it (only the game's own display can show this):** please [report it](#reporting-a-problem) with a debug log.

The game's own resolution setting changes nothing in VR. Use **Render scale** in the launcher and restart the game.

**Low or uneven frame rate.**
Lower **Render scale**, turn on **Foveated rendering**, use DLSS Performance, or lower the in-game preset.
**Car LOD quality** at 1.0× keeps other cars as detailed as on a monitor. Lower it or turn it off if races with many cars are slow.
Turning on *Hardware-accelerated GPU scheduling* in *Windows Settings → Display → Graphics* helped on the
tested PC. Close other programs that use the graphics card.

**A hotkey doesn't work.**
Another program already uses it, or two actions have the same keys or button. The launcher marks that hotkey as *taken* under
**Hotkeys** and says why. Choose others there. For a button, also check that the launcher doesn't say *not connected*.

**The game folder already contains a different `dxgi.dll`.**
The game can use only one `dxgi.dll` from this folder at a time. If you approve the replacement,
the installer backs up the existing file. **Uninstall mod** restores it.

**Antivirus warning.**
ForzaVR works by loading its own `dxgi.dll` into the game, which some antivirus programs flag. The files are
the ones from this repository's releases page. If you're unsure, only download them from there.

## Reporting a problem

1. Tick **Debug log** in the launcher.
2. Start VR, reproduce the problem, then close the game.
3. Click **Open logs**. Remove personal details from the files ending in `-debug.log`, zip only those files and attach the zip to a new
   [issue](https://github.com/mamadjanteixeira/ForzaVR/issues).
4. Say which headset, OpenXR runtime, graphics card, game store (Xbox app or Steam) and upscaler you use.

## ❤️ Support Development

ForzaVR is a free, independent passion project I work on in my spare time. If you enjoy the mod and
would like to support its continued development, consider buying me a coffee.

Every contribution is greatly appreciated and helps keep the project moving forward!

[![Buy me a coffee on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z0T82CEPDP)

**Donations are entirely optional. ForzaVR is free and will remain free.**

## Tested configuration

ForzaVR is made and tested by one person on one PC, so other setups may behave differently:

- Tested most with Forza Horizon 5 from the Xbox app, NVIDIA RTX 5070 Ti, DLSS Performance and Meta Quest 3 through
  Virtual Desktop (VDXR). FSR, XeSS and TAA have had little testing. The Steam version
  had a shorter test on the same PC.
- A player's log shows VR running on another PC with the same graphics card, headset and runtime.
- A player's log shows VR running with the Steam version, NVIDIA RTX 5090 and Pimax Dream Air through Pimax's own OpenXR runtime.
- SteamVR, AMD and Intel graphics cards and other headsets are unverified.

Reports from other setups help a lot. Please open an [issue](https://github.com/mamadjanteixeira/ForzaVR/issues), including when everything works.
