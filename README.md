# Razer Sensa HD Haptics plugin for Audiokinetic Wwise

Design and ship haptics for Razer Sensa HD devices from your Wwise project.

**You don't need any source code.** The plugin is a ready-to-install package on the Releases page.

## Download

1. Open the [latest release](https://github.com/WyvrnOfficial/Razer-Sensa-HD-Haptics-Wwise/releases/latest).
2. Under **Assets**, download `RazerSensaHDHaptics_v<version>.zip`.

Don't download **Source code (zip / tar.gz)**. GitHub adds those automatically, and they don't contain the plugin.

## Requirements

- Windows x64
- Wwise 2025.1.6 or newer for HD Haptics (2025.1.5 supports rumble only)
- Audiokinetic's **Motion** plug-in. A Wwise Motion license is required to generate SoundBanks or ship a product.
- To feel it: Razer Synapse 4 with the Chroma module, and a Sensa HD device

## Install

1. Unzip the download and keep all the files together.
2. In the Audiokinetic Launcher, open the **Wwise** tab, pick your Wwise version and open **Plug-ins**.
3. If an older Sensa plugin is listed, uninstall it first.
4. Click **Add from directory** and select the unzipped `RazerSensaHDHaptics_v<version>` folder (the one with `bundle.json`).
5. Check **Razer Sensa HD Haptics Plugin** and **Motion**, then click **Modify**.

## First haptic

1. In your project, right-click **Devices > Factory Motion** and choose **New Child > Razer Sensa**.
2. Set the audio device of **Motion Factory Bus** to `Razer_Sensa`, and route your haptic sounds to that bus.
3. On the source, set **Actuator Configuration** to **Generic Haptics 2-Channel** (not "Generic 2-Channel").
4. Play a `.haptic` clip with the **Haptic Clip Player** source for HD haptics, or a `.wav` file for rumble-style feedback.

## In a game engine (Unreal, Unity, C++)

1. Add Wwise to your project with the exact same Wwise version you author in.
2. Register the output at game startup with `AddOutput` and the ShareSet `Razer_Sensa`. Wwise does not create it for you.
3. Generate SoundBanks for Windows.

If the engine can't load the plugin (`Could not find plug-in dynamic library: Razer_Sensa` in Unity, `Sound could not find a path to an output device` in Unreal), copy `Razer_Sensa.dll` into your project by hand. You'll find it in your Wwise install under `SDK\x64_vc170\`.

| Copy from | To (Unreal) |
|---|---|
| `Release\bin\` | `<Project>\Plugins\WwiseSoundEngine\ThirdParty\x64_vc170\Release\bin\` |
| `Release\bin\` (there is no Profile build) | `<Project>\Plugins\WwiseSoundEngine\ThirdParty\x64_vc170\Profile\bin\` |
| `Debug\bin\` | `<Project>\Plugins\WwiseSoundEngine\ThirdParty\x64_vc170\Debug\bin\` |

For **Unity**, copy the `Release\bin\` file to `<Project>\Assets\Wwise\API\Runtime\Plugins\Windows\x86_64\DSP\`.

Then restart the editor.

## Full documentation

- [Plugin guide](https://doc.wyvrn.com/docs/interhaptics-sdk/razer-sensa-hd-haptics-wwise/)
- [Game engine integration](https://doc.wyvrn.com/docs/interhaptics-sdk/razer-sensa-hd-haptics-wwise/game-engine-integration/)

## License

See [wyvrn.com/eula](https://www.wyvrn.com/eula).
