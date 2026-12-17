<div align="center">

# DayZ Stutter Fix

**Eliminate frame drops, clear shader cache and optimize configs for stable FPS.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Optimizer-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

<img src="DayZ.png" alt="DayZ optimization dashboard" width="100%">

You push into a new chunk of terrain and the game freezes for two seconds. Your character stands still while the world loads, making you an easy target for any camper with a rifle. This tool stops those micro-freezes by managing how DayZ handles memory and shaders.

It does not magic away bad hardware. It ensures your hardware is not fighting itself. You get consistent frame times instead of wild spikes. The difference between 40 FPS steady and 60 FPS dropping to 15 is playability.

## 🚀 Quick start

1. Get the archive from the Download section at the bottom of this page.
2. Extract the entire folder to your desktop or a dedicated tools directory.
3. Close DayZ completely. Right-click `Install.exe` and select "Run as administrator".
4. Click "Apply Fixes" and let the tool restart your game client.

No compiler. No driver. No source code to build.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" and "Run anyway" or add the folder to your antivirus exclusions. The tool writes to game config files, which triggers heuristic scans.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64). It is required for the configuration parser.
*   **Close Overlays:** Discord, MSI Afterburner and RivaTuner statistics can conflict with the overlay hook. Disable them during the initial setup to ensure settings apply correctly.
*   **Window Mode:** Use Borderless Windowed mode in DayZ video settings. Fullscreen exclusive often bypasses the optimizer's memory management hooks.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🧹 Shader Cache Clear | Deletes corrupted DX11 cache files that cause 2-5 second freezes on new terrain. |
| ⚙️ Config Tuning | Sets `maxFPS` to match your monitor and disables unnecessary post-processing effects. |
| 🛑 Background Killer | Suspends non-essential processes like Chrome tabs and updaters while DayZ is active. |
| 💾 Memory Flush | Forces garbage collection every 15 minutes to prevent RAM bloating over long sessions. |
| 📉 Input Lag Reduction | Disables mouse acceleration and raw input buffering for 1:1 movement response. |
| 🔄 Auto-Restart | Restarts the game client if it detects a crash loop or unresponsive state. |

## ⚙️ Settings that matter

*   **Shader Cache Size:** Set to 2048 MB. Default is often too small for large maps like Livonia, causing constant rewriting of cache files.
*   **Background Priority:** Set DayZ process to "High". Do not use "Realtime" as it can starve audio drivers and cause crackling.
*   **Memory Limit:** Cap the game at 80% of your total physical RAM. If you have 16 GB, limit DayZ to 12 GB to leave room for Windows and Discord.
*   **V-Sync:** Force off in the tool. Let your GPU run free. Use an FPS cap instead to prevent tearing without the input delay of V-Sync.

## 🙋 Who it's for

*   **The Mid-Range Player:** You have a GTX 1060 or RX 580. You can run the game, but new areas stutter hard. This smooths out the loading hitches.
*   **The Long-Session Grinder:** You play for 4+ hours. RAM usage creeps up until the game becomes sluggish. The memory flush keeps performance flat.
*   **The Competitive Survivor:** You need every millisecond of input latency removed. You cannot afford a frame drop when peeking a corner.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 |
| **Runtime** | .NET 6.0 Desktop Runtime |
| **Rights** | Administrator access (required to modify process priority and write to Program Files) |
| **Anti-Cheat** | Works alongside BattlEye. User-space only. No memory injection. |
| **Disk** | 50 MB free space for the tool and temporary cache backups |

## 💡 Tips

*   **Verify Files First:** Run the Steam/Epic verify integrity check before using the tool. Corrupt game files look like stutter but are actually missing assets.
*   **SSD is Mandatory:** If you are running DayZ on an HDD, no software fix will help. Move the game to an SSD. This tool optimizes read/write patterns, but it cannot speed up physical disk heads.
*   **Update GPU Drivers:** Clean install your graphics drivers. Old shaders conflict with the cache clearer. Use DDU if you have persistent issues.
*   **Monitor Temps:** Thermal throttling looks like stutter. If your CPU hits 90°C, it slows down. This tool cannot fix overheating. Clean your dust filters.

> Anti-cheat systems change. BattlEye monitors for unusual process manipulation. This tool uses standard Windows API calls for priority and file management. It is safe, but keep settings conservative. Test on an account you can afford to lose if you modify core DLLs (which this tool does not do).

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
No. This tool does not inject code into the game process. It modifies local configuration files and manages Windows process priorities. These are standard operating system functions. It does not touch game memory or network packets.
</details>

<details>
<summary>Why does Defender flag it?</summary>
Because it modifies files in the game directory and changes process priorities. Heuristic scanners see this as suspicious behavior. It is a false positive. Add the folder to your exclusions.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. To set process priority to "High" and to delete protected shader cache files in the AppData folder, administrator privileges are required. Without them, the tool runs in read-only mode.
</details>

<details>
<summary>Does it survive a game update?</summary>
Mostly. Game updates often reset `user.cfg` and `video.cfg`. The tool detects this on launch and offers to re-apply your saved profile. Shader cache must be cleared after every major update anyway.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. The `profiles` folder contains JSON files. You can create one for "Low End PC" and one for "High End PC". Switch between them in the dropdown menu.
</details>

<details>
<summary>Where are configs stored?</summary>
In the `config` subfolder of the tool directory. Backups of your original DayZ configs are saved in `backups` with a timestamp. You can restore them manually if needed.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as administrator. Check if another tool (like MSI Afterburner) is locking the config files. |
| **Game crashes on startup** | Restore the original config from the `backups` folder. Your GPU driver may be incompatible with the forced DX11 settings. |
| **Stutter persists** | You are likely thermal throttling or hitting an HDD bottleneck. Check Task Manager for 100% disk usage or CPU temps over 85°C. |

## 📥 Download

1. Click the link below to get the latest build archive.
2. Extract it to a folder on your PC.
3. Run `DayZOptimizer.exe`.

👉 **[Get the latest build](https://dayz.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Bohemia Interactive.
