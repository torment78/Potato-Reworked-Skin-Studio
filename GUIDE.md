# Using Potato Reworked Skin Studio

[Overview and compatibility](README.md#compatibility) · [Download Public R30](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/download/v0.7.0-preview.4-r30/Potato-Reworked-0.7.0-preview.4-public-r30-Setup.exe) · [Troubleshooting](#troubleshooting)

## Install and choose a launcher

1. Install VoiceMeeter on Windows x64 and confirm that the normal mixer can play audio. Save your mixer configuration. Close VoiceMeeter and the editor, including any editor minimized to the system tray.
2. Download the **Setup.exe** from [the R30 release](https://github.com/torment78/Potato-Reworked-Skin-Studio/releases/tag/v0.7.0-preview.4-r30). Check the [signature and checksum](README.md#verify-your-download). Run Setup.
3. Select **Potato and Banana RT + Reworked with the shared editor** for the skin editor, or **RT only (native mixer appearance)** for the audio tools alone. Finish Setup. It leaves launching the mixer to you.
4. Search the Start menu for the shortcut you want. Run one mixer at a time. The add-on uses your real mixer devices and settings, so changes to EQ, gain and routing affect live audio.

| Shortcut | When to use it |
| --- | --- |
| **VoiceMeeter Potato Reworked** | Start Potato with RT, your selected skin and layout. A skin is optional. |
| **VoiceMeeter Reworked Editor** | Choose Potato or Banana at the top. The editor remembers the last tab. |
| **VoiceMeeter Banana Reworked** | Start Banana with RT and its own saved skin. |
| **VoiceMeeter Potato RT**, **VoiceMeeter Banana RT**, **VoiceMeeter Standard RT** | Select a specific installed edition. [Feature support varies by edition.](README.md#compatibility) |
| **Original VB-Audio shortcut** | Start the unmodified mixer without the add-on. |

On a fresh installation, the default folder is `%LOCALAPPDATA%\Programs\ElkaSoft\VoiceMeeter RT`. Upgrades reuse the previous installation folder and Start menu group, which may still have the older Skin Studio name.

## Banana skins

1. Start **VoiceMeeter Banana Reworked** at 100% with both banks visible. Open **VoiceMeeter Reworked Editor → Banana**. **From Banana** refreshes the local preview. It can include labels, fader positions and meter levels. That image stays on your PC.
2. Use **Mixer colors** for a shared palette or individual sections. For PNG heads, open the strip or bus fader and choose All or a single channel. You can also edit names, buttons, meters and rotaries.
3. Use **Save as** to keep a project and **Use this skin** to apply it to a running Banana Reworked session. Popups keep their original appearance. The 15-band EQ is available on buses. Banana inputs retain their own tone controls.

### Banana layout and side panel

- Click the top arrow to hide or restore the inputs. The lower arrow hides or restores the master buses and recorder. Drag either arrow up or down to reposition both. Folding leaves the audio settings unchanged.
- With buses hidden, use A1–A3 on the right to select devices. The panel also contains Help, minimize, close, Menu, VBAN and Audio Map. **FX Host** brings the running app forward. The button disappears when the host is unavailable.
- Hold **Ctrl** and right-click the header, or press **Ctrl+Shift+L**. Choose 70–100% in 5% steps, show or hide the arrows, or restore the full layout. Banana remembers its layout separately from Potato.
- In the editor, choose **Mixer header → Collapse controls**. Set the face, outline and arrow for each button in its shown and hidden states. Set **Side panel** and **Output labels** separately. **Follow mixer background** clears the panel override.
- For optional live plug-in lists, run FX Host Reworked with the Banana profile. In the Banana editor choose **FX Host chains**, enable the lists, choose Normal or Large, then apply the skin. Scroll a list with the wheel. Right-click to reveal the original controls.

### Potato channel backgrounds

Choose **Potato → Mixer parts → Mixer colors**, then click an input or bus in the preview. Choose a color or type a hex value and press Enter. **Use mixer background** resets just that channel. Separate image layers remain visible. On a Large virtual input, right-click anywhere on **Apps** for the application list.

Before going back to an older build, back up your projects. R15 cannot read the detailed Banana format. Earlier builds may discard new color settings. Keep a project saved by the older editor so you can reopen and apply it after a downgrade.

## Folded side panel

1. In **RT + Reworked**, open your Potato or Banana skin. If you may return to R21 or earlier, use **Save as** to keep a separate copy before editing folded boundaries.
2. Under **Mixer header → Collapse controls**, set **Side panel** and **Output labels**. Buttons with no custom face use the panel background. Choose **Follow mixer background** to clear the panel color.
3. Open **Boundaries → Folded side panel**. Click a control in the panel on the right to zoom in. **Fit mixer** shows the whole folded view. The FX Host and Potato MIDI Pickup checkboxes show examples in this preview only.
4. Drag the orange box or its edges to adjust coverage. For an irregular shape, choose **Trace outline**, mark at least three points and choose **Apply trace**. **Reset box** clears the selected adjustment. These edits leave the open header unchanged.
5. Choose **Done**, **Save** and **Use this skin**. Hide and restore the master buses to check both layouts. The mixer hides unavailable tools, including their outlines.

## Control boundaries

Use this when a button color misses an edge or spills onto another control. The box sets which pixels get recolored. The mixer control stays in place.

1. Choose **RT + Reworked** during setup. In **VoiceMeeter Reworked Editor**, open the Potato or Banana tab and your skin. If Banana needs a preview, choose **From Banana** with the full mixer visible at 100%.
2. Select **Boundaries** on the bottom toolbar. Choose a control and an instance, such as A1 on IN2. Drag the orange box or resize it by an edge or corner. The arrow buttons move it one pixel. **Apply box adjustments to every instance** repeats the adjustment across that control.
3. For a shaped button, choose **Trace outline on preview**. Click at least three points, drag a point to refine it and choose **Apply trace**. Scroll to zoom and right-drag to pan. A trace applies to the selected instance. Controls marked **Box coverage only** use a rectangular area.
4. Choose **Save** to keep the adjustments with the project and **Use this skin** to update the mixer. To undo a single control's coverage, clear the all-instances checkbox and choose **Reset selected boundary**.

Save a backup before opening your project in an older Public editor. R20 and earlier may discard boundary adjustments when saving.

## Make your first skin

Start **VoiceMeeter Potato Reworked**. Keep the full mixer visible for a few seconds so that Reworked can prepare clean artwork from your local Potato installation. Then open **VoiceMeeter Reworked Editor**.

If the preview asks for artwork, choose **Prepare mixer artwork** and follow the prompt. If you already have a complete set, use **Locate artwork…** and select your local `Originals-3.1.3.0` folder. That folder name is shared by the supported Potato versions.

1. Select **New stock skin** to start fresh, or **Open skin…** to import an existing `.potatoskin.json` project.
2. Under **Mixer parts → Background**, choose a color or an image. The color sits behind the image. With a fully opaque image, remove the image to see the plain color.
3. Scroll over the mixer to zoom, drag with the middle or right mouse button to pan, and choose **Fit** to return to the full preview. Click a control in the preview or choose its section on the left.
4. Choose **Save as…** to keep a named project. **Save** updates the project and prepares the selected skin for the next Reworked launch. **Use this skin** saves the selection and applies it through Reworked. If prompted to restart, wait for a break in playback or recording.
5. To return to a saved design, choose **Open skin…** and **Use this skin**. To keep the design but run without it, close the mixer and use **VoiceMeeter Potato RT**.

### Neon lights

1. Open your Potato or Banana project in **RT + Reworked**. Choose **Boundaries → Neon outline → Pick control**. Click a button or label to mark it. The cyan boxes and names under the preview show your selection.
2. Hold **Ctrl** and click to add or remove controls. To light the same route on every input, mark an A1 button and choose **All A1**.
3. Set **On** and **Off** separately. Try **Follow color** when on and **No glow** when off. **Custom color** lets a gray button cast a red glow. Compare the states with **Preview on** and **Preview off**.
4. Adjust blur radius, strength and line width. **Apply** updates the selected lights and keeps the window open. **Clear** removes the selection. **Delete** removes the selected lights.
5. For faders, make a separate selection and choose **Head halo** or **Rail halo**. Choose **Fixed color** or use **Follow gradient** with a [fader gradient](#fader-gradients).
6. For your own outline, choose **New line** and click to place points. Drag points to adjust them. Ctrl-click either endpoint to close a loop. Set line width to zero for a soft halo. Use the mouse wheel to zoom and right-drag to pan.
7. Choose **Apply → Done**, save a copy of the project and choose **Use this skin**. Use the matching R30 mixer and editor. Older versions may lose neon settings when saving.

### Fader head and rail halos

1. In the Reworked editor, select a fader and open **Colors and rail → Neon outline**.
2. Click the head in the preview to select **Head halo**. Click the track above or below it to select **Rail halo**.
3. Ctrl-click additional faders to edit them together. Check the channel names beneath the preview.
4. Choose **Fixed color**, or enable a fader gradient and choose **Follow gradient**. Adjust the blur radius and strength, then click **Apply**.
5. Choose **Done**, save the project and select **Use this skin**. Reapply an older skin in R30 to refresh its halo artwork.

### Panning and cassette colors

**Audio Map in Potato and Banana** · Select a card or cable. Hold the mouse wheel down and drag to move the view, even if you start over a cable or socket. Release to keep the new view, or press Esc during the drag to cancel. Scroll the wheel to zoom.

**Cassette in Potato** · Open **Recorder → Playback display → Playback progress bar**. Choose **Played portion**, **Remaining portion** or **Time text**. Set any combination and choose **Use this skin**. Unset colors keep their original appearance.

### Pad and EQ glow

1. In the Reworked editor, choose **Boundaries → Neon outline → Pick control**. Click an IntelliPan or virtual XY pad.
2. Choose **Grid / artwork** and **Follow color**, then click **Apply**. Try 100% strength, a 32 px radius and a line width of 1. Turn down the radius to keep the light close to the grid.
3. Select **Pad text** or **XY dot** to adjust each separately. Choose **No glow** on the dot to keep it sharp, even when **All parts** is lit.
4. Click a virtual EQ knob. Choose **Ring**, **Pointer dot** or **Value digits**. Set **Off glow** to **Follow color** if the ring should stay lit at zero gain. Click **Apply** for each change.
5. Preview both states, then select **Done**. Save a copy and choose **Use this skin**. Use the matching R30 editor and mixer. Older editors can lose the separate glow settings when saving.

### Fader gradients

1. In **RT + Reworked**, open your Potato or Banana skin. Click a strip or bus fader and select **Colors and rail**.
2. Choose **All** to set the group default, or select one channel for its own colors. **Use group colors** clears that channel’s color override and keeps its PNG.
3. Turn on **Gradient by position** and choose **Edit gradient**. Drag the preview fader. The percentages measure travel from bottom to top, so the color stays put when only the audio level changes.
4. Edit a stop’s position or color. To add one, move the preview between stops and select **Add stop**. You can type a hex code such as `#16E77C` into a color box and press **Enter**. Choose **Apply gradient** when the preview looks right.
5. Under **PNG / shape**, select **Keep PNG colors** to leave the icon in its original colors while the rail changes. Clear it to let the icon follow the gradient.
6. Choose **Save** and **Use this skin**. If you also use R22 or earlier, keep a separate copy of your project. Older editors may discard gradient settings when saving.

### Give one fader its own head

[![Strip fader options, individual channel buttons and example normal and positive gain previews](images/fader-heads.png)](images/fader-heads.png)

Click the fader head and open **PNG / shape**. Select **All** for the group or choose one target, for example **IN2**. Select a shape or import a transparent PNG. **Use group head** removes an individual override.

| Head | PNG size |
| --- | --- |
| Hardware and virtual strips | 48 × 48 pixels |
| Master buses | 40 × 40 pixels |

Use **Save head template…** and **Save rail guide…** for alignment. For a theme-colored head, use white for highlights, black for the inside and transparency around the outside. For a full-color icon, select **Keep PNG colors**. Adjust **Gain text Y (px)** to keep the number clear of the artwork.

Under **Colors and rail**, choose shared normal and positive outlines and fills, the gain text and the names along the rails. For repeated controls such as Mute, select **All** or a specific channel where offered. Set the active and inactive colors separately.

### Meters and recorder

Open **VU meters and limiters**, choose **Strips**, **Virtual** or **Buses**, then select **VU** or **Limiter**. VU options include **Squares** or **Solid**, a stock dark track or **Image + outlines**, and the border color. With the image track, try **Bright** outlines on a dark image or **Dark** outlines on a light image.

Under **Recorder**, use **Tape display** for the file and time display, **Playback display** for the progress bar and destination, and **Transport** for controls. These color settings affect the display. They do not start playback or recording.

## FX Host chains

Choose **RT + Reworked** for Potato. FX Host Reworked is a separate app. Run it with the Potato profile under the same Windows user and elevation as the mixer. You can design buttons while it is closed.

1. In **VoiceMeeter Reworked Editor**, choose **Mixer parts → Special button → Place FX Host Chain**. Click anywhere in the preview. Pick **Strip → AUX**, for example, and type **Music FX**. A blank caption uses the target name.
2. Drag the center to move the button. Drag its edges or corners to resize. Set the face, outline and caption colors. Try **Duplicate**, then select **Bus → A1** on the copy. The first button still opens AUX. Use **Undo** to reverse a change.
3. For optional live lists, choose **Mixer parts → FX Host chains → Show live FX Host chains**. On IN1–IN5, choose **Normal** for six rows or **Large** for ten. Large hides the Comp, Gate and Denoiser controls and leaves their audio settings unchanged. Standalone buttons also work with live lists off.
4. **Save** and choose **Use this skin**. A button opens or focuses its assigned chain, including empty chains. FX Host also opens directly linked sidechain partners.
5. Roll the mouse wheel over a list to scroll it independently. The thin bar shows your position. Click a **VST name** to open that instance alone. Click the **FX Host** heading to see the whole chain. Hover for connection details. Right-click the list to use the original controls temporarily.

If the host disconnects, the original controls return and standalone buttons dim. They reconnect automatically. If a list works but plug-in clicks do nothing, use a newer FX Host Reworked build with **openEditor** support. Failed or missing plug-ins cannot open. Keep a backup before downgrading. R12 and earlier lack these controls and can drop the new settings if you resave a project.

## EQ colors and presets

### Match the EQ to a skin

1. In the editor, choose **Mixer parts → EQ colors…**.
2. Pick **Original** for the classic EQ, **Mixer** to follow the background and button colors, or **Custom** to set individual colors. **Copy mixer colors** is a starting point for a custom palette.
3. Switch between **Panel**, **Controls** and **Graph**. Try contrasting the **RTA bars** with the **Total EQ curve**. **Reset group** restores the current group’s original colors.
4. Check **Strip · 2 ch** and **Bus · 8 ch**. Both use the same palette. Select **Apply to skin**, then **Save** or **Use this skin**.

[![Custom EQ graph colors with separate swatches for the spectrum, grid and curves](images/eq-strip.png)](images/eq-strip.png)

The editor shows a sample spectrum so you can work in silence. To read real audio, open the EQ in the running mixer. **RT only** always uses the original EQ palette.

### Adjust audio in the mixer

Right-click **EQ** on a Potato hardware input or bus. Check the name at the top before editing. Choose **All** or a channel, then select an A/B bank and a band. Drag a point or use **Frequency**, **Gain** and **Q**. The **Scale** menu changes the display range without changing the gain.

The moving bars show the post-EQ frequency spectrum. The curve shows the EQ response. A post-fader VU meter measures the combined signal at a different point, so its peak can differ from an individual frequency bar.

[![Mixer palette on an eight-channel bus with all 15 band controls](images/eq-bus.png)](images/eq-bus.png)

Each supported strip or bus has **five preset slots**. Use **Presets → Save current** to save a starting point. Select a spare slot before **Load file…** because loading a valid TXT or XML file stores it there and applies it immediately. **Use preset** recalls a slot for the selected channel or channels in the current bank. **Export file…** writes the selected slot to disk.

Single-channel presets can apply across channels. A multichannel file must match the target’s channel count. Unused bands are turned off. Keep an **Elka RT 15-band XML** export to retain the extended settings. The stock six-band VoiceMeeter importer cannot reproduce all 15 bands.

## Audio Map and layout

Click **Windows Audio Map** next to VBAN. Select an application, device, strip or bus to trace its connections. Drag an editable cable to another compatible destination, or right-click an application to return it to the Windows default. Fixed driver connections are read-only. Use **Undo** to reverse an edit and **Fit** to see the graph again.

For example, to change where a browser enters the mixer, drag the browser cable to the desired playback device. To change where that strip is heard, edit the strip’s connection to an output bus. These are separate choices.

In **VoiceMeeter Potato Reworked**, press **Ctrl + Shift + L** or hold **Ctrl** and right-click the mixer header. Enable layout preview, choose visible inputs, fold the input or bus section, or change the mixer size from **70% to 100%**. **Restore full layout** keeps the selected percentage. Choose **100%** separately for the original size. If you move the mixer to a display with a different scaling setting, re-enable layout preview if needed.

## Wi-Fi remotes

Use an RT-compatible Android or P4 remote on the same local network. The Windows installer does not install a phone app or board firmware.

1. Start Potato through **VoiceMeeter Potato Reworked** or **VoiceMeeter Potato RT**. Enable VBAN in the mixer and connect the remote to the PC using your normal VoiceMeeter VBAN settings.
2. Keep the configured native VBAN port for that connection. The add-on uses a separate **UDP 6983** channel for compatible remote features. Use the PC’s local network address. USB is unnecessary.
3. Play audio through a known strip. A compatible remote can show **POST** meters that follow its fader. Open the EQ page for the same target to check the moving spectrum and bands 7–15.
4. If two remotes want different spectra, select the same target and channel on both, or close the first remote’s analyzer. The remote spectrum stream follows one selection at a time.

On Potato **3.1.3.2–3.1.3.4**, updated clients can receive cassette position and duration directly in native VBAN RT packet 0. On **3.1.3.0–3.1.3.1**, the client must support the **RTREC** timing fallback. Native timing alone does not establish that the add-on spectrum is connected.

## Updates and rollback

**Before changing versions**, save a named copy of the skin outside the installation folder, export important EQ presets, and save your VoiceMeeter settings. Keep those copies until you have checked the new setup.

| What changes | What to expect |
| --- | --- |
| Switching R30 between RT only and RT + Reworked | Close the mixer and editor and run Setup again. RT only removes the editor and theming components. Saved skins, artwork, EQ preferences and layout settings are preserved for later use. |
| Moving back from Potato 3.1.3.4 to another supported Potato build | Keep R30 installed. Close the mixer before switching versions and use the R30 launcher again. Native cassette timing disappears below 3.1.3.2. |
| Returning to R13 or earlier | Back up your projects first. These releases lack the shared Banana editor and scrollable FX Host lists. Open a copy in the older editor and reapply it before using that older mixer. |
| Moving back from Reworked R12 to R11 | R11 lacks the EQ palette controls. Older editors may ignore or drop unfamiliar properties when saving. Work on a copy. |
| Moving back to R10 or earlier | Support for Potato 3.1.3.4 arrived in R11. An older launcher may refuse the installed mixer, and newer projects may use features the old editor cannot display. |
| Returning to stock VoiceMeeter | Exit the add-on mixer and start the original VoiceMeeter shortcut. Original mixer settings may still reflect audio edits you made. The extra EQ bands, routing window and Reworked layout require the add-on. |

To remove the add-on, close the mixer and editor and uninstall **VoiceMeeter RT - Potato Reworked** from Windows Installed apps. The separate VB-Audio installation remains available.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Original EQ or original Audio Map opens | Close any running mixer. Start **VoiceMeeter Potato RT** or **VoiceMeeter Potato Reworked** and verify the exact mixer version. |
| No editor shortcut | Rerun Setup and select **RT + Reworked**. If the editor was minimized, click its icon in the Windows notification area. |
| Preview is blank | For Banana, show the full mixer at 100% and click **From Banana**. For Potato, let Reworked prepare the local artwork, or use **Locate artwork…** with an existing complete originals folder. |
| Preview looks right but the mixer keeps the original colors | Choose **Apply to skin** for EQ changes, then **Use this skin**. Check that the running launcher is **VoiceMeeter Potato Reworked** from the same R30 installation. |
| Incompatible mixer message | Check the [version table](README.md#compatibility). A new mixer build can require a matching add-on update even if its version number looks similar. Use the normal shortcut in the meantime. |
| The remote shows a timer but no RTA | Check the RT launcher, remote support, UDP 6983 on the local network, the selected target and whether another remote is using a different analyzer selection. |

[Open an issue](https://github.com/torment78/Potato-Reworked-Skin-Studio/issues/new) with your exact mixer edition and version, R30 mode, Windows display scaling, mixer size, steps and what happened. For remote problems include the app or firmware version. Crop screenshots to the relevant area and hide any personal names, paths or network details.

[Back to the download page](README.md)
