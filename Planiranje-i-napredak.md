# Planiranje i napredak

Ovaj pregled je rekonstruiran prema commit historyju, granama i pull requestovima. GitHub milestone podaci nisu svugdje eksplicitno vidljivi, pa je razvoj grupiran po stvarnim fazama rada.

## Pregled faza razvoja

### Faza 1 - Auth i osnovni web kostur

Fokus:

- prijava i registracija
- zasticene rute
- osnovni dashboard placeholder
- zajednicki layout i navigacija

Najvazniji tragovi:

- [PR #25](https://github.com/Pandora-Home-Security/Pandora/pull/25)
- [PR #26](https://github.com/Pandora-Home-Security/Pandora/pull/26)
- [PR #27](https://github.com/Pandora-Home-Security/Pandora/pull/27)
- [PR #28](https://github.com/Pandora-Home-Security/Pandora/pull/28)
- [PR #30](https://github.com/Pandora-Home-Security/Pandora/pull/30)

### Faza 2 - Dashboard i baza podataka

Fokus:

- stvarni dashboard pregled
- uvodenje PostgreSQL baze
- setup lokalnog development okruzenja za backend

Najvazniji tragovi:

- [PR #31](https://github.com/Pandora-Home-Security/Pandora/pull/31)
- [PR #32](https://github.com/Pandora-Home-Security/Pandora/pull/32)
- [PR #33](https://github.com/Pandora-Home-Security/Pandora/pull/33)

Napomena:

U PR opisima se vidi i referenca na **M2** milestone za dashboard te kasnije na **M3** za CRUD kamera.

### Faza 3 - Kamere i korisnicki racun

Fokus:

- detalj kamere s live prikazom
- profil korisnika
- CRUD upravljanje kamerama

Najvazniji tragovi:

- [PR #35](https://github.com/Pandora-Home-Security/Pandora/pull/35)
- [PR #39](https://github.com/Pandora-Home-Security/Pandora/pull/39)
- [PR #40](https://github.com/Pandora-Home-Security/Pandora/pull/40)

### Faza 4 - Alarmi i notifikacije

Fokus:

- lista alarma
- oznacavanje procitanog
- polling notifikacije i toastovi

Najvazniji tragovi:

- [PR #41](https://github.com/Pandora-Home-Security/Pandora/pull/41)
- [PR #42](https://github.com/Pandora-Home-Security/Pandora/pull/42)

### Faza 5 - Senzori i IoT priprema

Fokus:

- stranica senzora
- redizajn senzorskog UI-ja
- definiranje prvog ozbiljnijeg IoT smjera

Najvazniji tragovi:

- [PR #46](https://github.com/Pandora-Home-Security/Pandora/pull/46)
- [PR #49](https://github.com/Pandora-Home-Security/Pandora/pull/49)
- [PR #50](https://github.com/Pandora-Home-Security/Pandora/pull/50)

### Faza 6 - Mobilno prosirenje

Fokus:

- mobilni auth
- mobilni dashboard i layout
- mobilni popis kamera
- mobilni detalj kamere

Najvazniji tragovi:

- [PR #36](https://github.com/Pandora-Home-Security/Pandora/pull/36)
- [PR #51](https://github.com/Pandora-Home-Security/Pandora/pull/51)

## Vremenska crta prema commitovima

- **2026-04-13** - auth flow, routing i encoding fix
- **2026-04-14** - dashboard i baza podataka
- **2026-04-15** - WBS/PERT dokumenti prebaceni u `docs/`
- **2026-04-16** - live kamera, profil, CRUD kamera, mobilni auth
- **2026-04-18** - alarmi i real-time notifikacije
- **2026-04-19** - senzori, IoT docs plan, mobilni osnovni layout

## Grane koje su bile vazne za napredak

- `feature/mobile-osnovni-layout`
- `feature/realtime-notifikacije`
- `feature/crud-kamere`
- `feature/popis-alarma`
- `Popis-senzora`
- `codex-iot-sensor-plan`

## Trenutni snapshot projekta

Na temelju `main` grane trenutno se moze reci:

- web aplikacija ima najkompletniji skup funkcionalnosti
- mobilna aplikacija je aktivno prosirena i vise nije samo auth demo
- backend podrzava auth i dio poslovne logike, ali jos ne cijeli IoT domenski model
- dokumentacija postoji, ali ju je trebalo objediniti kroz wiki

## Preporuceni sljedeci koraci

1. prebaciti alarme i kamere s mock podataka na bazu
2. implementirati `device-events` i `device-heartbeat` endpointove
3. povezati web senzore na stvarni backend umjesto mock podataka
4. dovrsiti mobilne ekrane za alarme i senzore
5. dopunjavati wiki nakon svakog znacajnijeg mergea

## Povezani artefakti planiranja

- [WBS i PERT razrada projekta](WBS-i-PERT-razrada-projekta)
- [Zahtjevi projekta](Zahtjevi-projekta)
- [Procesi i operativne procedure](Procesi-i-operativne-procedure)
