# Shift-swap PWA for healthcare staff

**Live:** [bellvitge.betoluchenco.es](https://bellvitge.betoluchenco.es/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study. Independent project: not an official hospital tool.

Installable PWA that lets healthcare staff at a large public hospital in Barcelona swap shifts with colleagues. It replaces WhatsApp groups and paper with an algorithmic auto-matcher, private chat, real push notifications and a holiday rota.

| | | |
|---|---|---|
| ![Home page](img/01.webp) | ![Mobile](img/03.webp) | ![Panel](img/07.webp) |
| Home page with an animated preview of the flow | Designed for phones, used between shifts | Main panel: swaps, holidays, notifications, ranking |

## Highlights

- **Algorithmic auto-matcher** — a cron job crosses dates, shifts and job categories, with a global `GET_LOCK` against concurrency and a push notification after each match.
- **Own VAPID Web Push** — real browser notifications with no Firebase or third-party services.
- **Private 1:1 chat** — messaging between colleagues with read receipts and notifications.
- **Holiday rota** — groups, days and status, with Excel, PDF (Dompdf) and iCalendar (.ics) exports.
- **GDPR by design** — explicit, stored consent for sensitive data and double opt-in at sign-up; accounts approved by moderators.
- **Installable PWA** — manifest + service worker, own icon and splash screen.

## Stack

PHP 8 · MariaDB (18 tables) · VAPID Web Push (minishlink/web-push) · Dompdf · iCalendar · Service Workers · PWA · Apache

<details>
<summary><strong>🇪🇸 Español</strong></summary>

PWA independiente e instalable para que el personal sanitario de un gran hospital público de Barcelona intercambie turnos. Emparejador automático, chat privado 1:1, notificaciones Web Push con VAPID propio (sin Firebase) y rueda de vacaciones con exportación a Excel, PDF e iCalendar. Diseñada con el RGPD en mente. No es una herramienta oficial del hospital.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
