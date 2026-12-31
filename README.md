# Prism Run

Fly through a black sky scattered with fine white stars. Look closely as a long trail passes and you may catch a blue tail and a glint of gold or ruby at the tip.

![Prism Run rendered in Metal](Docs/preview.jpg)

[Build checks](Docs/Verification.md) · [Apple TV controls](#apple-tv) · [Mac viewer](#mac-viewer)

## Mac screen saver

Run `./build.sh` on a Mac with the Xcode command line tools. Open **Output/Prism Run.saver** to install for your account, then select **Prism Run** in Screen Saver settings. The universal binary requires a Metal-capable Mac running macOS 13 or later. Local builds use an ad hoc signature.

Run the offscreen preview, resize, pause and resume tests with the following command.

```sh
./build/HostCheck "$PWD/Output/Prism Run.saver"
```

## Apple TV

Open **PrismRun.xcodeproj** and select **PrismRun** on a tvOS 17 or later simulator. The app runs in the foreground. Press Select to open the controls, Up and Down to move, Left and Right to adjust, Back to dismiss, and Play/Pause to hold the current frame. The sleep timer releases the system idle lock. The app remembers your last look on this device.

| Control | Choices |
| --- | --- |
| Flight preset | Spectrum, Freefall, Spectrum II, Redline, Starlight |
| Dispersion | Spectrum, Pure light, Split light |
| Color | Spectrum, Nebula, Aurora, Solar, Frost |
| Speed | 0.25× to 2× |
| Star density | 35–160% |
| Halo | 40–160% |
| Brightness | 35–100% |
| Sleep timer | Off, 15, 30, 60 or 90 minutes |

![Apple TV simulator controls](Docs/controls.jpg)

Use Product → Test on the TV scheme to exercise the remote controls, timer and settings restoration.

## Mac viewer

Move the pointer to show controls. Space pauses playback, H hides the controls and Shift-Command-E saves a still. Try the **Dispersion** picker to switch the simulation between Spectrum, Pure light and Split light.

The **PrismRunMac** scheme builds the separate sandboxed viewer on macOS 14 or later. Both app targets share `codes.v1be.prismrun` for universal purchase. The screen saver has its own identifier and principal class. Supply your team in Xcode for distribution builds. Run `xcodegen generate` if you edit `project.yml`.

## Rendering and privacy

All three targets load the same [Metal source](Resources/Flight.msl). Frames are generated locally. No video, network services, audio, analytics or account is required.

The original Warp Drive macOS host is covered by [the upstream MIT notice](Mac-LICENSE). All other rights reserved. See [security reporting](SECURITY.md).

## Viewer checks

Run `./Tools/CheckViewer.sh` on a Mac with Metal. It builds the Swift renderer, exercises all three modes in a hidden window and saves the resulting PNG files under `build/ViewerCheck/`. See [store copy and review instructions](Docs/Store.md).
