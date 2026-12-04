# Miglioramenti futuri

Cose discusse e rimandate, con gia' scritto il perche' e come verificarle.

## Alexa: togliere i tag "Switchable" rimasti

- Dove: 43 item in 32 file sotto `items/` (scene01..scene10, termostato-*, inferenza,
  denon_lr, config, whitenoise, thing-*). Esclusi `items/disabled/` e
  `items/transformed/`, che non vengono caricati.
- Perche': la skill Alexa v3 espone un dispositivo solo dal metadata `alexa=...`.
  I tag erano il meccanismo della skill v2, e da openHAB 4 non hanno alcun effetto:
  gli item che hanno solo il tag, infatti, non compaiono tra quelli esposti alla skill.
  Gia' rimossi da `Menu_Oggi` / `Menu_Domani` (2026-12-03).
- Verifica dopo la modifica: `GET /rest/items?metadata=alexa` deve elencare gli stessi
  item di prima, e `GET /rest/items/<nome>` deve mostrare `tags: []`.

## Menus: provare in casa la scadenza della stanza

- Cosa: `rules/menu-mensa.rules` fa scadere la stanza associata a una frase "menu"
  dopo `ROOM_MAX_AGE_S` (15s). Verificata solo la compilazione del modello, non il
  comportamento in casa.
- Prova: dire "cosa si mangia oggi" davanti a un Echo, aspettare piu' di 15s, poi
  accendere `Menu_Oggi` dalla sitemap. Nel log deve comparire
  `Stanza sconosciuta: parlero' tra 6s` e la lettura deve andare su Soggiorno + Giochi,
  non sull'Echo della frase di prima.
