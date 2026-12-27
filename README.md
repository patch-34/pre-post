# patch34 Pre/Post

**See what a compressor does to a transient while you adjust the attack.** Pre/Post draws the input and output of a single effect or an entire FX chain in one dockable REAPER window. You can also compare two takes of the same loop and check what changed in peak level and loudness.

[Русская версия](README.ru.md) · [Download the Lua script](https://raw.githubusercontent.com/patch-34/pre-post/main/patch34_Pre-Post.lua) · [Changes](CHANGELOG.md)

![Pre/Post docked in REAPER. The violet waveform shows the input, green shows the output and the amber stereo strip shows the master.](docs/pre-post.png)

## Install

You need REAPER 7 and one file. The Lua script installs its own JSFX meter on first use. No SWS or ReaImGui extension is required.

### ReaPack

1. In **Extensions → ReaPack → Import repositories**, paste the [Patch34 Scripts index](https://raw.githubusercontent.com/patch-34/patch34-reapack/main/index.xml).

   `https://raw.githubusercontent.com/patch-34/patch34-reapack/main/index.xml`

2. If you already have the repository, run **Synchronize packages** instead.
3. In **Browse packages**, search for **Pre/Post**, mark it for installation and click **Apply**.
4. Open **Actions → Show action list**, select the Main section and run **patch34 Pre/Post**.

### Manual installation

1. Save [patch34_Pre-Post.lua](patch34_Pre-Post.lua) in a permanent location, such as the Scripts folder inside your REAPER resource directory. On GitHub, use **Download raw file**.
2. Open **Actions → Show action list → New action → Load ReaScript** in the Main section and select the file.
3. Run **patch34 Pre/Post**. Choose a track on the left or enable **Follow selection**.

Upgrading from Loop Scope 0.7? Close the old window first. Load the renamed script once and reassign any shortcut or toolbar button to the new action. Your display preferences carry over.

## Try it on a compressor

1. Loop a phrase with a sharp consonant or a drum hit. Start playback at normal speed.
2. Choose **Before / After**, open **Full FX chain** and pick the compressor. Use **Open FX** to bring up its controls.
3. Select **Overlay**. Violet is the signal going in. Green is the signal coming out. Try a longer attack and watch how much of the initial peak comes through.
4. For a repeatable comparison, select **Compare passes** and let one complete loop become A. Adjust the compressor and let another full pass play with the new settings. B shows the output as the loop runs. The B meters describe the last completed pass. **Use B as A** sets that pass as the new reference.

A level difference includes makeup gain and any other processing inside your selection. It does not measure a compressor’s internal gain reduction.

## Controls

| Control | What it does |
| --- | --- |
| Tracks · Dock | Hide or restore the track list. Dock or float the window. |
| Follow selection | Follow the selected track in REAPER. Choosing a track manually turns following off. |
| Split · Overlay · Stereo | Stack or superimpose waveforms. Stereo separates L and R. LUFS still uses the pair. |
| + Master | Show the full mix after master FX. This independent live strip starts in stereo. Click its header to toggle L/R. |
| History · × · dB | Select 0.1–30 seconds of history, zoom in time or change the display gain in 6 dB steps. Scroll over the graph to zoom and drag to pan. |
| Match view | Align the displayed RMS levels to compare shape. Audio and numerical readings stay unchanged. |
| Freeze · Resume | Hold the view and pause following while playback continues. |
| … | Access extra controls and commands hidden in smaller layouts. Right-click also opens this menu. |

## Project files and limits

Pre/Post adds temporary pass-through meters to the track’s FX chain. Closing the window or using **Clear selection** removes the active meters. **Saving while monitoring also saves those meters in the project.** To keep the project portable, clear the selection before saving. To remove recognized meters from an earlier session, close older windows and use **… → Review saved FX**. Check the list before you confirm.

- The monitor reads channels 1/2 in the main track or master FX chain. Use serial FX. Parallel branches and individual processors inside containers cannot be isolated.
- Compare passes uses the selected output. Set a 0.05–30 second loop, enable repeat and use normal playback speed. Allow at least 400 ms for integrated loudness and 3 seconds for a full short-term window.
- Peaks are sample peaks in dBFS. Use the LUFS readings for comparison during editing. For delivery, check your final render with a dedicated loudness and true-peak meter.
