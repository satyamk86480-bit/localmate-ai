# LocalMate AI

**Your local-first AI workspace for Windows. Chat, research, code, manage projects, and operate an approved browser or computer from one dashboard.**

[⬇ Download Windows v1.5.1 Preview](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.5.1-windows-preview/LocalMate-AI-v1.5.1-Windows-x64.zip) · [Release notes](https://github.com/satyamk86480-bit/localmate-ai/releases/tag/v1.5.1-windows-preview) · [Windows launch test](https://github.com/satyamk86480-bit/localmate-ai/actions/runs/52949754361)

![LocalMate dashboard showing specialist activity and chat](ui-preview.png)

*Actual browser QA screenshot from v1.3, with a test model and harmless MCP calculation. The newer v1.5 adds separate Virtual PC and Phone Connect panels.*

## Features

| Feature | What you can do |
| --- | --- |
| Local or API models | Select Ollama, an OpenAI-compatible local endpoint, or your own OpenAI, Claude or Gemini credentials. |
| Browser assistant | Open and inspect websites; approve click and form-fill actions. |
| Real PC | Supervised controls for selected Windows applications, with permission checks. |
| Virtual PC | Isolated QEMU guest; configure 1–8 GiB RAM, 1–4 vCPUs and 8–64 GiB sparse disk. |
| Coding tools | Manage a local coding workspace, run syntax checks and launch installed Claude Code or Codex CLI. |
| AI specialists | Planner, builder and reviewer passes followed by the lead assistant. |
| Memory and tasks | Local conversations, projects, notes, reusable skills, reminders and scheduled read-only tasks. |
| AudioBridge | Optional local audio transcription, timestamps and audio metrics. |
| Phone Connect | Owner-only Telegram text/voice notes and a private HTTPS browser room with short voice turns and optional camera frames. |
| MCP | Trusted localhost Streamable HTTP tools with explicit approval. |

## Quick start — Windows 10/11 x64

1. [Download the one-click ZIP](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.5.1-windows-preview/LocalMate-AI-v1.5.1-Windows-x64.zip) and extract it.
2. Double-click **LocalMate.exe**. The app opens its dashboard at `http://127.0.0.1:8877`.
3. Choose a model. Python and the core dependencies are bundled; model weights and Chrome/Edge are separate.
4. For local AI, install [Ollama](https://ollama.com/download/windows), then in PowerShell run:

   ```powershell
   ollama pull qwen2.5:3b
   ```

   Start Ollama, select **Ollama local**, enter `qwen2.5:3b`, and click **Check**. Alternatively select your own compatible API provider. The app has no subscription; external provider and network costs may apply.
5. Use **LocalMate-Extras.bat** for optional API setup, AudioBridge, phone setup and browser dependencies. The EXE is unsigned; compare the SHA-256 in the release notes before launching.

## Try your first tasks

- Ask for a study plan or project README.
- Turn on browser tools and ask for a public webpage summary.
- Create a project, save a note and add a reminder.
- Try the specialist team with a small coding question.
- Use Virtual PC only after installing QEMU and choosing an authorized guest OS ISO. Guest networking is off by default.
- For phone conversations, configure your own Telegram bot, pair locally and create a private HTTPS route. See PHONE-SETUP.md inside the source archive. Never expose port 8877 publicly.

## Developer installation

```powershell
git clone https://github.com/satyamk86480-bit/localmate-ai.git
cd localmate-ai
Expand-Archive .\localmate-ai-source.zip -DestinationPath .\source
cd .\source\LocalMate
.\START-WINDOWS.bat
```

The source route requires Python 3.12 and the dependencies described in the included README.md, PHONE-SETUP.md and setup scripts. The one-click ZIP above is simpler. Stop old instances before upgrading; preserve local data separately. Use your own local credentials; never publish them.

## Tested and current limitations

- 68 application regression tests; 4 launcher tests.
- [Hosted Windows runner launch verification](https://github.com/satyamk86480-bit/localmate-ai/actions/runs/52949754361): verified exact released ZIP, dependency imports, localhost dashboard and clean shutdown.
- Browser QA used synthetic mic/camera and fixture models; earlier QEMU/Alpine guest test used an actual VM.
- Physical Windows mouse controls, live API/Telegram and real phone networking are not yet independently verified.
- No unrestricted PC access, cloud computer while your PC is off, native Telegram calls, full-duplex video calls, or remote PC control from the phone room. QEMU, a guest OS ISO and optional local models are not bundled.

[Source archive](localmate-ai-source.zip) (SHA-256: `3f0122dea438df9277d4fcf101c8b9e64b2bbe21bac1ee50b80138576420e6d0`).

## Feedback

Try the preview and report reproducible setup problems in [Issues](https://github.com/satyamk86480-bit/localmate-ai/issues). Include OS, version and steps; remove personal data, bot tokens and API keys before sharing logs. Project source is public; no additional license grant is asserted.
