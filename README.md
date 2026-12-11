# Where We Go (WWG)

**▶ Live app: https://buildthisnextonline.github.io/where-we-go/**

A shareable, no-login web app for deciding where to go on a trip. Friends open one link, add their first name, and mark each place **Want / Maybe / Skip** — with the Instagram reel, a map, and Google Maps directions all in one card. Votes sync live for everyone, anytime.

## What it does
- Browse saved places as cards or on a color-coded map.
- Vote **Want / Maybe / Skip**; see live who-wants-what per place, auto-sorted by most wanted.
- Watch each place's reel inline; tap **Directions** to navigate.
- No account needed — just a first name.

## Stack
- Static single-page app (HTML/CSS/JS) hosted on GitHub Pages.
- Live votes via **Supabase** (realtime); votes are namespaced per trip as `<trip>:<placeId>`.
- Map: **Leaflet + OpenStreetMap**. Reels: Instagram embeds.

## Multiple trips
Each trip is a JSON file listed in `trips.json`; share per-trip links like `…/where-we-go/#bangkok`. Adding pins to a trip never resets existing votes — votes key on each place's **stable ID**, so re-deploying a bigger place list keeps every vote attached.
