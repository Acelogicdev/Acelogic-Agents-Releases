# Changelog

All notable changes to Acelogic Agent (formerly Acelogic Agents). Installers are on the [Releases](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases) page.

Bahasa Indonesia: [CHANGELOG.id.md](CHANGELOG.id.md)

## 1.3.16 - 2 January 2027

The default Electron menu bar (File, Edit, View, Window) is gone; the app UI already provides every action.

### Changed

- **Default Electron menu bar removed.** The built-in File, Edit, View, and Window menu no longer shows because the app's own UI provides all navigation and actions; the right-click context menu (cut, copy, paste, select all) still works.

## 1.3.15 - 29 December 2026

Choose whether the agent's thinking is shown in chat, and 3D models keep their thin parts and face the camera like the source image.

### Added

- **Show thinking switch in Settings → Chat.** The Display group has a new **Show thinking** switch (on by default) that controls every thinking block in the conversation, including the thinking preview on the activity status; when it is off, thinking blocks are hidden and only the answer is shown. The **Show thinking expanded while it streams** switch now only appears while that master switch is on.

### Fixed

- **3D models no longer lose thin parts of the object.** The subject mask on plain or gradient backgrounds was previously taken from U²-Netp saliency, which is weak on thin structures like tree crowns, so the mesh was reconstructed from only part of the object (trees came out bald without leaves). The subject is now separated by growing the background inward from the image edges (flood fill with per-pixel color tolerance), and U²-Netp remains the fallback for complex backgrounds and transparent images.
- **Subject mask reinforced with color keying.** On plain neutral backgrounds the mask is combined with color keying (RGB channel differences) so foliage and thin parts that slip through both flood fill and U²-Netp are still reconstructed; mask values below 0.35 are cut so floor shadows no longer become a flat skirt at the base of the model.

### Changed

- **GLB orientation follows the source image.** The triplane-to-world mapping now places the model's front side facing the camera like on the input image (previously twisted 90°), with the base at y=0 and centered on the X/Z axes.
- **`generate_3d_model` default detail is now `high`.** The mesh is reconstructed at 256 resolution by default (previously 192) so thin details like pine needle clusters separate better; `draft` and `standard` remain available for faster blockouts.
- **3D model vertex colors are more saturated.** Decoder output colors were paler than the source image, so each vertex's chroma is now expanded against its luminance (factor 1.8, clamped to the valid range) to bring assets closer to the reference colors.

## 1.3.14 - 27 December 2026

Fix remote image generation failing right after it starts.

### Fixed

- **Remote image generation no longer fails instantly.** The engine server on the target device treated the request's `close` event as a client disconnect, but in Node that event fires as soon as the request body has been read — so every job was cancelled milliseconds after it started and the client reported "The engine device closed the connection before finishing." Disconnect detection now uses the response's `close` event together with `writableEnded`: normal streams complete (progress, then the result), and pressing Stop or losing the laptop truly cancels the job on the target device.

## 1.3.13 - 27 December 2026

Run image generation on another device and have the results copied back to this one.

### Added

- **Remote image engine across devices.** Image generation can now run on a different device (for example, a PC acting as an AI server) while you keep working in the app on your laptop. Settings → Generate image has a **Remote** group: turn on **Run the image engine on this device** to expose an HTTP server (port and token, with the LAN address and copy buttons shown), or turn on **Use another device's image engine** and enter its URL and token (with a test-connection button). The server token is created automatically the first time you enable it. With the client on, `generate_image` — from chat or `/gambar` — sends the job to the target device, which runs its own engine settings and models; the finished images are copied back to this device's output folder and appear in the composer/preview as usual. Step progress stays live while the job runs, and pressing Stop on your laptop cancels the job on the target device.

## 1.3.12 - 26 December 2026

Pick the agent's avatar in Preferences, and Qwen4 models get their real reasoning-effort levels.

### Added

- **Selectable agent avatar.** An animated bot now sits next to every agent reply and on the welcome screen. Preferences → Appearance has an **Agent avatar** picker with five looks (different shapes and colors: blue pebble, teal circle, violet squircle, pink flower, amber blob); the blue pebble is the default and your choice is stored on this device. The bot blinks, glances around, and moves its mouth while the agent answers; on the welcome screen its eyes follow your cursor.
- **Reasoning-effort levels for Qwen4 models.** `Qwen4-*` models whose gateway reports no `allowed_options` now offer `low`, `high`, and `xhigh` (model default `high`) as their reasoning-effort choices, matching the model card instead of an invented `low/medium/high` list; `off` remains the thinking switch.

## 1.3.11 - 24 December 2026

Ask for images and 3D models in a normal chat message, keep typing while the agent works, and open sidebar files in File Explorer.

### Added

- **Queue messages while the agent works.** Send a message while the agent is still thinking or running tools, and it waits above the message box until the agent finishes, then goes out on its own. You can edit or remove queued messages. Several queued messages are sent together as one message. Press Stop and they return to the message box.
- **Steer the agent mid-task.** Press Ctrl+Enter (Cmd+Enter on macOS) while the agent works, or the arrow on a queued message, to send it into the current work right away. The agent reads it after its current step, without stopping, so you can correct its direction along the way.
- **Reveal in File Explorer.** Right-click a workspace folder, folder, or file in the sidebar to show it in File Explorer (Finder on macOS) or copy its path or relative path.

### Changed

- **Ask for images and 3D models in plain words.** Write something like "make a picture of an orange cat asleep on a sofa" or "make a 3D model of a treasure chest", and the agent creates it. You no longer need to type `/gambar` or `/3d`; both still work as shortcuts that skip the chat model.
- **Clear advice when image generation is not ready.** If image generation is off in Settings, turned off with the image button in the message box, or no image model is chosen, the agent tells you what to turn on or choose and where.
- **Help for `/gambar` and `/3d`.** Typing `/` lists the commands with a short explanation (press Tab to complete). After you type a command, the message box explains what it does and warns when an image model or the 3D model file is missing.

## 1.3.10 - 23 December 2026

Pause model downloads and continue them later, see which Hugging Face files suit your computer, and copy prompt examples.

### Added

- **Pause and continue image model downloads.** Press Pause while a model downloads, then Continue whenever you like. The download picks up where it stopped, even after you close and reopen the app. Cancel removes the unfinished file.
- **Clearer Hugging Face link results.** After you check a link, the app names the file that suits your computer and its total download size. It also lists the supporting files the model needs (text encoder, VAE): which ones are in the repository, which are already on your computer, and which are downloaded automatically from elsewhere. When the repository has a matching text encoder or VAE, that file is used.
- **Copy prompt examples.** Every prompt example in the prompt tips has a copy button, in Settings → Image generation and in the tips menu of the message box.

### Fixed

- **Searching for a model in the message box** no longer closes the model list as soon as you click the search field or start typing.

## 1.3.9 - 22 December 2026

Create 3D models from an image or a description, download image models from a Hugging Face link, and connect to Blender and Unreal Engine.

### Added

- **3D models for games and Blender (Windows).** Attach an image and type `/3d`, describe an object like `/3d wooden treasure chest`, or press the cube button on an image. You get a colored GLB file that you can rotate in the chat and import into Blender, Unreal Engine, Unity, or Godot. Download TripoSR (about 0.44 GB) once in Settings → Image generation. It works best for props and simple shapes; models have no rig or separate texture.
- **Image styles.** Type `/gambar` and choose Realistic, 3D render, Unreal Engine, Game character, Game item, or Environment, then describe only the subject.
- **Download a model from a Hugging Face link.** Paste the link in Settings → Image generation. The app detects the model, marks the version that suits your computer, and downloads the missing supporting files too. Models that require a Hugging Face sign-in are not supported.
- **Connect Blender and Unreal Engine.** Settings → MCP servers has an Add button and a setup guide for each. Blender uses a community add-on, and Unreal Engine uses Epic's experimental plugin.

### Changed

- **A shorter Image generation page.** Downloads are in one place, and advanced options are folded away.
- **INT8 and NVFP4 models are marked as not supported** instead of ready to use.

### Fixed

- **FLUX.2 Klein, Z-Image, and Qwen-Image 2.1 no longer show as incomplete** after all their files are downloaded. If you already downloaded them, you don't need to download them again.

## 1.3.8 - 22 December 2026

Image generation is now built in, repos and chats can be grouped into projects, and long chats stay smooth.

### Added

- **Image generation on Windows without extra programs.** The image engine is installed with the app and picks your NVIDIA, AMD, or Intel GPU automatically, with the processor as a fallback. You only need a model.
- **Point it at your model folder.** The app recognizes SDXL/Illustrious, FLUX.2 Klein, Z-Image, and Qwen-Image 2.1 models, matches the text encoder and VAE, and shows any missing file with a download button.
- **Model and setting suggestions for your computer.** Suggested models for anime, general images, and editing, plus Fast, Balanced, and Quality presets. A short test estimates the time per image.
- **Projects.** Save the open folders as a project, or create one from several repos. Each project keeps its own repos and chat history. Leave the name empty and it is taken from the repos.
- **Image result buttons.** Copy an image, make a new variation, or use it as a reference for an edit. Editing needs a model that supports it.
- **Prompt tips.** The light bulb in the message box has ready-made examples for chat, coding, and images.

### Changed

- **A new image animation.** The preview gets sharper with each step and shows the size and time left.
- **"Delete all" removes only the chats in the open list**, which is the current project or "No project".
- **The image button in the message box is now just an icon.** Hover over it to see the model.

### Fixed

- **Less lag.** Typing and scrolling stay responsive in very long chats and while the model writes quickly.
- **Answers finish while the app is minimized.** Before, the text could stop and catch up only when you opened the window again.
- **Images saved in a folder you chose still appear after a restart.** Images saved there before this version may still show as not found.

### Removed

- **ComfyUI support.** The built-in engine replaces it. Old ComfyUI settings are ignored, so choose your model again in Settings → Image generation.

## 1.3.7 - 21 December 2026

Questions from the agent are easier to answer, and file changes are visible without opening the file.

### Changed

- **A new question card.** Questions appear one at a time, and picking a single-choice answer moves you to the next one. You can go back, type your own answer, or skip one question and keep the others. Nothing is sent until you press "Send answer", or skip the last question after answering another. The X closes the card without answering.
- **See what changed by hovering.** Hover over a file under the agent's reply to preview its changes, and click "+N more" to show every file.
- **Clearer steps.** An arrow appears when you hover over a step that opens.
- **New working indicators.** An animated pixel grid replaces the spinner, and plan steps have new marks for running, done, and failed.
- **"Waiting for the model" is now "Processing".**

## 1.3.6 - 21 December 2026

The status you see while the agent works now matches what it is really doing.

### Changed

- **One look for every working status.** The line above the message box, the status in the chat, and the marker on running sessions share the same spinner and shimmering text.
- **A shorter status line.** It shows only the current state and speed, or the number of background tasks. Hover over it for task names and token counts.
- **English is the default everywhere.** The right-click menu and the context compaction message now follow the app language instead of always being Indonesian. The language you already chose stays as it is.

### Fixed

- **The status follows the actual work.** You can now see when the agent is waiting for the model, preparing a file, or retrying a busy provider, with a countdown. "Using tools" stays until every command has finished, and "Waiting for your answer" is no longer replaced by another status.
- **The tok/s figure includes thinking and file contents.** Before, it counted only the answer text.
- **One failed step no longer marks the whole reply as failed.** The number of failed steps is still shown. "Failed" now means the reply ended with an error, and replies you stop say "Stopped".
- **Errors always appear in the chat**, including when the provider fails right after the agent ran a tool.
- **Step details show how long each command took.**

## 1.3.5 - 21 December 2026

The agent's plan is back, and your model settings now reach the model.

**Before you update:** temperature, sampling, and thinking settings you saved earlier were ignored and now take effect. If your provider rejects one, clear it in Settings → Chat.

### Fixed

- **The agent shows its plan again.** For tasks with several steps, the step list appears above the message box and is updated as work progresses.
- **Custom headers are sent when the agent runs.** Before, they were only used to list models and read the context length.
- **Temperature, Top P, Top K, Min P, and Presence penalty now reach the model.**
- **Turning thinking off now stops it.** The switch and the effort level change the request, not only what the app shows. Some Claude models keep thinking even when it is off.
- **Read-only mode can no longer create git worktrees.** The agent's scheduling tools are also off in every mode, because their schedules were lost when the agent finished.
- **Agent commands appear in the terminal panel again.** File change markers refresh after each command, and diffs show the real line numbers.
- **Tool results are readable.** Results from MCP servers show as plain text instead of raw JSON, and the app's own tools have their names and icons back.
- **Images the agent generates are sent to Telegram again.**

## 1.3.4 - 20 December 2026

Long conversations open quickly and stay smooth.

### Fixed

- **Long sessions no longer freeze the app.** Opening a session with thousands of messages could freeze the app for several seconds. In our test, a session with 2,000 messages went from about 5 seconds to 0.2 seconds.
- **Typing and answers stay smooth in long sessions.** The chat shows the latest messages first and loads older ones as you scroll up.
- **Agent notes stay inside their steps after you reopen a session.** Before, text the agent wrote while working came back as separate answers. Older sessions are tidied up when you open them.

## 1.3.3 - 20 December 2026

A new look, and agent answers that are easier to read.

### Changed

- **New look inspired by [Beautiful UI](https://www.beautifului.dev/).** The Dark and Light themes now use layered neutral greys with a blue accent, thin borders, and soft shadows. The other colour themes keep their own palettes.
- **Inter and JetBrains Mono are included.** The app looks the same on every computer without installing fonts.
- **Agent steps are easier to scan.** Tool names are bold, with the file or command in a chip next to them. Files the agent changed appear as chips below the summary; click one to open a preview.

### Fixed

- **Tables and lists now display properly in answers.** Tables, bulleted, numbered, and nested lists, checklists, headings, bold, italic, and quotes are formatted. Before, tables showed as raw text and list markers were missing.
- **The chat stays on the latest message.** Auto-scroll could stop after you sent a prompt, especially a long one, or while the agent was answering. Scroll up to read older messages; go back to the bottom or press the arrow button to follow again.
- **The send button is no longer cut off in narrow windows.**

## 1.3.2 - 20 December 2026

Background work is now visible, and slow local models are handled better.

### Added

- **Max parallel requests is back.** In Settings → Chat, choose 1, 2, 3, 4, or no limit (default 2). The main agent, subagents, and background chats share the limit, and extra requests wait their turn. Match it to the parallel slots of your local model server.
- **Send a message while background tasks run.** When the agent is only waiting for background tasks, you can send messages and attachments. It answers in the same conversation and the tasks keep running.
- **Background task status.** The chat shows how many background commands and subagents are still running, and their names. Telegram shows this too.

### Fixed

- **The agent's follow-up answer now appears.** When a background task finishes, the answer the agent writes next is shown in the chat. Before, it was lost.
- **Slow local models are no longer cut off after about 5 minutes.** The app now waits up to 1 hour for a response instead of dropping the request and starting over.
- **Stop also ends background tasks.** Background commands no longer keep running after you stop the agent.

## 1.3.1 - 19 December 2026

Workspaces with many repositories are easier to navigate.

### Changed

- **The Workspace header stays visible while you scroll.** In the right panel, the title and the refresh and add-folder buttons now stay at the top of the list, and the number of repositories is shown next to the title, so it is clear when there are more below.

## 1.3.0 - 19 December 2026

Acelogic Agent now stands on its own: its memory, settings, and sessions are fully separate from Claude Code CLI and VSCode.

### Added

- **Memory page in Settings.** Turn the agent's automatic memory on or off, or reset everything it has saved. The same switch is available in the Telegram `/features` command. Turning memory off keeps what is already saved.

### Changed

- **Memory has its own folder.** The agent saves memories per workspace in `~/.acelogic-agent/memory` instead of sharing a folder with Claude Code CLI/VSCode. Memories saved by earlier versions are not moved, so the agent starts with an empty memory.
- **Your global Claude Code setup no longer affects the agent.** `CLAUDE.md`, rules, settings, hooks, and plugins in `~/.claude` are not loaded anymore. Write your global instructions in Settings → Instructions instead. A project's own `CLAUDE.md` and `.claude` settings still load in trusted workspaces, and earlier conversations can still be continued.
- **More complete default instructions.** The agent's built-in coding rules now spell out when code comments are allowed and how web dashboards are built. Custom instructions you saved are not changed.

## 1.2.2 - 19 December 2026

The context meter now shows your real context instead of a number that kept growing.

### Fixed

- **The context indicator shows the true context.** Previously it summed the prompt tokens of every request in a run, so after a long run it claimed millions of tokens used and 100% full even though the real context was far below the limit, and it stopped updating once a turn finished. It now reads the engine's own context report: it moves live while the agent works, shows the real context when a turn ends, and follows compaction immediately.

## 1.2.1 - 18 December 2026

Skills you add in Acelogic Agent now live in the app's own folder, fully separate from Claude Code CLI and VSCode.

### Changed

- **App skills are separate from Claude Code CLI/VSCode.** Skills added in Settings → Skills are saved to `~/.acelogic-agent/skills` instead of `~/.claude/skills`, so adding or removing them from the app never touches your Claude Code setup. The agent loads only its built-in skills and your own app skills; skills in `~/.claude/skills` and a project's `.claude/skills` are no longer used by the agent. `CLAUDE.md` memory still works like the CLI. Skills you added in an earlier version (still in `~/.claude/skills`) are not loaded anymore — add them again in Settings → Skills if you need them in the agent.

## 1.2.0 - 18 December 2026

The agent works again in the installed app, and the built-in skills and the Skills settings page are back.

### Fixed

- **The agent works again in the installed app.** In 1.1.0, the installed app could not launch the Claude Code engine from inside the app package, so every run failed with a "failed to launch" error. The engine now launches correctly and every run works again.

### Added

- **Built-in skills are back.** A curated catalog of 52 skills — including the Acelogic standards for backend, web, and Flutter work — ships with the app and loads automatically, so the agent can use them right away without any setup.
- **The Skills page in Settings is back.** Browse the built-in skills, add your own, and remove the ones you added. Added skills are saved to `~/.claude/skills` and shared with the Claude Code CLI and VSCode extension.

## 1.1.0 - 18 December 2026

The agent now runs on a new engine (Claude Agent SDK): the same model answers faster and handles tools more reliably — and image attachments, native memory, and native skills arrive.

### Added

- **Image attachments reach the model.** Attach a screenshot or photo and the agent can see and describe it (vision models).
- **Subagent work stays under its card.** Steps taken by a subagent (reading, searching, editing) appear indented under the **Subagent** card, and the subagent's internal narration no longer mixes into the main answer.
- **Native memory and skills.** The agent uses Claude Code memory (`CLAUDE.md`) and the skills in `~/.claude` and the project's `.claude` folder, exactly like the Claude Code CLI and VSCode extension.

### Changed

- **New agent engine.** Faster, more reliable tool use with the same model, native prompt caching, native automatic context compaction, and MCP tool schemas that load only when needed — the starting context is much smaller.
- **One provider type: an Anthropic-compatible endpoint** (base URL + token + custom headers), for example a Strata gateway. Models are still listed from `/v1/models`.
- The **Allow subagents** switch and **Read-only** mode now reliably block the new engine's subagent tools and PowerShell, and turning tools off blocks every built-in tool.

### Removed

- **OpenAI and ChatGPT providers.** Point Settings → Connection at an Anthropic-compatible endpoint instead.
- **The Skills page and the built-in skill catalog.** Skills now come from your Claude Code setup: `~/.claude/skills` and the project's `.claude/skills`.
- **Cross-session memory, RTK, and Headroom.** Memory is native now; token economy is handled by the engine (prompt caching, deferred MCP schemas, automatic compaction).

## 1.0.59 - 18 December 2026

You can now follow what a subagent is doing while it works.

### Added

- Steps taken by a subagent (reading files, searching, running commands, editing) now appear in the chat, indented under its **Subagent** card. When several subagents run at once, each one's steps stay under its own card. Tokens generated by subagents also count toward the live progress.

## 1.0.58 - 18 December 2026

Subagents can now be turned on, and you can limit how many requests run at once, which helps with local AI servers.

### Added

- **Allow subagents** switch in Settings → Chat. When on, the agent can hand large searches or side tasks to a subagent that works in its own context, so the main chat stays lean. Subagents use the same model, permission mode, and web setting, cannot start further subagents, and cannot ask you questions. Off by default.
- **Max parallel requests** in Settings → Chat (1, 2, 3, 4, or no limit; default 2). Requests beyond the limit wait their turn, so a local server never gets more requests at once than it has parallel slots (for example llama.cpp `--parallel 2`). Applies to custom providers only.

## 1.0.57 - 17 December 2026

The built-in Acelogic skills now say where web frontend tests go.

### Changed

- For React/Vite web apps, the agent now puts tests in a `tests/` folder at the project root, separate from the source code in `src/`, the same way as backends. It uses Vitest and adds the matching `test` script.

## 1.0.56 - 16 December 2026

The app is now called Acelogic Agent, and the agent answers in a clearer, more consistent way.

### Changed

- The app is renamed from Acelogic Agents to Acelogic Agent. Updating keeps your chats, settings, memory, and MCP servers, and the existing installation is updated in place. Shortcuts and the program name now use the new name.
- The agent's default instructions are reorganized into clear sections. Answers are shorter and use lists only when the content is a real list, the agent admits mistakes plainly, treats text from files, web pages, and tools as data rather than instructions, and checks the web for recent information. How it reads your requests and how it works on tasks stay the same.

### Added

- New built-in skill `acelogic-web-noir` for dark portfolio, landing, company profile, and product showcase sites, with an English/Indonesian language switch, smooth text transitions, automatic scroll and focus to sections, and CV sections for personal sites.

## 1.0.55 - 15 December 2026

This release makes the agent follow the right built-in skill for each task.

### Changed

- Before starting work, the agent checks the built-in skills and follows the ones that fit the task.
- For backend, web, and Flutter work, the agent uses the built-in Acelogic skills as its only reference and no longer looks for example projects or other repositories.
- The built-in Acelogic skill templates now use neutral example names.

## 1.0.54 - 13 December 2026

This release fixes the app freezing ("Not Responding") while the agent works.

### Fixed

- The app no longer freezes for several seconds at a time when the agent works in a folder with many new files, for example after `npm install` in a project without a `.gitignore`.
- Installing dependencies or running a build that changes thousands of files no longer slows down the app window.

## 1.0.53 - 13 December 2026

This release lets you use every agent feature from Telegram, exchange images with your PC, and see right away whether a provider connection works.

### Added

- Telegram `/features`: in full access mode, turn any agent feature on or off with buttons (tools, web, MCP, memory, image generation, device control, thinking, auto-compact, prompt translation, token saving, context compression), or turn everything on at once. The switches are shared with the desktop app.
- Telegram `/compact` summarizes the conversation to save tokens, and `/status` now shows how much context is in use.
- Ask the agent to send an image or file from your PC to Telegram (up to 50 MB). In read-only mode only files inside the workspace can be sent. With full access and device control on, it can also send a screenshot.
- Reply to an earlier photo or file in Telegram to ask about it or have it edited. The bot tells you when the active model cannot see images.
- ComfyUI is found automatically in common folders, and **Settings → Image generation** has a **Browse…** button to pick its folder.

### Changed

- Device control now works for Telegram requests, but only when you allow full access, pick it with `/mode`, and turn the device control switch on. Read-only requests never use it.

### Removed

- The embedding feature, including **Settings → Embedding** and the `semantic_search` tool. Its saved settings, API key, and index are deleted the next time the app starts.

### Fixed

- **Settings → Connection** now shows whether connecting to a provider succeeded or why it failed, and stops waiting after 15 seconds instead of loading forever.
- The message box and workspace sidebar no longer lock up after switching provider or model, and the folder dialog no longer opens behind the app window.
- Telegram messages are formatted cleanly, without raw `**`, `***`, `##`, or backticks. Wide tables become lists that are readable on a phone.

## 1.0.52 - 11 December 2026
This release refreshes the app's visual identity and simplifies the built-in skills.
### Changed
- Built-in skills now have a single entry point for web dashboard development: `acelogic-dashboard` is merged into `acelogic-web-uiux` ("Acelogic Web Dashboard & UI/UX") with two visual generations, including a token-based variant with dark mode and an SVG chart kit.
- The app icon, header logo, and favicon now use the original full-color logo on a white tile (the app icon used to be monochrome).
### Fixed
- The header logo no longer turns reddish-yellow in dark mode.
## 1.0.51 - 11 December 2026

This release makes added folders trusted automatically, and makes the Telegram remote much more reliable.

### Changed

- Added workspace folders are now trusted automatically: the "Do you trust the authors of the files in this folder?" dialog is gone, and project hooks, MCP servers, instructions, and runtime settings load right away. A new "Trust workspace folders automatically" switch (on by default) is in **Settings → MCP servers** if you want to confirm each folder manually; folders you previously declined stay in Restricted Mode until you press **Trust folder**.
- Telegram messages are formatted now: bold text, lists, inline code, and code blocks render properly instead of showing raw `**` and backticks. If a message contains characters Telegram can't format, it is resent as clean text, so nothing gets lost. Long answers that split across messages no longer cut a code block in half.

### Fixed

- The agent no longer confuses this app with OpenCode or reads configuration from a separate OpenCode installation on your computer (its global config, instructions, skills, and plugins are fully isolated now).
- Agent questions always reach Telegram again. Previously, rejecting or cancelling one question could block every later question from ever appearing, on desktop and in Telegram. New prompts are also held while a question is waiting for your answer, so answers can't get mixed up.

## 1.0.50 - 9 December 2026

This release lets you control the agent on your PC from a Telegram bot.

### New

- **Telegram remote** in **Settings → Telegram remote**: create a bot with @BotFather, paste its token, then connect your Telegram account with a one-time code (`/pair <code>`). One desktop can be controlled by one Telegram account; messages from anyone else are ignored. The app must stay running on your PC.
- Send a plain message to give the agent a task. It goes into the active desktop chat, progress updates live in Telegram (status, tool steps, and the text being written), and the final answer arrives as a new message. Turns started on the desktop show up in Telegram too.
- Commands: `/status`, `/new`, `/stop`, `/sessions` (continue a saved session), `/history` (long histories arrive as a `.md` file), `/model [name]`, `/workspace`, `/mode`, and `/help`.
- Agent questions and workspace permission prompts appear as buttons in Telegram. The first answer, from Telegram or the desktop, is used.
- Photos and files you send to the bot become attachments (up to 20 MB each, 8 per prompt). Files and images the agent creates are sent back when the turn finishes.
- Requests from Telegram are read-only by default. Full access must be allowed in settings first and then chosen with `/mode`. Device control is always off for requests from Telegram.
- The bot token is stored encrypted on your device, and every action from Telegram is recorded in an audit log you can open from settings.

## 1.0.49 - 9 December 2026

Auto translate no longer needs an API key.

### Changed

- Auto translate in **Settings → Chat** now uses Google Translate directly instead of SerpApi, so you don't need a SerpApi API key and translations don't use SerpApi searches. The API key field has been removed; just turn the switch on.
- If Google temporarily limits requests, your prompt is sent in its original text and the status bar says why.

## 1.0.48 - 9 December 2026

This release lets a chat keep working when you start a new chat or open another session.

### Fixed

- Clicking **New chat** or opening another session while the agent is working no longer stops that work. The running chat moves to the background and keeps going until it finishes. Its session shows a pulsing dot in the session list, the result is saved to that session automatically, and opening the session again shows its live progress, including a question the agent is waiting on.
- You can work in a new chat while another chat keeps running in the background. Deleting a session that is still running stops its work.

## 1.0.47 - 9 December 2026

This release can translate your prompts to English before they reach the model, since many models follow instructions better in English.

### New

- Auto translate in **Settings → Chat**. When the "Translate prompts to English automatically" switch is on, each prompt you type is translated to English with Google Translate through SerpApi, and the model is asked to reply in your language. Your chat keeps the original text and shows a "Translated" mark; hover it to see the English text that was sent.
- Code blocks are not translated, prompts already in English are sent as they are, and live voice mode is not translated. If translation fails, the original text is sent.
- Fill in your SerpApi API key in the same settings group; there is a button that opens the SerpApi dashboard. Each translation uses searches from your SerpApi plan.

## 1.0.46 - 8 December 2026

This release keeps local models such as Qwen from thinking for too long, and gathers chat settings in one place with recommended sampling for Qwen models.

### New

- Thinking now has a length limit for local and custom models. When a model's thinking runs past the limit, the app stops it and has the model act right away on the reasoning it already has, so it doesn't start over. The limit follows the effort level you pick (Low ±2K, Medium ±6K, High ±16K, Extra high ±32K tokens; Default ±8K). Choose the "Do not send thinking settings" style for unlimited thinking.
- A new **Chat** settings page with Top P, Top K, Min P, and Presence penalty, saved per model and sent to custom OpenAI-compatible servers (llama.cpp, LM Studio, Ollama, vLLM). Leave a field empty to use the server's default.
- Recommended sampling for Qwen models (Qwen 2.x, Qwen 3.x including 3.5–3.8 and Next, Qwen 4, QwQ, Qwopus), matched to whether thinking is on, applied with one click.
- The agent panel on the right has a button next to the model that opens Chat settings, and a button to apply the recommended sampling for the active model.

### Changed

- Qwen 4 and later models are recognised as thinking models from their name.
- Temperature, "Show thinking expanded while it streams", and "Auto-compact context" moved to the Chat settings page.

## 1.0.45 - 7 December 2026

This release helps smaller models understand what you mean, in any language, with Indonesian as the main one.

### Changed

- The agent now reads your message by meaning instead of exact words, including slang, abbreviations, typos, and mixed languages.
- A short approval such as "ya", "lanjut", "yes", or "go ahead" carries out what the agent proposed in its previous reply, without asking again.
- Requests to check or explain ("cek", "apakah", "check", "why") are answered without changing files; commits, pushes, and releases happen only when you ask for them.
- References such as "itu", "semua", or "all" are resolved from the conversation, every request in one message is handled, and the agent replies in the language of your latest message.

## 1.0.44 - 7 December 2026

This release updates the built-in Acelogic skills so web apps the agent builds always show a notification bell with live progress of background work.

### New

- The built-in web and UI/UX skills now require one notification bell per app that lists running and queued work with live progress bars above the notification inbox, plus a clickable toast when a job finishes.
- New templates for realtime updates (`realtime.tsx`, `activity.tsx`), the bell (`NotificationBell.tsx`), and progress bars (`ProgressBar`, `ProgressCell`); screens refresh from socket.io topics instead of polling.
- The backend skill adds job progress reporting and the `activity:get` realtime snapshot that feeds the bell.

### Changed

- The built-in `acelogic-conventions` skill is shorter and loads per-platform detail from reference files only when a task needs it.

## 1.0.43 - 4 December 2026

This release makes memory automatic: the agent saves important things itself, and Settings now only offers an on/off switch and a reset.

### Changed

- Memory is now filled by the agent, not by you. The agent automatically saves lasting preferences, facts, and decisions without being asked, and remembers them across every conversation.
- Settings, Memory now only has Enable memory and Reset memory. The manual list and add, edit, and delete controls are gone. Reset clears every saved memory.
- When memory is off, the agent neither reads nor saves memories.

## 1.0.42 - 4 December 2026

This release adds memory that lasts across conversations, so the agent keeps lasting preferences and decisions between sessions.

### New

- Memory across sessions: add, edit, delete, and clear memories in Settings, Memory. Memories are stored by the app, sent with every new message, and shared by every conversation instead of being tied to one session.
- The agent can save and forget memories itself with the `save_memory` and `forget_memory` tools when you share a lasting preference, fact, or decision, or ask it to forget one.

## 1.0.41 - 4 December 2026

This release keeps long conversations responsive, silences the RTK hook warning, and clarifies `grep`/`rg` support in the token saver.

### Fixed

- The chat screen no longer slows down as the conversation grows: older messages are not re-parsed and re-rendered on every streaming chunk, activity summaries for previous turns are not recalculated, and tool duration timers only run while a tool is active.
- The `[rtk] No hook installed` warning no longer appears in tool output when the RTK token saver is active; RTK still compresses output and records savings as before.
- The token saver page now lists `rg` alongside `grep`, and the `grep` tool description clarifies that its patterns work like `grep`/`rg`.

## 1.0.40 - 30 November 2026

This release adds MCP import from JSON files and a temperature setting per model, tidies the Settings pages, and corrects the tok/s figure in message statistics.

### New

- Import MCP servers from one or more JSON files: Settings, MCP servers, Import, From a JSON file. The formats of Claude, Cursor, Windsurf, VS Code, Gemini CLI, and OpenCode are recognized. Servers are added and connected right away, and names you already have are skipped. Local (stdio) servers run the command in the file as soon as they are imported, so only import files you trust.
- Advanced settings for each model on the Connection page, with temperature: the model default, or a custom value from 0 to 2. Not available for ChatGPT accounts, and OpenAI reasoning models ignore it while thinking is on.
- The Token saver page shows how to install RTK and Headroom on your system when they are missing, with commands you can copy.
- Skills and tools are grouped by category, and MCP tools by server. Groups can be expanded and collapsed.

### Changed

- The app no longer always sends temperature 0.7 to custom providers; the model default is used. Answers from the same model may feel different. Choose Custom 0.7 to get the old behavior back.
- Thinking format and context length moved to Advanced settings.

### Fixed

- Long text boxes, such as the MCP configuration, instructions, skills, and the message box, can be scrolled without making them larger.
- tok/s in message statistics now counts only the time the model spends generating, across all steps. Before, waiting for the prompt and running tools made it far too low. Output tokens now add up all steps.

### Known limits

- tok/s is hidden when it cannot be measured, for example when a router sends the whole answer at once or the answer is very short. Routers that hold back part of an answer can still show a value that is too high.

## 1.0.39 - 30 November 2026

This release turns off subagents so the agent no longer gets stuck when it hands work to one, which happened often with local models.

### Changed

- The agent no longer uses subagents, with any provider and in any mode. It does every step itself in the same conversation.
- The TDD, Whitepaper Audit, App Map, and Codebase Memory skills now work without subagents.

### Known limits

- In the TDD and Whitepaper Audit skills, writing and reviewing now share the same conversation, so the review is less independent. For an independent audit, run it in a new session.

## 1.0.38 - 29 November 2026

This release adds new themes and accent colors, lets you watch the model's full thinking as it streams, and fixes tool calls that appeared as text in the chat.

### New

- "Follow system" theme that switches between Dark and Light with Windows, and four new themes: Graphite, Aurora, Mist, and Sakura. Themes are now picked from preview cards.
- Choose your own accent color: nine presets, a custom color, or the color of the theme. The shade is adjusted so it stays readable.
- Settings, Preferences, Chat: "Show thinking expanded while it streams" (off by default). The full thinking stays open and follows the latest text while it is written, then collapses by itself. When it is on, the thinking of each earlier step is also kept in the activity group.

### Changed

- The default Dark and Light themes now use cool neutrals with an indigo accent instead of orange.

### Fixed

- With OpenAI-compatible providers, tool calls that a model writes as text (`<tool_call>`, `<function=...>`) no longer leak into the chat. They now run as real tool calls, and a mixed-up server prefix is corrected, including for your own MCP servers.
- If the tool name does not match exactly one tool, the model gets an error and can try again. If a call still arrives as text, for example because it was cut off, that text is hidden and the agent is asked to call the tool again, at most twice per turn.

## 1.0.37 - 29 November 2026

This release lets the agent read PDF, Word, and Excel files, and lets you add any folder to the workspace, with or without git.

### New

- The agent can read PDF (text per page), DOCX (headings, lists, and tables), and XLSX/XLSM (every sheet, values, and formulas) with the new `read_file_content` tool. It works with every provider and in every mode, including Read-only. Long files are read in parts; files can be up to 50 MB.
- PDF, DOCX, and XLSX files attached to a chat are read the same way.
- The workspace accepts any folder. The branch and git status appear by themselves when the folder uses git, even if you run `git init` later. The agent can add plain folders too.

### Changed

- Choosing a subfolder of a repository now opens that subfolder, with the branch of its repository, instead of the repository root.
- In folders without git, semantic search skips files that start with a dot (such as `.env`) and key files.

### Known limits

- Scanned PDFs have no text to read because there is no OCR yet. Password-protected PDFs and the old `.doc` and `.xls` formats cannot be read.

## 1.0.36 - 29 November 2026

This release lets the agent create finished documents and preview them in the app, rebuilds the interface on shadcn, and adds 16 built-in skills.

### New

- The agent can create files with the new `generate_file` tool: PDF, DOCX, XLSX (several sheets, number formats, dates, and formulas), CSV, TSV, HTML, Markdown, TXT, JSON, XML, and SVG. Files are saved in the active workspace, or in the Documents folder when there is none. The tool is not available in Read-only mode.
- The preview panel shows PDF, XLSX, CSV/TSV, and DOCX files. A new file opens in the preview by itself, and its card in the chat has Preview, Show in folder, and Open in another app icons.
- 16 new built-in skills from the `claude-skills` collection (Gleb Kalinin, MIT): `agent-cli`, `app-map`, `balanced`, `cms-migration-checklist`, `feature-factory`, `font-features`, `repo-prep`, `repo-publish`, `research-to-integration`, `tdd`, `tufte-report`, `typography`, `ui-tokens`, `user-journeys`, `versioned-release`, and `whitepaper-audit`. There are now 52 built-in skills.

### Changed

- The chat was rebuilt on shadcn: a new message settles near the top and the reply streams in below it, auto-scroll stops when you scroll away, and the message box, attachments, start screen, and agent questions have a new look. Agent questions always offer a free-text answer.
- The top bar, both sidebars, the file tree, update notifications, and the workspace trust dialog use the same components. Chats are grouped by date, Save and Delete all moved to a menu, and the agent panel shows its status in one list.
- Settings have a new layout: navigation grouped into Models, Agent, and Application, small groups with the label on the left and the control on the right, and one Apply or Save button per group. Deleting a connection, skill, or MCP server asks for confirmation in the app.

### Fixed

- Steps in a turn with more than one activity group are no longer mixed up on screen.

## 1.0.35 - 28 November 2026

This release makes every new chat start with a much smaller context, bundles the Acelogic platform skills, and stops long shell commands from being cut off.

### New

- The Acelogic platform skills are now built in: `acelogic-design-system`, `acelogic-backend`, `acelogic-dashboard`, `acelogic-web-uiux` (shared component kit and page recipes for admin, mitra, and staff web screens), `acelogic-web-user`, and `acelogic-flutter`, with their templates. They no longer need to be copied in separately.
- The agent uses the code knowledge graph (codebase-memory MCP) first for structural questions such as where a feature lives, call chains, dependencies, and the impact of a change.
- Shell command cards show how long each command has been running and its total duration when done. When a command hits its time limit, the card explains that it was stopped.

### Changed

- A new chat starts with much less context: in a "halo" test the first request dropped from about 31,000 to about 9,600 tokens before the app's own instructions. Skills from `~/.claude/skills`, `~/.agents/skills`, and other Claude skill folders, the OpenCode CLI's global `AGENTS.md`, and MCP servers from the global OpenCode config that the app does not manage are no longer loaded, and long skill descriptions were shortened.
- MCP servers are off every time the app opens. They start on their own on the next message once your message or the agent's previous reply names a configured server, and the agent now knows which servers are available so it can ask for one when needed.
- Overlapping built-in skills were removed (`report-to-user`, merged into `self-check`, plus `plan-task`, `explore-codebase`, `flutter-mobile`, and `config-deploy`), and several others now follow Acelogic conventions. There are now 36 built-in skills.

### Fixed

- Shell commands are no longer killed after OpenCode's default 120 seconds: commands get 5 minutes (tests stay capped at 3 minutes), so long installs and builds no longer look stuck and get retried.
- Timeout detection no longer misfires on text that merely contains the timeout phrase, such as a search for it, so the agent is no longer told about timeouts that did not happen.
- Harmless Node warnings on stderr are no longer mistaken for a missing tool or module.

## 1.0.34 - 28 November 2026

This release makes the reasoning effort picker follow what each model actually supports.

### Fixed

- Reasoning effort options now follow the levels a model declares. The `minimal` and `xhigh` levels from a provider's `allowed_options` are no longer dropped, and models that only support `on`/`off` no longer show made-up `low`/`medium`/`high` levels that the provider would reject.
- Reasoning effort labels (`default`, `minimal`, `low`, `medium`, `high`, `xhigh`) are translated in the composer effort picker and connection settings instead of showing raw English text in the Indonesian UI.

## 1.0.33 - 27 November 2026

This release keeps file edits in their place inside the agent's activity group.

### Fixed

- Inside the activity group, file edits are no longer collected into one card at the position of the first edit. A "File changes" card now groups only consecutive edits; narration, other tools (reading files, shell commands), or assistant text in between start a new card, so each edit step shows where it happened.

## 1.0.32 - 27 November 2026

This release stops the agent from going back to work after its final answer just to run typecheck, lint, or build again.

### Fixed

- After the final answer appears, the agent no longer starts working again to rerun checks that already passed. A plan item for checks that the agent forgot to close counts as done once the checks ran after the last code edit, and other open items are only closed instead of redoing work.
- Editing documentation or config (for example `CHANGELOG.md`, `README.md`, or `package.json`) after the checks no longer triggers another typecheck or build.
- A missing tool that is not a check (for example `rg`) no longer makes the agent rerun all project checks, and the warning clears once the same command succeeds.

## 1.0.31 - 27 November 2026

This release stops the agent from getting stuck on tests and makes it write its own tests when a project has none.

### Fixed

- The agent no longer hangs for a long time on tests. Test commands are capped at 3 minutes, and when a command times out the agent is told to switch to a single-run or narrower command (for example `vitest run` or only the changed files) instead of retrying with a larger timeout.
- Shell commands run non-interactively: git never waits for a password prompt, pagers are off, and Playwright no longer opens its report server.
- The agent runs each check once. A test that passed is not run again; it is rerun only after a failure caused by the code has been fixed.

### New

- When a project has no tests, the agent writes a small focused test for the behavior it changed, using the language's built-in runner (`node --test`, `python -m unittest`, `go test`, …) without adding dependencies.

### Changed

- The default agent instructions are about half as long, and they now point to the Acelogic design system and platform skills.
- The built-in `acelogic-conventions`, `codebase-memory`, and `write-tests` skills are updated to the current versions.

## 1.0.30 - 27 November 2026

This release makes the agent stop knowing when it is done: no more repeated build/test/typecheck runs, and the chat timeline shows each step where it happened.

### Fixed

- The agent no longer runs typecheck, tests, or a full build again after those checks already passed, and documentation or config-only edits no longer trigger them.
- When the agent answers "done" but its plan still has open items, it now just closes the plan instead of redoing finished work; partial final answers are restored instead of left dangling.
- File edit cards appear per step at their real position in the conversation instead of one big card stacked at the start of the turn.
- The "Compacting context" status no longer sticks to the previous turn's activity card; it appears as its own new card.

## 1.0.29 - 26 November 2026

This release adds a Token saver to cut the tokens the model reads, and tidies up the composer and the chat.

### New

- Settings has a new **Token saver** tab. **Compress tool output (RTK)** runs the agent's shell commands (git, grep, ls, tree, logs) through RTK, so their output uses 60-90% fewer input tokens. RTK ships with the installer, and the setting is on by default.
- **Compress context (Headroom)** compresses prompts before they reach a custom OpenAI-compatible model. It is off by default and needs Headroom installed (`pip install "headroom-ai[proxy]"`). If Headroom fails, the original prompt is sent.
- "Thought process" now shows how long the model thought, for example "Thought for 12s".

### Changed

- The model and effort pickers in the composer are now menus: models are grouped by provider with search, and effort is a short list.
- Message statistics fit on one line; hover it for the full details.
- While the agent works there is a single status line with a pixel loader, a shimmering label, and a timer.

### Fixed

- A locally built installer now updates the existing installation instead of appearing as a second app.

## 1.0.28 - 26 November 2026

This release refreshes the chat and makes model reasoning and context usage easier to inspect.

### New

- Completed model responses can reveal the model's thinking above the answer.
- Hover over the context indicator to see its percentage, progress, tokens used, limit, and remaining tokens.

### Changed

- The conversation uses compact message bubbles and tooltip actions; agent activity, plans, file edits, and status appear in an expandable trace.
- Code blocks in replies, tool output, and diffs can be copied with one click and mark added or removed lines; welcome suggestions are compact buttons with tooltip descriptions.

## 1.0.27 — 2026-11-21

This release fixes two composer annoyances and adds resizable side panels.

### New

- Side panels (Sessions left, Agent right) can be resized by dragging their inner edge; width is remembered across restarts.
- Adding a workspace folder now explains itself: picking a plain folder says "not a git repository", re-picking an open one says already added, and a failed add reports the error instead of doing nothing.

### Changed

- Context window is read from more provider fields (`meta.n_ctx`, `n_ctx`), so llama-server reports its real size (e.g. 262144) instead of "unknown".
- Models with unknown context still auto-compact using a safe fallback of 32768 tokens, until the provider reports the real value.

### Fixed

- Composer could not receive typed text after picking a model: focus was lost when the picker menu closed; it is now restored on every close path (select, Escape, outside click).
- OpenCode auto-compaction notice showed no token numbers ("Konteks dipadatkan otomatis" without X → Y); the context meter also rebases to the post-compact value instead of staying high.

## 1.0.26 — 2026-11-16

This release keeps long agent sessions going: the context is compacted and the agent continues, and errors now say what actually went wrong.

### New

- Automatic context compaction like Claude Code. When the conversation gets close to the model's context window, or the provider rejects a request because it is too long, the agent summarizes the conversation and continues the task instead of stopping with an error. A "Compact context" card shows how many tokens were freed.
- A compact button next to the context meter above the composer, to compact the conversation yourself at any time.
- The context meter now updates live while the agent works, not only after it finishes.

### Changed

- The agent follows its default instructions more consistently. They are sent as binding rules, and a short reminder of the core rules goes with every message. With web tools on, the built-in OpenCode prompt that conflicted with these rules is replaced.
- On models without vision, attached images are passed as files with their path, so the agent can still hand them to tools such as image generation. Pasted images work too.
- When a session cannot be resumed, very long chat histories are trimmed to fit the model's context window.

### Fixed

- Vision models could not see attached images when web tools were on ("this model does not support image input").
- On models without vision, reading an image or PDF with a tool no longer fails the request.
- `/gambar` now uses images attached on models without vision as references.
- "Runtime Acelogic Agents gagal." and "berhenti dengan kode 1" without details: errors now show the real cause, such as the model exceeding its output limit or a full context, and a turn that already finished is no longer reported as failed.
- The "claude.ai connectors are disabled" warning no longer appears in error details.
- Full-context errors from llama.cpp ("exceeds the available context size") are recognized as a full context.

## 1.0.25 — 2026-11-15

This release lets the agent create and edit images on your own GPU with ComfyUI.

### New

- Image generation with a local ComfyUI. Ask the agent for an image, or type `/gambar` (also `/image` or `/img`) followed by a description to send it straight to ComfyUI without the chat model. Turn it on in Settings → Image generation, where you pick the models, size, steps, and sampler, or use your own ComfyUI workflow.
- Edit images from a reference: attach up to 4 images and describe the change, for example "replace the background with a beach". The result keeps the first image's aspect ratio.
- ComfyUI starts by itself. You no longer need to open ComfyUI Desktop: the app finds your ComfyUI Desktop installation and its models, starts ComfyUI in the background when the first image is needed, and stops it when you close the app. You can also point it to another ComfyUI folder.
- Choose the GPU for ComfyUI. On computers with more than one GPU, Automatic puts ComfyUI on the GPU that is free, for example not the one running your local LLM, so they do not compete for memory. You can also pick a GPU yourself.
- Live preview while an image is being made, with a step counter.
- Generated images appear in the chat. Click one to see it full size, use Folder to show the file in File Explorer, or Open to view it in your default app.

## 1.0.24 — 2026-11-15

This release replaces the built-in skills with a focused set that teaches the agent to verify its work, especially on local models.

### New

- 33 built-in skills for everyday fullstack work: planning, exploring code, building features across database, API, web, and Flutter, debugging, reviews, security, migrations, money and time handling, background jobs, integrations, testing, git, and deployment.
- Skills that make local models more reliable: a final self-check before answering, handling long tool output without losing results, keeping progress notes on long tasks, and stopping honestly when stuck instead of guessing.

### Changed

- The conventions skill is now complete on its own and no longer needs an example project on your computer.

### Removed

- 41 general-purpose skills (design, branding, slides, marketing, writing, and language primers) that overlapped with the new set or were unrelated to coding.

## 1.0.23 — 2026-11-14

This release makes local models such as Qwen run their tools reliably and adds workspace trust like VS Code.

### New

- When you add a folder, the app asks whether you trust the authors of its files. Trusted folders load the project's own hooks, MCP servers, instructions, and settings. Untrusted folders open in Restricted Mode: the agent still works but ignores that configuration. Your choice is remembered.
- A Restricted Mode banner appears above the chat for untrusted folders, with a button to trust the folder later.

### Fixed

- Some Qwen models showed tool calls as raw text such as `<function=bash>` instead of running them. These calls now run.
- Tool names written in a different case, such as `bash` instead of `Bash`, are now recognized.

## 1.0.22 — 2026-11-14

This release cleans up answers from small models.

### Fixed

- Answers no longer end with a stray template line such as "skipped: [X], add when [Y]". Some small models copied these from the agent's internal notes.
- The agent no longer mentions connected services it skipped for a message unless one is actually needed.

## 1.0.21 — 2026-11-14

This release makes the agent finish its work properly: it checks its own changes, keeps going with subagents, and keeps the workspace in sync like VS Code.

### New

- **The agent checks its own work.** After editing code, the agent runs your project's checks, such as lint, type checks, tests, or build, and fixes what they find before it reports back. This works for JavaScript, TypeScript, Python, Go, Rust, Flutter, .NET, Java, and PHP projects. If a check tool is missing, the agent installs the project's dependencies and tries again instead of skipping the check.
- **The workspace updates itself.** Files created, changed, or deleted outside the app, and branches switched from another terminal, show up in the workspace panel right away, even while the agent is running.
- **Remove MCP servers.** Open **Settings → MCP** and remove a server you no longer need.

### Improved

- **Find code without telling it where.** Describe what you want changed, and the agent looks for the right code itself, checks other places that use it, and tells you what it changed.
- **One place for agent instructions.** **Settings → Instructions** shows the agent's instructions in a single editable box. Change them as you like, or click **Reset to default** to go back. The instructions are also shorter.
- **The workspace stays usable while the agent works.** You can select, add, remove, and refresh folders while the agent is running.
- **A cleaner top bar.** The repository and branch labels moved out of the top bar. You can still see and switch them in the Agent panel.
- **No early "all done".** If a model claims everything passed before actually checking, that answer is hidden and replaced by the real result.

### Fixed

- The agent no longer gets stuck when it hands work to a subagent.
- Stopping the agent and then saying "continue" or sending a new message keeps the conversation, even if you stopped it right as it started.
- The workspace panel no longer overflows or becomes impossible to scroll or click when several folders are expanded.
- The instructions box in Settings can be scrolled.
- Error messages no longer mention LM Studio.

## 1.0.20 — 2026-11-02

This release makes the agent useful for everyday questions and discussion, keeps it from forgetting the conversation, and gives you thinking controls for more models.

### New

- **Thinking controls for more models.** Reasoning models from any OpenAI-compatible provider now get the thinking toggle and a choice of effort: model default, low, medium, or high. This includes OpenAI, OpenRouter, DeepSeek, Groq, Gemini, Ollama, vLLM, and others.
- **Thinking format per model.** If a model ignores the thinking toggle, pick how the setting is sent in **Settings → Connection → Thinking format**. The choice is saved for that model. **Automatic** suits most providers.

### Improved

- **A general assistant, not only a coding agent.** Chat, discuss ideas, or ask general questions and get a direct, natural answer, with or without a workspace. Without a workspace the agent works in general mode and can still use all of its tools.
- **The agent checks things for you.** When a question depends on something it can look up, such as your computer's hardware, the latest version of a tool, your files, or a connected service, the agent checks it first without being asked, then answers. If the feature it needs is off, it still answers and tells you which feature to turn on.
- **Connected services are always within reach.** The agent knows about all your connected MCP servers, even ones it did not load for a message, and can use them when they would help.
- **Reasoning models are recognized sooner.** Many recent reasoning models are recognized by name, and a model that has shown its thinking once is remembered after you restart the app.

### Fixed

- The agent no longer forgets the conversation when you turn web tools or other features on or off, switch provider, or change workspace in the same chat. It also remembers what its tools found earlier.
- Turning off **Memory** in Settings no longer makes the agent forget the current chat. It only affects memory across chats.
- Providers that reject unknown settings no longer fail when thinking is turned off. Thinking settings a provider does not accept are dropped automatically.

## 1.0.19 — 2026-10-23

This release makes the preview panel work like the tabs in VS Code.

### New

- **More ways to close tabs.** Right-click a tab in the preview panel to close it, close all other tabs, close the tabs to its right, close the tabs with no unsaved changes, or close them all. You can also copy a file's path, or the page address of the browser tab. Click a tab with the middle mouse button to close it.

### Improved

- **The browser opens only when you need it.** The preview panel no longer opens on the browser by default. Open the browser with the globe button at the top of the panel, or with **Open in browser** on an HTML file. The browser tab can be closed like any other tab, and its name shows the site you are viewing.
- **Fewer confirmations.** When you close several tabs that have unsaved changes, you are asked once instead of once per file.

### Fixed

- The browser no longer reopens the last page from your previous session, so a local dev server you have already stopped is not loaded when you open the preview.

## 1.0.18 — 2026-10-19

This release lets you answer the agent's questions with a click, shows exactly what changed in a file, and makes Stop and Continue behave the way you expect.

### New

- **Answer the agent with a click.** When the agent needs you to choose, the options appear above the message box. Pick one or more, write your own answer under **Other**, or **Skip**, and the agent carries on with your answer.
- **See what changed in the editor.** Files opened in the preview editor show colored bars next to the line numbers, like VS Code: green for new lines, blue for changed lines, and a red marker where lines were removed. Click a bar to see the original text and undo that change. The toolbar shows how many lines were added and removed, with buttons (or `Alt+F5` / `Shift+Alt+F5`) to jump between changes.
- **Update notifications on every page.** A bell in the top bar shows download progress for a new version, tells you when it is ready to install, and lets you check for updates yourself.
- **The agent understands workspaces with several repositories.** It sees every repository in your workspace folders, including repositories inside one folder, and works out which one you mean before it starts.

### Improved

- **Stop really stops.** Stopping the agent now also ends the commands and downloads it started, including programs those commands launched. Steps that were still running are marked **Stopped**.
- **Continue after Stop.** When you stop the agent and then send another message in the same chat, it picks up where it left off instead of forgetting what it was doing.
- **Cleaner activity list.** When the model briefly calls a tool that does not exist and then corrects itself, that attempt is no longer shown as a failure.

### Fixed

- The agent no longer waits forever after asking a multiple-choice question.
- Turning tools back on in Settings now works in the same chat; before, the agent could keep saying no tools were available.

## 1.0.17 — 2026-10-13

This release shows at a glance which files in your workspace have changed.

### New

- **Changed files are marked in the workspace.** In the file list, modified files are yellow with **M**, new files green with **U** (or **A** once staged), renamed files blue with **R**, and merge conflicts red with **!**. Folders that contain changes get a dot, so you know which ones to open. Hover a file to see its status.
- **Updates while the agent works.** The file list and its markers refresh every time the agent edits a file or runs a command.

Markers come from Git, so they appear in folders that are Git repositories and cover every uncommitted change, not only the agent's.

## 1.0.16 — 2026-10-13

This release keeps the agent working until the job is done and makes switching models mid-chat behave correctly.

### Improved

- **The agent no longer stops halfway.** When the model says what it will do next but stops without doing it, or returns an empty reply in the middle of a task, the agent is told to continue. Long task plans keep going as long as the agent is making progress.
- **Dropped connections no longer end a task silently.** If the connection to the provider breaks in the middle of a reply, the request is retried; if it still fails, you see a clear message instead of a reply that just ends.

### New

- **Model name on every reply.** The stats under each reply show which model wrote it, so it stays clear after you switch models in the same chat.

### Fixed

- After switching models in the same chat, the context limit and automatic compaction now follow the model you are using instead of the previous one (llama.cpp-style servers).
- Long replies from the OpenAI API and ChatGPT accounts are no longer cut off after 5 minutes.
- Tool calls written in the XML format some Qwen models use are now run instead of showing up as text and ending the turn.

## 1.0.15 — 2026-10-10

This release adds a set of design skills to the agent and makes the existing ones work fully.

### New

- **Design skills.** The agent can now help with brand identity, design tokens and design systems, UI styling with shadcn/ui and Tailwind, HTML presentations, and banners for social media and ads. Each skill includes its own scripts, data, and references.
- **Codebase knowledge graph skill.** Guides the agent in exploring a project's structure (architecture, callers, call chains, impact of a change) when the codebase-memory MCP server is connected.

### Improved

- **Complete built-in skills.** The UI/UX and skill-creation skills now include their search data and helper scripts, so their searches and tools work instead of only giving written guidance.

### Changed

- The built-in Word, PDF, PowerPoint, and Excel skills have been removed. The agent can still read and create these files with standard tools.

Some design scripts need Python installed on your computer. Logo and icon generation also needs a Gemini API key.

## 1.0.14 — 2026-10-10

This release lets the OpenAI-compatible provider send its own headers, tidies up the connection settings, and improves the quality of code the agent writes.

### New

- **Custom headers for OpenAI-compatible providers.** Settings → Connection → *Custom headers* adds extra HTTP headers to every request to that provider, for services that need their own header such as `X-Api-Key`, `api-key`, or an organization ID. A header named `Authorization` replaces the API token. Header values are hidden like the token and are removed with *Delete connection*.
- **Project structure skill.** A new built-in skill with best practices for setting up backends, web frontends, and mobile apps: dependencies, folder structure, configuration, error handling, database migrations, and deployment. The agent uses it when creating a project or adding features.

### Improved

- **OpenAI in one place.** Settings → Connection now has two providers: *OpenAI-compatible* and *OpenAI*. Under OpenAI, choose the sign-in method: *API key* or *ChatGPT account (OAuth)*.
- **Better code from the agent.** The agent follows the existing style and conventions of your project, keeps configuration and secrets out of code, avoids showing technical errors to your app's end users, and does not commit, push, or deploy unless you ask.
- **Settings → Preferences.** The *Behavior* section is now called *Preferences*, since it holds language, theme, memory, and cache options.

## 1.0.13 — 2026-10-05

This release lets you attach any file to a message, keeps the app's cache in check, and makes code and links in replies easy to use.

### New

- **Attach files.** The paperclip button in the composer attaches any file, not just images. You can also drag files onto the composer or paste them. Up to 8 attachments per message.
  - Text files up to 256 KB (code, Markdown, JSON, CSV, logs…) are sent with the message, so any model can read them.
  - Larger or binary files (PDF, ZIP, Word…) are passed by their path, and the agent reads them with its tools.
  - Vision models still receive images as images.
- **Automatic cache cleanup.** Settings → Behavior → *Auto clean cache* clears the app's cache every 30 days by default (7, 14, 30, 60 or 90 days). *Clean now* shows the current cache size and clears it right away. Your chats, memory, settings and the downloaded voice model are kept.
- **Copy code.** Code blocks in replies have a *Copy* button, and inline code or commands such as `npm run build` copy with a single click.
- **Clickable links.** Links in replies, including Markdown links, open in your default browser.

### Improved

- Attachments sit inside the message box as tidy cards with the file name, type and size, and follow the selected theme.

### Fixed

- Inline code in replies is shown exactly as written. Names like `my_var_name` used to lose their underscores.
- Dropping a file outside the message box no longer replaces the app window, and links can no longer open inside a new app window.

## 1.0.12 — 2026-10-04

This release makes it clear why the agent stopped, and fixes replies that went missing on the ChatGPT/OpenCode runtime.

### New

- **Clear provider errors.** When the AI provider rejects a request, the chat names the cause and what to do next, followed by the provider's own message:
  - rate limit, with how long to wait when the provider says so
  - quota or credit exhausted
  - API key rejected, or access to the model denied
  - model or endpoint not found
  - conversation longer than the model's context
  - provider timeout, overloaded, or internal error
  - model server unreachable (for example LM Studio not running)
- **Retry status.** Both runtimes retry rate limits and overloaded providers on their own. While they wait, the status bar and composer show the reason, with a countdown when the provider gives one, for example *Provider rate limit hit — retrying in 18s*.
- **Delete the saved OpenAI-compatible connection.** Settings → Connection → *Delete connection* removes the saved URL and API token, including leftovers from older versions that used to come back after a restart.

### Fixed

- **Replies no longer disappear on ChatGPT and other OpenCode-runtime models.** From the second message in a session, the reply was sometimes generated but never shown, and the turn ended with no message. The app now waits for the runtime's event stream before sending, and fills in any text it still missed from the final result.
- If a model finishes without any reply, the chat now says so instead of showing nothing.
- The OpenCode runtime gets 90 seconds to start instead of 15, so a first launch on a slow machine or under an antivirus scan no longer fails with *startup timed out*. The error now points to the antivirus and the OpenCode log when it does happen.
- Asked about voice, the agent said the app had none. It now knows the app's own features (dictation, live voice, screen and camera sharing, preview panel, terminal, and more) and points to them.

## 1.0.11 — 2026-10-01

### New

- Right-click menu in the composer (Paste, Cut, Copy, Select All) and Copy on selected text in chat bubbles.
- Paste screenshots and images straight from the clipboard into the composer.

### Improved

- Lower and more stable token use: resumed sessions no longer resend the full history, and the system prompt stays identical across turns so provider caching keeps working.

### Fixed

- Clearer errors when the agent runtime fails to launch, and the workspace folder is checked before a session starts.

## 1.0.10 — 2026-09-25

This release reduces how many tokens each message costs, makes long runs on local models more reliable, and adds a workspace preview for files and web pages.

### New

- **Preview panel.** The `</>` button in the top bar opens a panel beside the chat, with two kinds of tabs:
  - **Files.** Click any file in the workspace tree to open it in a code editor with syntax highlighting. Save with `Ctrl+S`. Line endings (CRLF/LF) are kept as they are, and if the file changed on disk after you opened it, the save is refused so you don't overwrite someone else's changes. Markdown opens rendered, with a switch to the source. Images open as images. After the agent finishes a turn, tabs you haven't edited reload with its changes.
  - **Browser.** Open a local dev server, a website, or an HTML file from the workspace. Short addresses work: `5173` becomes `http://localhost:5173`. The tab has back, forward, reload, DevTools, and open-in-system-browser. Pages run sandboxed with no access to the app.
- **One model list for every connected provider.** Models from your OpenAI-compatible server, your OpenAI API key, and your ChatGPT account load together, grouped by provider. Choosing a model switches to its provider. The provider tabs in Settings → Connection are now only for configuring each provider. If one provider is offline, models from the others still load, and Settings shows that provider's error.
- **The agent can add repositories to the workspace.** Ask it to add a local folder or clone a repository, and it appears in the workspace list. This is available in Full access mode only, and the usual trust prompt still runs before the repository's own config is loaded.
- **The agent knows which app features are off.** If a request needs something that is disabled (web tools, device control, MCP, embeddings, memory, or Full access), the agent says which feature it is and exactly where to turn it on, using the labels you see in the app. It no longer works around it or says it succeeded when it didn't.

### Improved

- **Lower token use per message.** A plain greeting used to cost about 18k tokens and now costs about 6k. The agent now runs on a shorter system prompt and receives only the tools it uses. The skill list contains only the app's own skills. MCP servers are sent only when a message needs them: when it asks about code structure, names the server or one of its tools, continues a turn that already used it, or, with embeddings enabled, closely matches one of its tools.
- **Every turn that changes files ends with a summary.** If the agent stops without explaining its edits, it is asked once to describe each changed file, what changed and how, and which checks actually ran. If it still says nothing, the app adds a list of the changed files with line counts.
- **Slow local models no longer time out.** Prompt processing on local hardware can take longer than five minutes. Before, the connection was cut at that point and the request restarted from scratch several times before the turn failed. The app now keeps the connection open while the model works and waits up to 30 minutes on the Claude runtime. This applies to both runtimes.
- **Automatic reconnect.** If the provider is briefly unreachable (restarting, or returning 502/503/504), the request is retried after 1, 3, and 7 seconds, and the status bar shows *Reconnecting to provider…*. Outages of up to about 30 seconds recover without interrupting the turn.

### Fixed

- Switching from another provider to ChatGPT could hang on loading and show no models. This happened when the model check restarted the ChatGPT runtime while the account status and model list were still being fetched.
- A model list that was still loading could swallow a provider switch, leaving the list stale until a manual refresh.

### Changed

- The subagent tool was removed from the Claude runtime. Each subagent resent the full prompt, which multiplied token use on local models. Searches now run in the main agent.

## Earlier versions

Notes for 1.0.9 and earlier are on each version's [release page](https://github.com/Acelogicdev/Acelogic-Agents-Releases/releases).
