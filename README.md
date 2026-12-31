# LocalMate AI

**A local-first AI workspace for Windows. Connect cloud or local models, work on projects, browse public websites, and operate selected computers with permission controls.**

[⬇ Download Windows v1.6.1 preview](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.6.1-windows-preview/LocalMate-AI-v1.6.1-Windows-x64.zip) · [Release notes](https://github.com/satyamk86480-bit/localmate-ai/releases/tag/v1.6.1-windows-preview) · [Matching editable source](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.6.1-windows-preview/LocalMate-AI-v1.6.1-Public-Source.zip)

![Actual LocalMate v1.6.1 dark model setup](model-studio-dark.png)

*Actual Chromium QA screenshot; the model names are test fixtures, not live API results.*

## New in v1.6.1

- **Model Studio:** select OpenAI, Claude or Gemini; paste your own key privately, retrieve listed chat-model candidates and pick one.
- **Local AI downloads:** list installed Ollama models, download a supported local registry tag with streamed layer progress, and automatically enable chat once the installation is verified.
- **Personal themes:** Dark and Light, 12 accent colors plus a custom picker. Your chosen theme and accent persist.
- **Limited / Full Access:** the app starts Limited. One explicit Full Access session grant skips repeated confirmations for eligible routine actions; sensitive, external-submit, payment, destructive, ambiguous, VM input, arbitrary MCP and system actions still require review or are blocked. Switch back to Limited to revoke the grant.

![Actual LocalMate light theme and color picker](model-studio-colors.png)

*Actual Chromium UI; shows accent options and test model setup state.*

## Features

| Feature | What it does |
| --- | --- |
| Local/API AI | Ollama, compatible local server, OpenAI, Claude, Gemini; installed Claude Code/Codex CLI. |
| Browser | Dedicated browser for public web tasks, selected Windows app controls. |
| Real / Virtual PC | Supervised real applications; isolated QEMU guest with configurable 1–8 GiB RAM, 1–4 vCPUs, 8–64 GiB sparse disk. |
| Coding workspace | Bounded text/code files, static syntax checks, backups and interactive CLI launch. |
| Specialist team | Planner, builder, reviewer and lead response. |
| Memory and tasks | Local history, projects, notes, reminders, reusable skills, scheduled read-only tasks. |
| AudioBridge | Optional local audio transcription and timing analysis. |
| Phone Connect | Owner-only Telegram text/voice notes and private browser room with short spoken turns and optional explicit camera frames. |
| MCP | Explicitly approved trusted localhost tools. |

## Quick start (Windows 10/11 x64)

1. [Download the Windows ZIP](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.6.1-windows-preview/LocalMate-AI-v1.6.1-Windows-x64.zip).
2. Stop existing LocalMate, extract it and double-click **LocalMate.exe**. No separate Python installation is required.
3. The local dashboard opens at `http://127.0.0.1:8877`.
4. Select an API provider, paste your own key into the password field and click **Connect & list models**. Select a model, then **Start chatting**. Keys stay in memory for this session; API usage may incur costs. Listing a model does not guarantee generation quota or compatibility.
5. Or install and start [Ollama](https://ollama.com/download/windows), choose **Ollama local**, select a model in the download menu, and click **Download model**. Confirm the disk/network use once. When verified installed, chat unlocks. Existing installed models can be selected directly. Custom GGUF files can be imported into Ollama/LM Studio externally and then selected via the local model list.
6. Use `LocalMate-Extras.bat` for optional AudioBridge/browser/phone setup. QEMU and guest OS ISO are separate; no model weights are bundled.

Windows launcher is unsigned. Check the SHA-256 in [release notes](https://github.com/satyamk86480-bit/localmate-ai/releases/tag/v1.6.1-windows-preview). Keep the main dashboard local.

## Build from source

Download the **matching v1.6.1 public source release asset** above, extract it, install Python 3.12 and use `LocalMate/START-WINDOWS.bat`. The included `MODEL-STUDIO.md`, `README.md`, and `PHONE-SETUP.md` explain configuration. `launcher/BUILD.md` documents the Windows launcher packaging and dependency checks. The older repository ZIP is retained as a separate v1.5 source snapshot; do not mistake it for the latest build.

## Verification and scope

- 84 Python regression/unit tests, 4 Go launcher checks, actual HTTP fixture and Chromium end-to-end UI tests passed, including Dark/Light and accent persistence, Full/Limited mode, credential entry, model lists, streamed local download progress, selection and chat.
- Provider and Ollama test responses used fixtures. Live API billing and full model-weight download not tested.
- [v1.6.1 hosted Windows smoke test passed](https://github.com/satyamk86480-bit/localmate-ai/actions/runs/52975774547): exact public release ZIP/EXE, dependency imports, actual native launch, Model Studio, access grant/revoke and idle model state, clean shutdown. Physical-PC mouse/keyboard controls and live provider credentials remain unverified.
- No unrestricted PC access, background cloud computer when PC is off, full-duplex native Telegram calls, remote PC control from phone, or guaranteed provider quotas. Phone requires private HTTPS and your own paired Telegram bot. Keep personal data and credentials local.

Source releases contain project code, not user data, tokens or model weights. No new project-wide license is granted; retained third-party notices apply.

Try the preview and [report reproducible issues](https://github.com/satyamk86480-bit/localmate-ai/issues) without sharing secrets.
