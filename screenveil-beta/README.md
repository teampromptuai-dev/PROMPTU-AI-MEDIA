<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="marca/screenveil-logo-oscuro.jpg">
    <img src="marca/screenveil-logo-claro.jpg" alt="ScreenVeil by PROMPTU AI STUDIOS" width="520">
  </picture>
</p>

# ScreenVeil · Closed Beta

**PROMPTU AI STUDIOS** · December 3–17, 2026 · 10 spots · Free

👉 **[Sign up here](https://tally.so/r/4axPdY)** · Beta access: [huggingface.co/spaces/PROMPTUAI/screenveil-beta](https://huggingface.co/spaces/PROMPTUAI/screenveil-beta)

Before you forward a photo, trust a voice note or open a PDF, run it through ScreenVeil. It tells you whether the file was generated or edited with AI, carries hidden data, or is unsafe to open. Every file gets a 🟢 🟡 🟠 🔴 alert and its SHA-256 fingerprint.

## What it checks

| File | What it looks for |
|---|---|
| Photos | AI-generated images, Google Photos and Samsung retouching, erased objects or backgrounds, C2PA credentials |
| Voice | Cloned voices (80 of 80 AI voices caught in internal tests; 2 false alarms on 110 real WhatsApp voice notes) and the AudioSeal watermark |
| Agent-to-agent sound | Gibberlink / ggwave, DTMF tones and ultrasound, with the decoded message |
| Documents | Macros, JavaScript, remote templates, executable attachments, PDFs modified after signing |
| Videos | Both the picture and the audio track |
| Archives and installers | Opens ZIP files and checks every file inside; shows whether installers are digitally signed and by whom. Anything that cannot be verified never shows as green |
| AI models | GGUF, PyTorch, pickle and safetensors files or a Hugging Face link: poisoned chat templates, code that runs on load, payloads appended to the model |

## How the beta works

1. Sign up (10 spots) and receive your tester code.
2. Complete 4 short missions:
   - **Mission 1 (Dec 3–5):** photos.
   - **Mission 2 (Dec 6–9):** voice.
   - **Mission 3 (Dec 10–13):** documents.
   - **Mission 4 (Dec 14–16):** videos and ZIP files.
3. On each result, tap **Was it right?** and tell us whether the verdict was correct.
4. Answer the final survey (Dec 16–17, 5 minutes).

**What you get:** complete 3 of the 4 missions plus the survey and receive 50% off a personal license, valid for 60 days after launch.

## Rules

- This is a beta: it can make mistakes, and that is why we need you.
- Files are analyzed and discarded. We only keep each file's fingerprint and verdict.
- Do not upload other people's files without their permission.
- Bugs or ideas? Open an *issue* in this repository or post in the beta page's [Community](https://huggingface.co/spaces/PROMPTUAI/screenveil-beta/discussions) tab.

---
PROMPTU AI STUDIOS · Guatemala · team.promptuai@gmail.com
