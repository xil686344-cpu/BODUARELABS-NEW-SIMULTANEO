**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Simultaneo

![Simultaneo: Simultaneous translator: speak, replay, big screen, phrasebook](docs/screenshot-simultaneo-en.png)

![Simultaneo demo: speak, big screen, phrasebook, history — step by step](docs/demo-simultaneo-en.gif)

Web app, your **offline simultaneous translator**: talk into the mic, replay it loud, show it big-screen to your interlocutor — 6 languages, travel phrasebook with 30 essential phrases, optional online auto-translation. 100% offline without setup (all data on your device). Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 🎙 Two-mic conversation: dictate in 6 languages, replay with voice, big-screen mode
- 📖 Travel phrasebook: 30 essential phrases (greetings, emergency, food, hotel, transport, shopping)
- 🌐 Optional online auto-translation via any OpenAI-compatible endpoint (your key)
- 💾 Saved talks with Markdown export
- 📱 5 UI languages (IT/EN/ES/FR/DE), zero dependencies, installable, 100% offline by default

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Simultaneo.git
cd BoduareLabs-NEW-Simultaneo
```

1. Open `index.html` (or `python3 server.py`), allow the microphone.
2. Pick From/To, tap a mic, speak: replay, big-screen or online-translate.
3. Phrasebook: pick the target language, tap a phrase: big screen + voice.

## Privacy

Offline by default: everything stays on your device. Dictation/replay use your browser’s built-in speech where available. The key you enter in Setup goes only to your endpoint. Internal docs are in Italian. 

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>

## Linea base di pensiero — metodo "Ruoli, non contenitori" (2026-12-26)
Vedi `METODO-LINEA-BASE.md` nella root di questa repo (testo completo, 8 fasi).
Attivala con: "applica la linea base" / "brainstorming vero" / "non e' il massimo".
Regola: classifica prima i vincoli (H hard / E engineering / C convenzionale / I ignoto), separa i ruoli dai contenitori, prototipo minimo con soglia scritta prima. Ogni "impossibile" va datato: "impossibile con [strumenti] al [data]".
