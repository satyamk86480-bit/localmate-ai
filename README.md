# LocalMate AI v1.5 — Dual Computer + Phone Connect

An original local Windows personal assistant. Use a downloaded Ollama model, compatible local server, or your own API provider. No subscription required by the application itself; provider and network costs may apply.

- Separate Real PC and QEMU Virtual PC modes. Configure virtual RAM 1–8 GiB, 1–4 vCPUs, and sparse 8–64 GiB storage; no fixed CPU/GPU percentage cap. QEMU and guest operating system are not included.
- Supervised PC/browser actions, local projects, notes, skills, scheduled read-only tasks and optional MCP/AudioBridge. No unrestricted remote PC access.
- Optional owner-only Telegram text and voice-note transcription; explicit private call invitations. Browser room has short mic/voice turns, local spoken replies, optional explicit camera frames; not a native Telegram or full-duplex video call. Private HTTPS route required for phone access. No remote PC tools from the phone room.

## Download and run (Windows 10/11 x64)

**[Download the one-click Windows ZIP (v1.5.1 preview)](https://github.com/satyamk86480-bit/localmate-ai/releases/download/v1.5.1-windows-preview/LocalMate-AI-v1.5.1-Windows-x64.zip)**

1. Extract the ZIP.
2. Double-click `LocalMate.exe` (Python and core dependencies are bundled).
3. Choose your own Ollama model or API provider. Use `LocalMate-Extras.bat` for optional API entry, Telegram, audio and browser setup.

The launcher is unsigned; verify its hashes in the [release notes](https://github.com/satyamk86480-bit/localmate-ai/releases/tag/v1.5.1-windows-preview). QEMU, AI model weights and optional audio models are separate.

### Source setup
Download [localmate-ai-source.zip](localmate-ai-source.zip), extract `LocalMate`, install Python 3.12 and run `START-WINDOWS.bat`. Follow included `README.md` and `PHONE-SETUP.md`; stop the old app before upgrading and preserve personal data separately. Never publish bot tokens or your data folder. For Phone Connect use `START-PHONE.bat` and your own bot.

## Verification
68 automated tests passed; real Chromium room tested synthetic microphone and camera frames with fixture model; previous v1.4 actual QEMU and Alpine console boot tested. Real Windows device, actual Telegram/live phone and private HTTPS network not verified.

**Windows packaging verification:** [GitHub Windows hosted runner passed](https://github.com/satyamk86480-bit/localmate-ai/actions/runs/52949754361): downloaded exact ZIP, verified hashes, ran the EXE, imported bundled dependencies, started the localhost dashboard, checked API state and shut down cleanly. Physical Windows PC controls and live provider/phone tests remain unverified.

The source archive remains separate from the Windows preview release. Runtime data, credentials, private test records and binaries are excluded from the source archive. This is not a hosted service.

Source ZIP SHA-256: `3f0122dea438df9277d4fcf101c8b9e64b2bbe21bac1ee50b80138576420e6d0`
