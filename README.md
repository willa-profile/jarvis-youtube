# J.A.R.V.I.S. for YouTube — NEON//NOIR 5.2.0

J.A.R.V.I.S. adds a browser-based voice assistant, a conversational input panel, natural-language YouTube search, and a compact video shortlist. It runs as a userscript through [Violentmonkey](https://violentmonkey.github.io/) and does not require a separate application for its basic, rule-based mode.

**Languages:** [Русский](README-RU.md) · English

## What's new in 5.2.0

- Reworked the interface with the NEON//NOIR visual theme: matte dark surfaces, cyan highlights, restrained accent colors, and clearer control states.
- Improved the layout of the panel, chat, and video shelf, including narrower-window behavior.
- Restyled video cards, buttons, switches, inputs, expandable sections, and microphone states.
- Added clearer keyboard-focus indicators and support for the operating system's reduced-motion preference.
- The search, command recognition, recommendation, and provider logic was not rewritten in this release. Version 5.2.0 is primarily a visual refresh, not a replacement engine.

## Install with Violentmonkey

**Quick install:** [Install J.A.R.V.I.S. 5.2.0](https://raw.githubusercontent.com/willa-profile/jarvis-youtube/main/JARVIS-YouTube-5.2.0.user.js). With Violentmonkey installed, the browser should show an installation prompt. Review the script and confirm installation. If the prompt does not appear, use the manual steps below.

1. Install **Violentmonkey** from your browser's official extension store. See the [Violentmonkey website](https://violentmonkey.github.io/).
2. Open the Violentmonkey dashboard from the browser toolbar.
3. Click **+** and choose **New** (or **New script**, depending on the browser UI).
4. Remove the template code in the editor.
5. Open `JARVIS-YouTube-5.2.0.user.js`, copy the entire file, and paste it into the editor.
6. Save with **Ctrl+S**.
7. Open or refresh [YouTube](https://www.youtube.com/). J.A.R.V.I.S. should appear near the search bar.

If an older copy is already installed, update that copy or disable it before enabling 5.2.0. Do not run multiple copies simultaneously; they may conflict.

## First steps

- Click the character near YouTube's search bar to open the panel.
- Enter a request in the text field, or use the microphone button to dictate it. The browser may ask for microphone permission.
- Use the shortlist controls to select the best match, show more results, or adjust the requested video length.
- Open a video by selecting its card or watch link.
- Configure the assistant from its panel or the Violentmonkey script settings.

Example requests:

- `Find three videos explaining how a jet engine works.`
- `Suggest documentaries about space.`
- `Show short videos about physics.`
- `Choose the best one.`
- `Show the remaining results.`
- `Open the second one.`

## What works without extra setup

- Standard YouTube searches and built-in command rules.
- Shortlisting and ranking based on information visible on YouTube's search-results page.
- The assistant panel, conversation, recent-query history, and user preferences.
- The browser or operating system's speech voice, when available.
- Optional local Ollama integration after Ollama has been installed and started on the same computer.

**Limit:** video evaluation uses visible titles, descriptions, channel names, and page metrics. The script does not claim to have watched or analyzed the full video itself.

## Optional AI and voice integrations

These integrations are optional and require separate configuration.

### Ollama (local)

1. Install Ollama from its [official website](https://ollama.com/).
2. Start Ollama and download a compatible chat model.
3. Confirm that its local API is available at `http://localhost:11434`.
4. In J.A.R.V.I.S. settings, open the **Brain** section, select Ollama, and test the connection.
5. Select the model if prompted.

Local inference uses your computer's CPU and memory. Performance depends on the selected model and hardware.

### Groq

Groq is a cloud service and requires your own API key. Enabling it sends the relevant prompts to Groq's servers. Never publish or share your key.

### External assistant / AI providers

External providers require their own setup. Depending on the provider, requests may leave your computer and may incur separate charges. Do not enable a provider unless you understand its privacy and billing terms.

### Speech

The script can use available browser/system voices. Local voice servers or Piper are separate software and are not installed automatically by this userscript.

## Privacy and security

Read this section before enabling cloud providers or always-listening features.

- Script settings and saved state are stored through Violentmonkey's storage API.
- The userscript metadata permits local connections to `localhost` and `127.0.0.1`, and an optional connection to `api.groq.com`.
- A local-only configuration is possible, but not every browser speech feature is necessarily local. Browser speech recognition, system voices, and external AI providers can have their own network behavior.
- If you enable a wake-word or always-listening mode, the microphone may remain active while the relevant tab is open.
- Do not enter API keys on shared computers. Do not share settings exports unless you have checked that they contain no secrets.
- The **Delete all data** action removes script-stored settings and data and cannot be undone.

For a configuration without cloud AI, use the built-in no-neural-network mode or a locally running Ollama instance, disable Groq and external providers, and enable **This computer only** in the privacy settings where available.

## Troubleshooting

**The assistant does not appear**
- Make sure the script is enabled in Violentmonkey.
- Check that the current page is `youtube.com` or `m.youtube.com`.
- Refresh YouTube after saving the script.
- Disable any older duplicate copy.

**The microphone does not work**
- Allow microphone access for YouTube in browser site settings.
- Check the selected Windows/input device.
- If speech recognition is unavailable in your browser configuration, use text input.

**Ollama is not detected**
- Start Ollama.
- Check `http://localhost:11434`.
- Make sure at least one chat model is installed (an embeddings-only model is not sufficient).
- Check whether security software blocks local requests.

**The script behaves unexpectedly after an update**
- Open the Violentmonkey dashboard.
- Disable older copies so that only one version is active.
- Reload YouTube.

## Compatibility and license

Designed for YouTube in Chromium- and Firefox-based browsers with Violentmonkey installed. Compatibility of individual speech and AI integrations depends on the browser and separately installed software.

The userscript declares the MIT License. See [LICENSE](LICENSE). Preserve the license and copyright notice when redistributing the project.