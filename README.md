<p align="center"><img src="docs/images/icon.png" width="128" alt=""></p>
<h1 align="center">Molva</h1>
<p align="center">Fast, private dictation for Apple silicon Macs. You speak, Molva types.</p>
<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

![Molva while recording](docs/images/overlay.png)

Hold a key, speak, release: the text appears at your cursor. Speech is recognized on your Mac by [tinyasr](https://github.com/dkaraush/tinyasr), so audio never leaves it.

> **This is a beta.** Everything is unlocked. When the stable version comes out, the beta will stop and ask you to update; after that, automatic editing, your own style, translation and splitting by speaker will be part of paid Molva Pro. Dictation and the Improve button stay free.

## Features

- **Dictation into any app**, with a live draft while you speak.
- **Audio and video transcription**: MP3, M4A, WAV, OGG, FLAC, MP4, MOV, MKV, WebM. An hour of audio took about 35 seconds on the developer's Mac.
- **Who said what**: transcripts can be split by speaker, and you can name them. Needs the Sortformer model (up to 4 people) or Community-1 (for big discussions); both run on your Mac.
- **75+ languages.** Russian, English and Ukrainian are built in; others download in the app (30–40 MB each).
- **Choice of speech models.** The built-in one is instant; Parakeet v3 and Whisper download if you want them. Molva measures your Mac and marks the one that suits it and your languages.
- **Dictionary** for names and terms. Correct a word right after it's inserted and Molva remembers it.
- **History and statistics**, stored only on your Mac.
- **Optional post-processing**: a language model fixes mistakes and removes "um" and repeats. It runs on your Mac, free and offline, or in the cloud through OpenRouter, OpenAI, Claude or Gemini with your own account. Do it for every dictation or with the Improve button, and edit the instructions if you like. Needs a model or an account, so nothing happens until you add one.
- **Dictation with translation**: hold the right **⌘ and ⌥**, speak your language, and the translation is inserted. The same keys work both ways, with 22 languages to choose from. Needs a Gemma 4 model on this Mac or a cloud model.
- **Translation tab**: every translation next to what was said, plus a field for text without speaking.
- **One-click updates** right inside the app.
- Interface in English and Russian.

![History](docs/images/history-en.png)

## Install

You need macOS 14 or later and a Mac with an M-series chip.

1. Download `Molva.dmg` from [Releases](https://github.com/dvdwdsgn/molva/releases/latest).
2. Open it and drag Molva to Applications.
3. Open Molva. macOS blocks the first launch because the app isn't notarized by Apple yet. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
4. Allow the microphone and the "Molva Input" input method when asked.

## Shortcuts

| Keys | Action |
|---|---|
| Hold the right **⌥** | Record while held |
| Right **⌥** twice | Record hands-free; press it once to stop |
| Hold the right **⌘ and ⌥** | Record and insert a translation; press them briefly to go hands-free |
| **⌃⌥V** | Insert the last text again |
| **Esc** | Cancel recording |

Say "new line", "new paragraph" or "delete last". You can change the keys or turn on the left ⌥ and ⌘ in Settings.

## Privacy

Audio is processed on your Mac. Molva goes online only to:

- check for a new version on GitHub on launch and once a day (always on in the beta, can be turned off in About in the stable version);
- download a language, a speech model or a post-processing model you choose (models come from Hugging Face);
- send dictated text and dictionary words to the cloud provider you connected, if you chose cloud post-processing or translation;
- check your license key once a day, if you entered one: only the key number and a code of this copy of Molva are sent (offline, the key works for up to 30 days);
- count an invitation, if you take part in one. **Invite a Friend** sends a fingerprint of your Mac (SHA-256 of its hardware ID; the ID itself is never sent and the fingerprint stays the same after reinstalling) to create a link, then Molva asks once a day whether your friend has joined. If you came by a friend's link, Molva sends the code from the link and the same kind of fingerprint after your tenth dictation; you can opt out before that. The server stores the code, the fingerprints and the dates, and no IP addresses;
- send feedback that you wrote and sent yourself.

History, statistics and the dictionary are in `~/Library/Application Support/Molva`. API keys are in Keychain. History texts are encrypted (AES-256), and that key is in Keychain too.

The log in `~/Library/Logs/Molva` helps find bugs. It has times, codes and durations, but no dictated text. It goes to the developer only with feedback, and only if you attach it; you can read the whole message before sending. Feedback is encrypted in transit; the developer's server (Cloudflare) forwards it by email.

## Uninstall

In Molva, open **Settings → Uninstall Molva…**: it removes the app, its models and the input method, and you can keep your history. The log is in `~/Library/Logs/Molva`.

By hand: quit Molva, then delete it from Applications along with `~/Library/Input Methods/MolvaInput.app`, `~/Library/Application Support/Molva` and `~/Library/Logs/Molva`.

## License and credits

© 2026 Denis Davydov. Molva is free to use, but not to modify, redistribute or sell: see the [terms](LICENSE). Source code up to and including version 1.0b7 was released under the MIT license. Speech recognition: [tinyasr](https://github.com/dkaraush/tinyasr) (Apache 2.0) and [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT) with Whisper (MIT) and NVIDIA Parakeet (CC BY 4.0) models. Speech detection: [Silero VAD](https://github.com/snakers4/silero-vad) (MIT). Text post-processing: [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) with Gemma 4 and Qwen 3.5 (Apache 2.0), LFM3 (LFM Open License) and NVIDIA Nemotron 3.5 (OpenMDW 1.1) models. Splitting by speaker: NVIDIA Sortformer (NVIDIA Open Model License) and pyannote Community-1 (CC BY 4.0). Updates: [Sparkle](https://sparkle-project.org) (MIT). Icons: [Mage Icons](https://mageicons.com) (Apache 2.0). Their license texts open from About.
