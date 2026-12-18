# AI Companion

**Your AI. Your stories. Your freedom.**

AI Companion is a free, local-first Windows application for AI roleplay, personal AI characters and interactive storytelling. It is designed for people looking for a self-hosted alternative to services such as Character.AI and AI Dungeon: an experience built around your own AI models, your creativity and your control.

**v0.9.6 · Public Beta · Windows x64**

**[Download AI Companion](https://github.com/ACon04/AI-Companion-Releases/releases)** · **[Join our Discord community](https://discord.gg/rd6gvZf5zX)** · **[Installation guide](#first-time-installation)** · **[Support development (optional)](https://ko-fi.com/trashboxart)**

![AI Companion home screen showing Companion, Roleplay and Adventure](03-home.webp)

## Why AI Companion exists

AI Companion began with a love of AI roleplay and interactive storytelling, and a belief that these experiences should be accessible without mandatory subscriptions. Many people already have computers capable of running their own language models. Our goal is to make that option easier to understand, configure and enjoy.

AI Companion is not a new language model. It is a purpose-built application that connects to Ollama and supplies the selected model with character definitions, writing instructions, relevant story cards and conversation context. It organizes the experience into three dedicated modes, with tools for creation, customization and immersion.

- **Creative freedom:** Choose compatible local models, write your own characters and scenarios, and configure context length to suit your hardware and the model.
- **Accessibility:** No required AI Companion subscription, paid context upgrades or donations. Official feature updates are intended to remain free.
- **Privacy by design:** With a locally downloaded model and local Ollama, AI responses are generated on your computer. You decide what to share with the community.
- **More than a chat window:** Personalize your experience with images, animated GIFs, MP4 video backgrounds, and video-folder playlists.
- **Community:** Share creations, learn how to set up local AI, suggest features, report bugs and discover community modifications.

Local AI does have trade-offs. You supply the hardware, electricity and storage; speed, writing quality and supported context length vary by model and computer. Prompts and story cards guide model behavior but cannot guarantee perfect memory or responses. A cloud-hosted service can still be more convenient for people who do not want to run their own models.

AI Companion is an independent project, not affiliated with Character.AI, AI Dungeon or Ollama.

## Download

1. Open the **[Releases](https://github.com/ACon04/AI-Companion-Releases/releases)** section of this repository.
2. Select **v0.9.6**.
3. Under **Assets**, download **`AI-Companion-v0.9.6-Setup.exe`**.
4. Follow the installation and configuration guide below.

Download the setup executable, not GitHub's automatically generated **Source code** archives, which contain this repository's files rather than the installed app.

A plain-text copy of this guide is available in [README.txt](README.txt).

## Three ways to create

| Mode | What you can do |
| --- | --- |
| **Companion** | Create personal AI characters with their own personalities, portraits and conversation histories. |
| **Roleplay** | Define the AI character and your character, write an opening passage, add triggers and story cards, and play character-driven scenarios. |
| **Adventure** | Build worlds and reusable scenarios, use triggered story cards, and shape the narrative with Do, Say, Story and Continue. |

## Features at a glance

- **Immersive customization:** Custom portraits, image and animated GIF backgrounds, MP4 background playback, video-folder playlists and fullscreen viewing.
- **Dedicated creation tools:** Character personalities and histories, reusable roleplay scenarios, triggered story cards and interactive adventure controls.
- **Local model selection:** Use different compatible Ollama models for each mode, or share one model across all three. Adjust context length without purchasing an application tier.
- **Mobile browser access:** Continue using the desktop-hosted experience from a phone on the same trusted private network. The PC runs the AI; this is not a standalone mobile app.
- **Sharing and replay:** Export companions, scenarios and story cards, restart scenarios from their original opening, and back up your local library.
- **Beginner-friendly onboarding:** Windows installer, model connection checks, a setup wizard and copy-ready model download commands.

Local models do not require an AI subscription or API key. Ollama and models are installed separately. You do not need Python or coding knowledge to use the Windows installer.

## Minimum system requirements

These are **estimated hardware guidelines**, not tested performance guarantees or strict application requirements. The AI model, context length and available memory determine most of the workload.

| Component | Minimum practical starting point | Recommended |
| --- | --- | --- |
| Operating system | Windows 10 22H2, 64-bit x64 | Windows 11, 64-bit x64 |
| Processor | Modern x64 CPU, ideally 4 cores or more | Modern multi-core Intel or AMD CPU |
| System RAM | 8 GB for a small model (try 2B) | 16 GB for 4B–8B; 24–32 GB for 12B |
| GPU / VRAM | CPU-only is possible; supported GPU optional | Supported GPU with 6–8 GB VRAM for 4B–8B; 10–12 GB preferred for 12B |
| Free storage | 15 GB for Ollama, app and one small model | 30 GB or more for all three main downloads, plus your own media |
| Internet | Required for initial downloads | Local generation can run offline after downloading models |

- The AI Companion installer reports about **144 MB** of installed space. Ollama's Windows binaries require at least **4 GB**, and models need additional space.
- An 8 GB RAM PC may struggle with a 4B model alongside Windows; start with Qwen3.5 2B instead.
- A 12B model may partly offload to CPU on an 8 GB VRAM GPU; this can be substantially slower.
- Model download size is not total runtime memory usage. Use a supported GPU driver and start with a **4096-token context**, adjusting downward if needed.

See [Ollama's Windows requirements](https://docs.ollama.com/windows) and [context-length guidance](https://docs.ollama.com/context-length).

## First-time installation

### 1. Install AI Companion

Download the official Windows setup executable.

![AI Companion v0.9.6 setup executable](01-installer.webp)

If a SHA-256 checksum is supplied with the release, verify it before running the installer. Open PowerShell in the folder containing the downloaded file:

```powershell
Get-FileHash .\AI-Companion-v0.9.6-Setup.exe -Algorithm SHA256
```

Compare the hash with the official release. If Windows displays an unknown-publisher warning, verify the origin and decide whether you trust the download. Do not disable antivirus or Windows security.

1. Double-click the executable.
2. On **Select Destination Location**, keep the default installation location or click **Browse** to change it:
   ```text
   %LOCALAPPDATA%\Programs\AI Companion
   ```
3. Click **Next** and optionally select **Create a desktop shortcut**.

![Installer showing the optional desktop shortcut checkbox](02-desktop-shortcut.webp)

4. Click **Next**, then **Install**.
5. When setup completes, click **Finish**. Launch the app from the Start menu or desktop shortcut.
6. A fresh installation may show the **Setup wizard**. You can always return to it later through Settings.

### 2. Open the AI model settings

On the Home screen, click the **AI model settings** button or open the **Settings** sliders in the upper-right corner and select **AI model settings**. You can also select **Setup wizard** to use the guided onboarding.

![Settings menu showing AI model settings and Setup wizard](04-settings-menu.webp)

### 3. Install Ollama

Ollama is the separate application that runs local AI models. If it is already installed, open Ollama and continue to the model download section.

#### Option A — From AI Companion (recommended)

If AI model settings displays **Ollama is not reachable**:

![Ollama not reachable status with Get Ollama and Check again](05-ollama-unreachable.webp)

1. Click **Get Ollama**. This opens the official Ollama website.
2. Choose Windows and install it using the installer from [ollama.com/download/windows](https://ollama.com/download/windows). The website's appearance may change.
3. Open Ollama from the Windows Start menu. It normally runs in the background.
4. Download a local text/chat model using Ollama's model picker, if available, or the exact commands below. The setup wizard can also offer **Copy example pull command**.
5. Return to AI Companion and click **Check again**.

![Official Ollama Windows download page with the PowerShell installation option](06-ollama-download.webp)

> **Note:** AI Companion opens the Ollama download page; it does not itself install Ollama, automatically pull models, or start the server.

#### Option B — Using Windows PowerShell

Open Windows PowerShell (or the PowerShell tab in Windows Terminal).

Ollama also provides this command on its official Windows download page:

```powershell
irm https://ollama.com/install.ps1 | iex
```

This downloads and immediately executes a remote script. Only use it if you trust and have reviewed the official installation script. Otherwise use the downloadable installer in Option A.

Reopen PowerShell after installing, then verify that Ollama is available:

```powershell
ollama --version
ollama list
```

If the service is not running, open Ollama from Start, or start it manually in one terminal:

```powershell
ollama serve
```

Leave that terminal open and use another for the download commands. If the port is already in use, Ollama may already be running.

AI Companion connects to Ollama locally at `http://127.0.0.1:11434`. No API key is required for this local configuration.

## Recommended AI models (free local options)

These are suggested starting options, not mandatory downloads. Pick one model for every mode if you prefer, or install different models for each experience.

| Experience | Suggested model | Approx. model download |
| --- | --- | ---: |
| Companion | [L3 8B Stheno v3.2 — Q4_K_M](https://ollama.com/fluffy/l3-8b-stheno-v3.2:q4_K_M) | 4.9 GB |
| Roleplay | [L3 8B Stheno v3.2 — Q4_K_M](https://ollama.com/fluffy/l3-8b-stheno-v3.2:q4_K_M) | Same 4.9 GB file |
| Adventure | [Mistral Nemo 12B ArliAI RPMax v1.2 — Q4_K_M](https://huggingface.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF) | 7.48 GB |
| Lighter option for all modes | [Qwen3.5 4B](https://ollama.com/library/qwen3.5:4b) | 4.0 GB |

### Companion — Stheno 8B

A character-focused suggestion for expressive personal conversations.

```powershell
ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M
```

### Roleplay — Stheno 8B

A suggested choice for dialogue and character-driven stories. This is the same model used for Companion, so install it only once.

```powershell
ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M
```

### Adventure — Mistral Nemo 12B ArliAI RPMax

A larger creative-writing option for interactive narrative and world exploration. This model has higher memory requirements.

```powershell
ollama pull hf.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF:Q4_K_M
```

### Lower-spec computers — Qwen3.5

Start with the smaller general-purpose model if you want one model for all modes:

```powershell
ollama pull qwen3.5:4b
```

If your PC has only 8 GB of RAM or struggles with 4B, try the [2B version](https://ollama.com/library/qwen3.5:2b) instead:

```powershell
ollama pull qwen3.5:2b
```

Smaller models generally require less memory but may be less consistent in a complex scenario.

<details>
<summary>Install all three main recommended models (optional)</summary>

Run these commands one at a time, waiting for each download to finish:

```powershell
ollama pull qwen3.5:4b
ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M
ollama pull hf.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF:Q4_K_M
```

The three downloads total roughly 16.4 GB before Ollama, the app and overhead. You do not need all three to use the app.

</details>

Check downloaded models:

```powershell
ollama list
```

Optional: test Qwen3.5 4B in the terminal:

```powershell
ollama run qwen3.5:4b
```

Type a greeting to test a reply; type `/bye` to leave the model session. The pull command downloads a model, while run opens an interactive session and can also download a missing model.

Third-party models have their own license terms and limitations. Exact sizes and model availability can change. See [Ollama's CLI guide](https://docs.ollama.com/cli) and [Hugging Face GGUF/Ollama instructions](https://huggingface.co/docs/hub/ollama).

## Connect and configure your AI models

### 1. Refresh the detected models

Return to **AI model settings** or the **Setup wizard**. Click **Check again** after the downloads complete.

The panel should show **Connected** and your installed model count. The example shows three; your count depends on what you downloaded. This connection check does not benchmark the models.

![Connected status displaying installed Ollama models and model configuration fields](07-connected.webp)

### 2. Choose each mode's model

If using the setup wizard, click **Next** when ready to select models. Select an installed model using each mode's dropdown, scrolling to see Adventure and the controls below it.

![Installed model dropdown with Stheno, Mistral Nemo and Qwen options](08-model-dropdown.webp)

Example recommended mapping:

| Mode | Model | Starting context tokens |
| --- | --- | ---: |
| Companion | `fluffy/l3-8b-stheno-v3.2:q4_K_M` | 4096 |
| Roleplay | `fluffy/l3-8b-stheno-v3.2:q4_K_M` | 4096 |
| Adventure | `hf.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF:Q4_K_M` | 4096 |

![Creator's example setup with separate models for the three modes](09-mode-settings.webp)

**Start with 4096 context tokens.** The 16384 value shown in these example screenshots is the creator's own configuration, not a universal recommendation. Higher context uses more RAM/VRAM, and some models do not support larger contexts reliably. Increase only when the model and hardware support it.

If you prefer one model, choose **Use Companion model for all modes**. Click **Save**, or **Finish setup** when using the wizard.

New items use the configured defaults. Existing companions retain their own model and context settings, and saved scenario overrides remain unchanged. Edit those individual items if needed.

## Start your first experience

- **Companion:** Create a companion, define its personality, optionally add a portrait, and start a conversation.
- **Roleplay:** Create a scenario with an AI character, your character, optional triggers, an opening passage and story cards. Restarting brings the conversation back to its original opening, or an empty conversation if none was provided.
- **Adventure:** Create a reusable scenario or use Quick Play. Add the plot and optional story cards. Use **Do** (actions), **Say** (dialogue), **Story** (narration), **Continue** (AI continuation) and **Retry** (regenerate). Restart playthrough preserves the scenario setup while clearing played turns.

F11 or the fullscreen button toggles immersive fullscreen; Esc exits it. Customize media and appearance in the app. Make a backup before deleting or restarting anything you wish to keep.

### Mobile access (optional)

Open **Home → Settings → Mobile access** on the desktop. Connect your phone and desktop to the same trusted private LAN, start the host, open the displayed HTTP address on your phone, and enter the pairing code. Keep the desktop and Ollama running. Desktop gameplay pauses while the host is active.

This is a local browser interface, not a separate mobile application. HTTP is unencrypted. Stop the host after use, never expose its port to the internet, and do not share pairing details publicly.

### Backups and community sharing

- Open **Settings → Backup Center → Back up now** to preserve your private library before updates. Installed library: `%LOCALAPPDATA%\AI Companion\Library`.
- Backups do not include downloaded Ollama models or external media. Restore replaces the library, so keep a separate recovery copy.
- Use **Share companion** or **Share scenario** to export `.aicpack` definitions. Roleplay and Adventure also support sharing `.aiccards` via the Story cards **More** menu.
- Review text and artwork before sharing. Never upload your private library, chat history or backups publicly.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Ollama is not reachable | Launch Ollama, run `ollama list`, and click **Check again**. |
| PowerShell cannot find `ollama` | Reopen the terminal after installing Ollama. |
| Model not in the dropdown | Finish its pull command, run `ollama list`, then refresh the settings. |
| Slow replies, out of memory or incomplete output | Lower context to 4096 or 2048, try Qwen3.5 4B or 2B, close other heavy apps, and allow more time for the first reply. |
| Phone cannot connect | Check the trusted private LAN, host status and private-network firewall permission. Never disable the firewall or expose the host publicly. |
| Updating the application | Back up your data, close the app, stop the host, and install the new official release. Verify your library afterward. |

## Community, support and source access

**[Join the official AI Companion Discord](https://discord.gg/rd6gvZf5zX)**

The community is open! Everyone is welcome, whether you are new to local AI or already experienced with running models. The creator is also preparing step-by-step tutorial videos for the server.

- **Getting started & downloads:** Setup guidance, official release information and help getting your first model running.
- **Community creations:** Dedicated forums for companions, roleplay scenarios, adventures, character story cards and other story cards (locations, classes, factions and more). Share your exports and discuss creations with their authors.
- **Development:** Suggest features, report bugs, request source access and discuss independent community mods. Please read the relevant channel rules before posting or installing anything.
- **Announcements & updates:** Follow the project's progress and new official releases.

AI Companion is free to use. Donations are entirely optional and are not required to access official application features or participate in the community. Feedback is welcome; feature requests do not guarantee implementation.

This repository distributes public releases and documentation, rather than necessarily containing the complete application source. Contact the maintainer through the Discord source-code channel for source access and applicable permissions. Community mods are unofficial; review their source where available, check compatibility and back up your data before installing.

The app is distributed under the maintainer's stated terms; this guide does not grant a software license. Ollama, bundled dependencies and third-party AI models have their own license terms. Refer to the installed third-party notices and model pages for details.

## ☕ Support development (optional)

If AI Companion has made your roleplaying experience more enjoyable and you would like to support its continued development, you can [buy the creator a coffee on Ko-fi](https://ko-fi.com/trashboxart).

Donations are appreciated, never expected. They do not unlock exclusive application features, updates or community access. Using the app, sharing creations, reporting bugs and offering feedback are valuable ways to support the project too.

---

**Your AI. Your stories. Your freedom.**
