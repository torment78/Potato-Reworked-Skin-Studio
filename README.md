![Potato Reworked Skin Studio for VoiceMeeter by ElkaSoft](images/skin-studio-header.jpg)

# Potato Reworked Skin Studio

**ElkaSoft · Public R30 · Windows x64 · Preview 4**

Use one installer for Potato and Banana. Choose **RT only** for the original mixer appearance or **RT + Reworked** for the shared skin editor. Each edition has its own Start menu shortcuts.

**[Download the signed R30 installer for Windows x64 ↗](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r30/Potato-Reworked-0.7.0-preview.4-public-r30-Setup.exe)** · [Release notes](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/tag/v0.7.0-preview.4-r30) · [User guide](GUIDE.md) · [Compatibility](#compatibility)

[![Potato Reworked Skin Studio showing the mixer preview, blue background, mint strip faders and blue bus faders](images/skin-studio.png)](images/skin-studio.png)

*An example skin in the Public R12 editor. Click any screenshot to see it at full size.*

> Special thanks to **[MKX (@emkaix)](https://github.com/emkaix)** for [VoiceMeeter Chroma](https://github.com/emkaix/voicemeeter-chroma). Seeing how he brought custom themes to VoiceMeeter sparked the idea for Potato Reworked Skin Studio. His work was instrumental in getting this project started.

## First launch

1. **Install VoiceMeeter first.** Check the [supported versions](#compatibility) for [Potato](https://vb-audio.com/Voicemeeter/potato.htm) or [Banana](https://vb-audio.com/Voicemeeter/banana.htm). Save your settings and close the mixer and editor before running Setup.
2. **Run [Public R30 Setup](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r30/Potato-Reworked-0.7.0-preview.4-public-r30-Setup.exe).** Choose a mode below. You can rerun the same installer later to switch.
3. **Start the matching shortcut** from the Windows Start menu. The original VoiceMeeter shortcut still opens the original mixer.
4. **Check the result.** Right-click **EQ** on a bus in either edition or on a Potato hardware strip to open the 15-band EQ. Click the **Windows Audio Map** button beside VBAN to open the routing graph.

| Setup choice | Start menu shortcut | What you get on supported builds |
| --- | --- | --- |
| **RT only** | **VoiceMeeter Potato RT** or **VoiceMeeter Banana RT** | Original mixer appearance, 15-band EQ, Audio Map, real-time analyzer (RTA), post-fader meters and remote feedback |
| **RT + Reworked** | **VoiceMeeter Banana Reworked** | Banana RT plus skins, fold buttons and FX Host lists. [Make a Banana skin](GUIDE.md#banana-skins) |
| **RT + Reworked** | **VoiceMeeter Potato Reworked** | All RT features plus saved skins, EQ colors, folding and 70–100% mixer size. Open **VoiceMeeter Reworked Editor** to design a skin. |

**New to the Potato editor?** Start **VoiceMeeter Potato Reworked** and leave its main window visible for a few seconds so it can collect the graphics from your installation. Open **VoiceMeeter Reworked Editor**, try a background color, then choose **Save as…** and **Use this skin**. Applying a skin can briefly restart audio. [Walk through your first skin →](GUIDE.md#make-your-first-skin)

## New in R30 · Fader halos that follow the artwork

Click a fader head to light its outline, or click the track to light the rail. Switch a round head to a hexagon, rectangle or star and the glow follows the new edges. Custom PNGs keep their own silhouettes.

The Neon outline picker in Potato and Banana now shows the control and channel names again.

[Set up a fader halo](GUIDE.md#fader-head-and-rail-halos)

## New in R29 · Smoother panning and independent cassette colors

Hold the middle mouse button and drag anywhere in Audio Map to pan while keeping your selection. Potato and Banana now skip unnecessary redraws and spend less time checking Windows audio devices when the map is hidden.

In Potato, you can change just one cassette progress color and leave the others at their defaults. Existing skins work without conversion.

[Try the Audio Map and cassette controls](GUIDE.md#panning-and-cassette-colors)

## New in R28 · Neon on pads and EQ rings

Give the XY grid a bright edge while keeping the moving dot clear. On a virtual EQ knob, the ring, pointer and digits can each have a different glow. R28 also smooths the light around the A and R indicators in the Potato header.

[Set up a pad or ring glow](GUIDE.md#pad-and-eq-glow)

## New in R26 · Neon lights

[Light a button, label, fader or custom line](GUIDE.md#neon-lights) in Potato or Banana. Try a green halo that appears only when a route is on, or let a fader glow follow its gradient. Ctrl-click to select several controls and choose **Apply** to update the group together.

Text and grid colors are independent of panel tints. On Potato, the glow above IN1–IN5 now fades into the header, including when the buses are folded.

## New in R23 · Fader gradients

Give each Potato or Banana strip and bus a [gradient that follows the fader](GUIDE.md#fader-gradients). Start with green at the bottom, yellow at 56%, red at 75% and dark red at the top. Drag the preview to see the colors blend, then adjust the stops to suit your mixer.

You can also type a hex code directly into any editor color box. New PNG heads follow the fader color by default. Choose **Keep PNG colors** to preserve the original artwork.

## New in R22 · Edit the folded side panel

Open **Boundaries → Folded side panel** in Potato or Banana to [edit the compact view](GUIDE.md#folded-side-panel). Adjust the coverage of a panel control independently of the full header. Buttons without a custom face follow the panel color. Inactive FX Host and MIDI Pickup buttons leave no outline.

Keep an older copy of your skin if you plan to use R21 or earlier. Those versions cannot open projects with folded-panel boundaries.

## New in R21 · Adjust button coverage

Open **Boundaries** on the bottom toolbar in Potato or Banana. Drag the orange box to move it, resize it by an edge or corner, or [trace an outline on the skin preview](GUIDE.md#control-boundaries). Save the skin to keep its coverage settings.

## New in R20 · Fold the Banana mixer

Use the two arrows between the inputs and buses. The top arrow hides inputs, the bottom one hides buses and the recorder. Drag either to move both. The compact side panel keeps A1–A3, Menu, FX Host, VBAN, Audio Map and the window controls within reach.

[Set up the Banana layout and colors](GUIDE.md#banana-skins) or try **Mixer parts → Mixer colors** in Potato to give each input or bus its own background. Save a copy of your projects before downgrading.

## New in R15 · One editor for Potato and Banana

Open **VoiceMeeter Reworked Editor** and choose **Potato** or **Banana** at the top. The editor remembers the last tab. Each edition keeps its own skins. [Preview the real Banana mixer](GUIDE.md#banana-skins).

In Potato, point at any live FX Host list and roll the wheel. Each strip keeps its own place. On IN1–IN5, **Normal** shows six plug-ins and **Large** shows ten. [Choose a size and open a plug-in](GUIDE.md#fx-host-chains).

This release also includes the R14 background and header changes. Choosing a solid background color replaces the main image while keeping separate logo layers, lines and fader heads.

## New in R13 · Open a chain or a single plug-in

In **RT + Reworked**, place a button anywhere on the Potato mixer to open a particular strip or bus chain. Turn on live lists to **click a VST name and open just that plug-in**. Click the FX Host heading to edit the whole chain.

You need **FX Host Reworked** running separately. Individual plug-in windows require a build that supports **openEditor**. [Set up your buttons and live lists →](GUIDE.md#fx-host-chains)

## New in R12 · Match the EQ to your mixer

Open **Mixer parts → EQ colors…**. Pick **Original**, **Mixer** to follow the skin, or **Custom** to set 16 colors across the panel, controls and graph. Choose **Apply to skin**, then **Use this skin**. Existing skins keep their original EQ colors until you change them.

| Mixer colors · eight-channel bus | Custom colors · two-channel strip |
| --- | --- |
| [![A bus EQ preview with blue panels and mint controls](images/eq-bus.png)](images/eq-bus.png) | [![A strip EQ preview with a purple graph, mint response curve and amber selection](images/eq-strip.png)](images/eq-strip.png) |

The two pictures show alternative palettes. Each skin uses one palette for both views. The editor uses sample data. Open the EQ in the running mixer to see the live spectrum.

## Compatibility

**R30** is the ElkaSoft add-on revision. Potato versions start with **3** and Banana versions start with **2**. Check both when moving between PCs or rolling back.

| Installed mixer | Public R30 support |
| --- | --- |
| **Potato x64 3.1.3.4** | Full RT and Reworked. The most recent build tested live for this release line. |
| **Potato x64 3.1.3.3 and 3.1.3.2** | Full RT and Reworked. Updated remotes can read cassette position and duration directly from VoiceMeeter, as on 3.1.3.4. |
| **Potato x64 3.1.3.1 and 3.1.3.0** | RT, EQ, Audio Map and Reworked remain supported. These mixers lack native cassette timing. The remote needs the RTREC compatibility feed for position and duration. |
| **Banana x64 2.1.3.4 and 2.1.3.0** | Banana skins, Audio Map, 15-band **bus** EQ and real RTA. Inputs retain their native tone controls. Folding and FX Host lists are Potato features. |
| **Standard and other Banana builds** | Post-fader meters through the public Remote API. The full Potato feature set is specific to Potato. |
| **Other Potato builds** | Unverified. The launcher checks compatibility at startup. If it reports a mismatch, use the original shortcut until a matching update is available. |

**Going back to an older editor?** Save a copy of your skin first. Earlier releases can miss newer settings. For example, R10 predates support for Potato 3.1.3.4, and R11 predates EQ colors. Keep the R30 editor and launcher together. [Read the rollback notes](GUIDE.md#updates-and-rollback).

## Get more out of Reworked

- [Make your first skin and customize a single fader](GUIDE.md#make-your-first-skin)
- [Set EQ colors, load presets and read the live spectrum](GUIDE.md#eq-colors-and-presets)
- [Route an app and adjust the mixer layout](GUIDE.md#audio-map-and-layout)
- [Connect an Android or P4 remote over Wi-Fi](GUIDE.md#wi-fi-remotes)
- [Troubleshoot the editor, launcher or remote](GUIDE.md#troubleshooting) · [Report a problem](https://github.com/torment78/Potato-Reworked-Skin-Studio/issues/new)

## Share the project

[Community image · 1280 × 640 · 233 KB](images/skin-studio-community.jpg) · [Wide banner · 2172 × 724 · 395 KB](images/skin-studio-header.jpg)

## Verify your download

Download **[Potato-Reworked-0.7.0-preview.4-public-r30-Setup.exe](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r30/Potato-Reworked-0.7.0-preview.4-public-r30-Setup.exe)** (50.3 MiB). In Windows, right-click the file and open **Properties → Digital Signatures → Details** to check the signature. The SHA-256 of this signed installer is

```text
018a7a0c10bf12645345abe2d2c781c656a7d9ef23e4088b48a5d09af88ac81d
```

The **Setup.exe** is the only installer asset. GitHub’s automatic **Source code** archives contain this guide and its images. They contain no application source or installer.

---

Potato Reworked Skin Studio is an independent ElkaSoft add-on. VoiceMeeter is a VB-Audio product and requires its own installation and license. Setup includes no VoiceMeeter executable or driver and leaves the original installation, activation and FX Host untouched.
