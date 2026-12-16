![Potato Reworked Skin Studio for VoiceMeeter by ElkaSoft](images/skin-studio-header.jpg)

# Potato Reworked Skin Studio

**ElkaSoft · Public R13 · Windows x64 · Preview 4**

Open a 15-band EQ from a strip or bus, trace an app through the Audio Map, and see the live spectrum on a compatible Wi-Fi remote. Choose **RT only** to keep Potato’s familiar appearance, or **RT + Reworked** to design your own mixer and EQ.

**[Download the signed R13 installer for Windows x64 ↗](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r13/Potato-Reworked-0.7.0-preview.4-public-r13-Setup.exe)** · [Release notes](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/tag/v0.7.0-preview.4-r13) · [User guide](GUIDE.md) · [Compatibility](#compatibility)

[![Potato Reworked Skin Studio showing the mixer preview, blue background, mint strip faders and blue bus faders](images/skin-studio.png)](images/skin-studio.png)

*An example skin in the Public R12 editor. Click any screenshot to see it at full size.*

> Special thanks to **[MKX (@emkaix)](https://github.com/emkaix)** for [VoiceMeeter Chroma](https://github.com/emkaix/voicemeeter-chroma). Seeing how he brought custom themes to VoiceMeeter sparked the idea for Potato Reworked Skin Studio. His work was instrumental in getting this project started.

## First launch

1. **Install VoiceMeeter first.** For the full experience, use [VoiceMeeter Potato x64 from VB-Audio](https://vb-audio.com/Voicemeeter/potato.htm) and check the [supported versions](#compatibility). Save your mixer settings and close the mixer and editor before running Setup.
2. **Run [Public R13 Setup](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r13/Potato-Reworked-0.7.0-preview.4-public-r13-Setup.exe).** Choose a mode below. You can rerun the same installer later to switch.
3. **Start the matching shortcut** from the Windows Start menu. The original VoiceMeeter shortcut still opens the original mixer.
4. **Check the result.** Right-click a hardware strip or bus **EQ** to open the 15-band EQ. Click the **Windows Audio Map** button beside VBAN to open the routing graph.

| Setup choice | Start menu shortcut | What you get on supported Potato builds |
| --- | --- | --- |
| **RT only** | **VoiceMeeter Potato RT** | Original mixer appearance, 15-band EQ, Audio Map, real-time analyzer (RTA), post-fader meters and remote feedback |
| **RT + Reworked** | **VoiceMeeter Reworked** | All RT features plus saved skins, EQ colors, folding and 70–100% mixer size. Open **Potato Skin Editor** to design a skin. |

**New to the editor?** Start **VoiceMeeter Reworked** and leave its main window visible for a few seconds so it can collect the graphics from your installation. Open **Potato Skin Editor**, try a background color, then choose **Save as…** and **Use this skin**. Applying a skin can briefly restart audio. [Walk through your first skin →](GUIDE.md#make-your-first-skin)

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

**R13** is the ElkaSoft add-on revision. **3.1.3.x** is the installed VoiceMeeter Potato version. Check both when moving between PCs or rolling back.

| Installed mixer | Public R13 support |
| --- | --- |
| **Potato x64 3.1.3.4** | Full RT and Reworked. The most recent build tested live for this release line. |
| **Potato x64 3.1.3.3 and 3.1.3.2** | Full RT and Reworked. Updated remotes can read cassette position and duration directly from VoiceMeeter, as on 3.1.3.4. |
| **Potato x64 3.1.3.1 and 3.1.3.0** | RT, EQ, Audio Map and Reworked remain supported. These mixers lack native cassette timing. The remote needs the RTREC compatibility feed for position and duration. |
| **Banana x64 2.1.3.0** | Banana RT with Audio Map, 15-band **bus** EQ, RTA and remote feedback. No Potato strip EQ, skins or folding. |
| **Standard and other Banana builds** | Post-fader meters through the public Remote API. The full Potato feature set is specific to Potato. |
| **Other Potato builds** | Unverified. The launcher checks compatibility at startup. If it reports a mismatch, use the original shortcut until a matching update is available. |

**Going back to an older editor?** Save a copy of your skin first. Earlier releases can miss newer settings. For example, R10 predates support for Potato 3.1.3.4, and R11 predates EQ colors. Keep the R13 editor and launcher together. [Read the rollback notes](GUIDE.md#updates-and-rollback).

## Get more out of Reworked

- [Make your first skin and customize a single fader](GUIDE.md#make-your-first-skin)
- [Set EQ colors, load presets and read the live spectrum](GUIDE.md#eq-colors-and-presets)
- [Route an app and adjust the mixer layout](GUIDE.md#audio-map-and-layout)
- [Connect an Android or P4 remote over Wi-Fi](GUIDE.md#wi-fi-remotes)
- [Troubleshoot the editor, launcher or remote](GUIDE.md#troubleshooting) · [Report a problem](https://github.com/torment78/Potato-Reworked-Skin-Studio/issues/new)

## Share the project

[Community image · 1280 × 640 · 233 KB](images/skin-studio-community.jpg) · [Wide banner · 2172 × 724 · 395 KB](images/skin-studio-header.jpg)

## Verify your download

Download **[Potato-Reworked-0.7.0-preview.4-public-r13-Setup.exe](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r13/Potato-Reworked-0.7.0-preview.4-public-r13-Setup.exe)** (50.0 MiB). In Windows, right-click the file and open **Properties → Digital Signatures → Details** to check the signature. The SHA-256 of this signed installer is

```text
bec7f47d52f1a40bcec30e87507aaab1af8786bc1d101017d1961910c79d90c9
```

The **Setup.exe** is the only installer asset. GitHub’s automatic **Source code** archives contain this guide and its images. They contain no application source or installer.

---

Potato Reworked Skin Studio is an independent ElkaSoft add-on. VoiceMeeter is a VB-Audio product and requires its own installation and license. Setup includes no VoiceMeeter executable or driver and leaves the original installation, activation and FX Host untouched.
