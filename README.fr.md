[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Simultaneo

![Simultaneo: Traducteur simultané : parle, relis, grand écran, phrases](docs/screenshot-simultaneo-fr.png)

![Démo Simultaneo : parlez, grand écran, phrases, historique — pas à pas](docs/demo-simultaneo-fr.gif)

Web app, ton **traducteur simultané hors-ligne** : parle au micro, relis à voix haute, montre en grand écran à ton interlocuteur — 6 langues, phrases de voyage avec 30 phrases essentielles, traduction auto online en option. 100% hors-ligne sans réglages. Tourne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 🎙 Conversation à deux micros : dicte en 6 langues, relis à voix haute, mode grand écran
- 📖 Phrases de voyage : 30 phrases essentielles (salutations, urgences, nourriture, hôtel, transports, shopping)
- 🌐 Traduction auto online en option via tout endpoint OpenAI-compatible (ta clé)
- 💾 Discussions sauvées avec export Markdown
- 🃱 5 langues UI (IT/EN/ES/FR/DE), zéro dépendance, installable, 100% hors-ligne par défaut

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Simultaneo.git
cd BoduareLabs-NEW-Simultaneo
```

1. Ouvre `index.html` (ou `python3 server.py`), autorise le micro.
2. Choisis De/Vers, touche un micro, parle : relis, grand écran ou traduis online.
3. Phrases : choisis la langue, touche une phrase : grand écran + voix.

## Confidentialité

Hors-ligne par défaut : tout reste sur ton appareil. Dictée/relecture utilisent la voix intégrée du navigateur quand disponible. La clé des Réglages va uniquement à ton endpoint. Internal docs are in Italian. 

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
