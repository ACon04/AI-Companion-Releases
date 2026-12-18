AI COMPANION v0.9.6
Your AI. Your stories. Your freedom.
Windows x64 | Public Beta | Installation and local AI guide
================================================================

DOWNLOAD AND COMMUNITY
  GitHub: https://github.com/ACon04/AI-Companion-Releases/releases
  Discord: https://discord.gg/rd6gvZf5zX
  Optional support: https://ko-fi.com/trashboxart

WELCOME

AI Companion is a free, local-first Windows application built
for people who enjoy AI roleplay and interactive storytelling.
Inspired by experiences such as Character.AI and AI Dungeon,
the project aims to make self-hosted AI accessible without
mandatory subscriptions, paid context upgrades or donations.

AI Companion is not itself an AI model. It gives compatible
models running through Ollama character definitions, writing
instructions, conversation context and relevant story cards.
You choose the model and shape the experience.

It offers three dedicated modes:
  Companion - personal AI characters and individual conversations.
  Roleplay  - character-driven scenarios, dialogue and story cards.
  Adventure - interactive stories, world building and exploration.

The application and the local model options in this guide do not
require a paid AI subscription or API key. Ollama runs the selected
AI model on your own computer. Model files must be downloaded
separately; they are not included in the installer. Internet access
is needed to download the software and models initially.

You do not need Python or programming experience to use the
Windows installer.

WHAT MAKES AI COMPANION DIFFERENT

  - Custom AI companions, roleplay scenarios and adventures.
  - Writing instructions, triggered story cards and model settings.
  - Custom portraits, images, animated GIFs, MP4 backgrounds,
    video-folder playlists and fullscreen viewing.
  - Local model choice and configurable context length.
  - Optional mobile browser access on a trusted home network.
  - Export, replay and local backup tools.
  - Free official feature updates are the project's intention;
    donations are entirely optional.

With local models, AI responses are generated on your computer.
Local AI still requires hardware, electricity and storage.
Model quality, speed and usable context depend on the model
and your hardware; prompts cannot guarantee perfect memory
or replies. AI Companion is an independent project and is not
affiliated with Character.AI, AI Dungeon or Ollama.

CONTENTS
  1. Minimum system requirements
  2. Install AI Companion
  3. Install and start Ollama
  4. Download recommended AI models
  5. Connect and select models in AI Companion
  6. Start your first experience
  7. Optional mobile access, backups and sharing
  8. Troubleshooting, support and source access

1. MINIMUM SYSTEM REQUIREMENTS
----------------------------------------------------------------

These are estimated starting points for local AI, NOT certified
minimums or speed guarantees. Running the desktop UI alone is much
less demanding than generating AI replies. Windows and other apps
also use memory.

  Operating system: Windows 10 22H2 or later / Windows 11, 64-bit
                    (x64 installer; Windows 11 recommended).
  Processor:        Modern 64-bit CPU, ideally 4 cores or more.
  System RAM:       8 GB for a small model; 16 GB recommended.
  Graphics:         A dedicated GPU is optional. A supported GPU
                    with 6-8 GB VRAM is useful for smaller models.
                    CPU-only generation is possible but slower.
  Free storage:     15 GB recommended to start with a small model;
                    30 GB or more if installing all three below.
                    Allow more for custom images, video and saves.
  Internet:         Initial software and model downloads.

The v0.9.6 installer itself reports about 144 MB of installed space.
Ollama's Windows binaries need at least 4 GB separately. Model
downloads and runtime memory are additional.

PRACTICAL HARDWARE TIERS (estimates; start at 4096 context tokens)

  Entry:       8 GB RAM; try Qwen3.5 2B as a smaller fallback.
               Qwen3.5 4B might be tight on an 8 GB Windows PC.
  Recommended: 16 GB RAM; Qwen3.5 4B or Stheno 8B.
               Supported GPU with about 6-8 GB VRAM recommended.
  Larger AI:   24-32 GB RAM; 12B models are a better fit.
               Aim for 10-12 GB VRAM for more GPU headroom.
               8 GB VRAM may work with partial CPU offload,
               with slower performance, depending on context.

RAM is your computer's working memory; VRAM is graphics memory.
A model's download size is not its total runtime memory usage.
Context, other workloads, GPU support and model format affect
speed and capacity. Update supported GPU drivers as needed.
The desktop installer is for Windows x64, not a native phone app.

2. INSTALL AI COMPANION
----------------------------------------------------------------

1. Open the official release page:
       https://github.com/ACon04/AI-Companion-Releases/releases
2. Under the v0.9.6 release's Assets, download:
       AI-Companion-v0.9.6-Setup.exe
   Do not download the automatically generated "Source code" archive
   if you are looking for the installer.
3. Verify the file came from the official release. If a SHA-256
   checksum is provided, compare it. In PowerShell opened in the
   Downloads folder:
       Get-FileHash .\AI-Companion-v0.9.6-Setup.exe -Algorithm SHA256
   If Windows reports an unknown publisher, only proceed after
   verifying the file and deciding you trust it. Never disable
   antivirus or other security protections.
4. Double-click the installer. In Select Destination Location,
   keep the default path or use Browse:
       %LOCALAPPDATA%\Programs\AI Companion
5. Click Next. Optionally check Create a desktop shortcut.
6. Click Next, then Install. Wait for setup to complete, then Finish.
7. Launch AI Companion from the desktop shortcut or Start menu.
   On a fresh installation the Setup wizard may appear immediately.
   You can also open it later from the Settings menu.

3. INSTALL AND START OLLAMA
----------------------------------------------------------------

OPTION A - START FROM AI COMPANION (recommended for beginners)

1. Open AI Companion. In the top-right corner of Home, click the
   Settings icon (sliders), then AI model settings or Setup wizard.
   The AI model settings button on Home also opens the model panel.
2. If the panel says "Ollama is not reachable", click Get Ollama.
3. This opens the official Ollama download page in your browser.
   Select Windows and download the Windows installer:
       https://ollama.com/download/windows
4. Run the Ollama installer, then open Ollama from the Start menu.
   Ollama normally runs in the background (system tray).
5. Download a chat-capable local model in Ollama, if available in
   its model picker, or use the exact PowerShell commands in
   Section 4. The wizard may offer Copy example pull command.
6. Return to AI Companion and click Check again. A connected
   status confirms the local Ollama service is responding.

NOTE: Get Ollama opens the website; AI Companion does not itself
install Ollama, automatically download AI models, or start the
Ollama server. Do not install Ollama again if it is already installed.

OPTION B - INSTALL USING WINDOWS POWERSHELL

1. Open Windows PowerShell or the PowerShell tab in Windows Terminal.
2. Ollama also publishes this installation command on its official
   Windows download page:

       irm https://ollama.com/install.ps1 | iex

   This retrieves and immediately executes an internet-hosted script.
   Only use it if you trust and have reviewed the official installer
   script. Prefer the manual installer above if unsure.

3. When installation finishes, reopen PowerShell so it sees the
   updated PATH, and run:

       ollama --version
       ollama list

4. If Ollama is not already running, open it from the Start menu.
   Alternatively start the server manually in one PowerShell window:

       ollama serve

   Leave that window open. Run other commands in a second window.
   If the port is already in use, check whether Ollama is already
   running rather than launching a duplicate server.

AI Companion expects the local Ollama endpoint:
    http://127.0.0.1:11434
No API key is needed for this local setup.

4. RECOMMENDED FREE LOCAL AI MODELS
----------------------------------------------------------------

These are optional recommendations, not required downloads.
You can choose any compatible installed Ollama text/chat model.
The creator's suggested mode-specific choices are:

COMPANION - L3 8B Stheno v3.2
  Good starting choice for characterful conversations.
  Download size: approximately 4.9 GB (Q4_K_M).

  ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M

ROLEPLAY - L3 8B Stheno v3.2
  Character-focused dialogue and roleplay writing.
  Uses the SAME download as Companion; no need to pull twice.

  ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M

ADVENTURE - Mistral Nemo 12B ArliAI RPMax v1.2
  A larger creative-writing option for narrative and world building.
  Download size: approximately 7.48 GB (Q4_K_M).
  Requires more memory; try the lighter option if it runs slowly.

  ollama pull hf.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF:Q4_K_M

LIGHTER ALL-MODE OPTION - Qwen3.5 4B
  A general-purpose alternative for all three modes.
  Download size: approximately 4.0 GB.

  ollama pull qwen3.5:4b

VERY LOW MEMORY FALLBACK - Qwen3.5 2B
  Try this instead of 4B or 8B if your computer struggles.
  Smaller models may be less consistent with complex stories.

  ollama pull qwen3.5:2b

If you want the three main recommended model downloads, run these
three lines one at a time in PowerShell. Wait for each to finish.

  ollama pull qwen3.5:4b
  ollama pull fluffy/l3-8b-stheno-v3.2:q4_K_M
  ollama pull hf.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF:Q4_K_M

Together these model files are about 16.4 GB, before Ollama,
application files, download overhead or personal media. If space
is limited, start with only one model.

Check what has been downloaded:

  ollama list

Optional: test the lighter model directly in the terminal.

  ollama run qwen3.5:4b

Type a greeting when prompted. Enter /bye to leave the model chat.
The "pull" command downloads a model; "run" starts an interactive
model session and can also download a missing model.

Model pages (names and approximate sizes checked for this guide):
  https://ollama.com/library/qwen3.5:4b
  https://ollama.com/library/qwen3.5:2b
  https://ollama.com/fluffy/l3-8b-stheno-v3.2:q4_K_M
  https://huggingface.co/QuantFactory/Mistral-Nemo-12B-ArliAI-RPMax-v1.2-GGUF

These models are distributed by third parties under their own
terms. Review model licenses and limitations. They may give
inaccurate, inconsistent or inappropriate answers. Download
sizes and availability can change.

5. CONNECT AND SELECT MODELS IN AI COMPANION
----------------------------------------------------------------

1. Return to Home > AI model settings, or Settings > Setup wizard.
2. Click Check again after the model downloads have completed.
3. The panel should display "Connected" and an installed model
   count. Your count may differ from the example screenshots.
   This checks connectivity, not model performance.
4. If using the wizard, click Next to reach the model choices.
5. Under Companion, choose your installed model from the dropdown.
6. Repeat for Roleplay and scroll down for Adventure.
   You can also select Use Companion model for all modes.
7. Set Context tokens for each mode to 4096 at first:
       Companion: 4096
       Roleplay:  4096
       Adventure: 4096
8. Click Save (or Finish setup in the wizard).

Context tokens represent the amount of text the model can process
at a time, including instructions, history and the current turn.
Higher context may retain more story detail but uses more RAM/VRAM.
Increase gradually only if the model's supported context and
hardware allow it. A 16384 value in example screenshots is the
creator's personal setting, not a universal recommendation.

New items use the configured defaults. Existing companions retain
their individual model/context; saved scenario overrides also stay
in place. Edit those items if their selected model is outdated.

6. START YOUR FIRST EXPERIENCE
----------------------------------------------------------------

COMPANION
  Create a companion, write its personality, optionally upload
  a portrait, and start chatting. Each companion has its own history.

ROLEPLAY
  Create a scenario. Define the AI character and your character,
  their descriptions and triggers, an optional opening passage,
  writing instructions and additional story cards. Restarting
  restores the original opening, or an empty chat if none exists.

ADVENTURE
  Create a scenario or use Quick Play. Add plot information and
  optional story cards. Do describes an action, Say adds dialogue,
  and Story adds narrative. Continue asks the AI to keep writing.
  Retry regenerates. Restart playthrough clears played turns and
  preserves the scenario definition.

F11 or the fullscreen button toggles fullscreen; Esc exits it.
Customize appearance and media in the application. Back up before
deleting items or restarting a conversation you want to preserve.

7. OPTIONAL MOBILE ACCESS, BACKUPS AND SHARING
----------------------------------------------------------------

Mobile access is a local browser experience hosted by the desktop:
open Home > Settings > Mobile access. Put the phone and computer
on the same trusted private LAN, start the host, open the displayed
address on your phone and enter the pairing code. Keep the desktop
and Ollama running. Desktop gameplay pauses while the host is
active. Stop the host after use. Local HTTP is not encrypted; never
expose the host port to the internet or post pairing details.

Use Settings > Backup Center > Back up now before updating or
restoring. Keep backups private. Installed library location:
    %LOCALAPPDATA%\AI Companion\Library

Backups do not include Ollama model downloads or external media.
Do not publish your personal library, conversations or backups.
Use Share companion / Share scenario to export .aicpack definitions,
or the Story cards > More menu to export .aiccards for sharing.
Review the content and any artwork before sending them to others.

8. TROUBLESHOOTING AND SUPPORT
----------------------------------------------------------------

Ollama is not reachable:
  Open Ollama; run ollama list; click Check again in AI Companion.
  If ollama is not recognized, reopen PowerShell after installation.

Model missing:
  Run ollama list. Complete the matching pull command, then refresh
  AI model settings and select the exact downloaded model name.

Slow replies or out-of-memory errors:
  Reduce context to 4096 or 2048. Choose Qwen3.5 4B or the 2B fallback.
  Close other memory-heavy apps, videos or unused models. Use
  "ollama ps" to see loaded models. The first reply can take longer.

Updating AI Companion:
  Back up the library, close the desktop app, stop any mobile host,
  then use the new official installer. Check that your data remains.

JOIN THE AI COMPANION COMMUNITY
  https://discord.gg/rd6gvZf5zX

Our Discord is open to beginners and experienced local AI users.
Find setup guidance, official release information and help.
Tutorial videos are being prepared for the community.

Share companion and scenario exports, adventures, character
story cards and other cards (locations, classes, factions, etc.)
in the dedicated creation forums. Use the development forums
to suggest features, report bugs and discuss community mods.
Read channel rules before posting and check mod compatibility
and source where available; mods are unofficial.

Donations are optional and are not required for using the
application, accessing official features or participating in
the community. Feedback is welcome; feature requests are not
guarantees of implementation.

The public GitHub repository distributes releases and
documentation. Request source access and applicable permissions
through the Discord source-code channel. Source access and
redistribution are subject to the maintainer's stated terms;
this guide does not grant a license. Third-party software
and model licenses apply separately.

OPTIONAL SUPPORT

If you enjoy AI Companion and would like to support its continued
development, you can buy the creator a coffee:
  https://ko-fi.com/trashboxart

Donations are appreciated, never expected. They do not unlock
exclusive application features, updates or community access.
Sharing creations, reporting bugs and offering feedback also
help the project grow.

Official Ollama documentation:
  https://docs.ollama.com/windows
  https://docs.ollama.com/cli
  https://docs.ollama.com/context-length
  https://huggingface.co/docs/hub/ollama

================================================================
Your AI. Your stories. Your freedom.
