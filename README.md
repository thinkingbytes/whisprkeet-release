<div align="center">
  <img src="https://github.com/thinkingbytes/whisprkeet-release/releases/download/v0.2.1-1797121229/whisprkeet-header-highres.png" alt="whisprkeet" width="468">

  # Free offline dictation for your Mac

  **Your words, ready to use.**

  Speak into your editor, notes app, or a terminal connected over SSH.  
  whisprkeet turns speech into text on your Mac, even offline after setup.

  [Download for Mac](https://github.com/thinkingbytes/whisprkeet-release/releases/latest) · [Visit the website](https://whisprkeet.com/) · [All releases](https://github.com/thinkingbytes/whisprkeet-release/releases)

  Free to use · No subscription · Works offline

  <img src="https://whisprkeet.com/whisprkeet-menubar-preview.png" alt="whisprkeet menu bar app preview" width="720">
</div>

## Your voice, your workflow

- **Your words stay yours.** Speech recognition runs locally on your Mac. Once the model is installed, dictation works offline.
- **Ready when you are.** Use a shortcut with push-to-talk or toggle mode. The default shortcut is **Option–Shift–D**.
- **Speak into your tools.** Insert text into your focused app or copy it to your clipboard — useful for notes, editors, terminals, and AI tools.
- **Powered by Parakeet.** NVIDIA Parakeet speech recognition runs locally on Apple silicon through FluidAudio.
- **More than live dictation.** Transcribe an audio file locally, find recent transcripts, and export your history as CSV.

## Install

Requires an **Apple silicon Mac** running **macOS 14 or later**.

### Download the DMG

1. [Download the latest release](https://github.com/thinkingbytes/whisprkeet-release/releases/latest).
2. Open the DMG and drag whisprkeet into Applications.
3. Launch whisprkeet and allow microphone access. On first launch, the speech model downloads automatically (approximately 600 MB).
4. Press **Option–Shift–D** and start speaking. Direct insertion into your focused app also requires Accessibility permission.

An internet connection is required for the initial model download. After setup, speech recognition works offline.

### Install with Homebrew

```sh
brew install --cask thinkingbytes/tap/whisprkeet
```

The [Thinking Bytes Homebrew tap](https://github.com/thinkingbytes/homebrew-tap) installs the same DMG.

## Made for your train of thought

Dictate into a local terminal connected to a remote machine over SSH, without setting up audio forwarding. whisprkeet transcribes on your Mac and pastes the text into your focused app; your terminal and remote session must accept pasted text. [Read the SSH guide](https://whisprkeet.com/guides/voice-ssh-tmux/).

---

<div align="center">
  <a href="https://whisprkeet.com/">whisprkeet.com</a> · <a href="https://whisprkeet.com/privacy/">Privacy</a> · <a href="https://whisprkeet.com/terms/">Terms</a><br>
  Made by <a href="https://thinkingbytes.co.uk/">Thinking Bytes</a>
</div>
