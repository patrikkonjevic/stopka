# Stopka ⏱️

PWA, která ti pomáhá omezit doomscrolling. Data zůstávají jen v telefonu (localStorage), bez přihlášení.

## Co umí
- **Denní limity** pro každou síť (výchozí: Instagram, TikTok, YouTube, Facebook, X, Reddit) – upravíš v Nastavení.
- **Relace s odpočtem:** vybereš síť a délku (5–30 min), volitelně napíšeš, proč tam jdeš, a appka síť rovnou otevře.
- **Brzda:** pauza 5–20 s před spuštěním, než se tlačítko odemkne.
- **Upozornění:** notifikace s časem konce v liště, po vypršení vibrace a notifikace.
- **Ruční zápis** času, který jsi proscrolloval bez spuštěné relace.
- **Úkoly na den:** nedokončené úkoly se přenášejí do dalšího dne. Když se blížíš limitu, appka ti místo scrollování nabídne úkol.
- **Statistiky:** graf za 7 dní, série dní v limitu, průměr, rozpad podle platforem, historie relací.
- Export a import zálohy do JSON, světlý i tmavý režim.

## Omezení
Webová appka **neumí zablokovat ani změřit** jiné aplikace v Androidu. Funguje jako vědomá „stopka“, kterou spouštíš sám.
Pro tvrdý blok to zkombinuj s Androidem: **Nastavení → Digitální rovnováha a rodičovská kontrola → Časovače aplikací**.
Android může appku v pozadí uspat, takže upozornění na konec relace spolehlivě dorazí, když se do Stopky vrátíš. Notifikace s časem konce ale v liště vidíš celou dobu.

## Nasazení (GitHub Pages)
1. Vytvoř nové repo, např. `stopka`.
2. Nahraj `index.html`, `manifest.json`, `sw.js`, `icon-192.png` a `icon-512.png`.
3. Otevři **Settings → Pages → Source: Deploy from a branch → `main` / root**.
4. Appka poběží na `https://patrikkonjevic.github.io/stopka/`.

## Instalace na telefon
Otevři adresu v Chrome → menu **⋮** → **Přidat na plochu** / **Nainstalovat aplikaci**. Po prvním spuštění povol notifikace.

## Aktualizace
Po každé změně souborů zvyš verzi `CACHE` v `sw.js` (např. `stopka-v2`), jinak může telefon držet starou verzi.
