[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Simultaneo

![Simultaneo: Simultanübersetzer: sprechen, vorlesen, Großbildschirm, Phrasen](docs/screenshot-simultaneo-de.png)

![Simultaneo-Demo: sprechen, Bildschirm, Phrasen, Verlauf — Schritt für Schritt](docs/demo-simultaneo-de.gif)

Web-App, dein **Offline-Simultanübersetzer**: sprich ins Mikro, lies laut vor, zeige es groß deinem Gegenüber — 6 Sprachen, Reisephrasen mit 30 essenziellen Sätzen, optionale Online-Autoübersetzung. 100% offline ohne Setup. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🎙 Zwei-Mikro-Gespräch: diktiere in 6 Sprachen, lies vor, Großbildschirm-Modus
- 📖 Reisephrasen: 30 essenzielle Sätze (Begrüßung, Notfälle, Essen, Hotel, Verkehr, Einkaufen)
- 🌐 Optionale Online-Autoübersetzung über beliebigen OpenAI-kompatiblen Endpoint (dein Schlüssel)
- 💾 Gespräche gespeichert mit Markdown-Export
- 🃱 5 UI-Sprachen (IT/EN/ES/FR/DE), null Abhängigkeiten, installierbar, 100% offline Standard

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Simultaneo.git
cd BoduareLabs-NEW-Simultaneo
```

1. Öffne `index.html` (oder `python3 server.py`), erlaube das Mikro.
2. Wähle Von/Nach, tippe ein Mikro, sprich: vorlesen, Großbildschirm oder online übersetzen.
3. Phrasen: Sprache wählen, Phrase tippen: Großbildschirm + Stimme.

## Datenschutz

Standard offline: alles bleibt auf deinem Gerät. Diktat/Vorlesen nutzt die Browser-Stimme, wo verfügbar. Der Schlüssel im Setup geht nur an deinen Endpoint. Internal docs are in Italian. 

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
