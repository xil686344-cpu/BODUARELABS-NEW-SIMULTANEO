[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Simultaneo

![Simultaneo: Traductor simultáneo: habla, relee, pantalla grande, frases](docs/screenshot-simultaneo-es.png)

![Demo Simultaneo: habla, pantalla grande, frases, historial — paso a paso](docs/demo-simultaneo-es.gif)

Web app, tu **traductor simultáneo sin conexión**: habla al micrófono, reléelo en voz alta, muéstralo en pantalla grande a tu interlocutor — 6 idiomas, frases de viaje con 30 frases esenciales, traducción automática online opcional. 100% offline sin ajustes. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🎙 Conversación con dos micrófonos: dicta en 6 idiomas, relee con voz, modo pantalla grande
- 📖 Frases de viaje: 30 frases esenciales (saludos, emergencias, comida, hotel, transporte, compras)
- 🌐 Traducción automática online opcional vía cualquier endpoint OpenAI-compatible (tu clave)
- 💾 Charlas guardadas con exportación Markdown
- 📱 5 idiomas UI (IT/EN/ES/FR/DE), cero dependencias, instalable, 100% offline por defecto

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Simultaneo.git
cd BoduareLabs-NEW-Simultaneo
```

1. Abre `index.html` (o `python3 server.py`), permite el micrófono.
2. Elige De/A, toca un micrófono, habla: relee, pantalla grande o traduce online.
3. Frases: elige el idioma, toca una frase: pantalla grande + voz.

## Privacidad

Offline por defecto: todo queda en tu dispositivo. Dictado/relectura usan la voz integrada del navegador donde esté disponible. La clave de Ajustes va solo a tu endpoint. Internal docs are in Italian. 

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
