[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Simultaneo

![Simultaneo: Traduttore simultaneo: parla, rileggi, maxi-schermo, frasario](docs/screenshot-simultaneo-it.png)

![Demo Simultaneo: parla, schermo grande, frasario, storico — passo passo](docs/demo-simultaneo-it.gif)

Web app, **traduttore simultaneo offline**: parla nel microfono, rileggi a voce alta, mostra a maxi-schermo al tuo interlocutore — 6 lingue, frasario viaggio con 30 frasi essenziali, traduzione automatica online opzionale. 100% offline senza setup (tutto sul tuo dispositivo). Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🎙 Conversazione a due microfoni: detta in 6 lingue, rileggi con voce, modo maxi-schermo
- 📖 Frasario viaggio: 30 frasi essenziali (saluti, emergenze, cibo, albergo, trasporti, shopping)
- 🌐 Traduzione automatica online opzionale via qualsiasi endpoint OpenAI-compatibile (tua chiave)
- 💾 Conversazioni salvate con export Markdown
- 📱 5 lingue UI (IT/EN/ES/FR/DE), zero dipendenze, installabile, 100% offline di default

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Simultaneo.git
cd BoduareLabs-NEW-Simultaneo
```

1. Apri `index.html` (oppure `python3 server.py`), consenti il microfono.
2. Scegli Da/A, tocca un microfono, parla: rileggi, maxi-schermo o traduci online.
3. Frasario: scegli la lingua, tocca una frase: maxi-schermo + voce.

## Privacy

Offline di default: tutto resta sul tuo dispositivo. Dettatura/rilettura usano la voce integrata del browser dove disponibile. La chiave nel Setup va solo al tuo endpoint. 

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
