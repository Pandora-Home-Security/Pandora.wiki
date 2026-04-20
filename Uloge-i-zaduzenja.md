# Uloge i zaduzenja

Ova stranica je **radna rekonstrukcija zaduzenja** na temelju commit historyja i pull requestova. Ako tim zeli formalnu verziju, ovu stranicu treba kasnije potvrditi i doraditi rucno.

## Napomena o izvorima

U git povijesti se pojavljuju sljedeci autori:

- `Warmen661`
- `nivagion`
- `tm-04`
- `Daniel4902`
- `paicmetro`
- `Fran Ostojic`

Napomena: `paicmetro` i `Fran Ostojic` vrlo vjerojatno predstavljaju istu osobu kroz dva git identiteta, ali to ovdje ne tvrdimo kao cinjenicu dok tim to ne potvrdi.

## Rekonstruirana podrucja odgovornosti

### `tm-04`

Najvidljiviji doprinosi u povijesti:

- mobilni login i register
- mobilni dashboard i osnovni layout
- mobilni popis kamera i detalj kamere
- doprinos setupu baze i README dokumentaciji
- WBS i PERT dokumenti u `docs/`

Relevantni commitovi:

- `40a534a` - frontend za mobilnu aplikaciju, register i login
- `4e33d3e` - funkcionalno registriranje i ulogiravanje
- `b974c21` - osnovni layout i dashboard
- `101fce4` - dodane kamere i pojedinacni prikaz kamere
- `bcbb148` - dodan PERT graf u docs

### `Warmen661`

Najvidljiviji doprinosi u povijesti:

- web layout i dashboard
- upravljanje kamerama (CRUD)
- real-time notifikacije
- integracija vise web featurea kroz merge PR-ove

Relevantni pull requestovi i commitovi:

- [PR #30](https://github.com/Pandora-Home-Security/Pandora/pull/30) - layout i navigacija
- [PR #31](https://github.com/Pandora-Home-Security/Pandora/pull/31) / [PR #32](https://github.com/Pandora-Home-Security/Pandora/pull/32) - dashboard
- [PR #40](https://github.com/Pandora-Home-Security/Pandora/pull/40) - CRUD kamere
- [PR #42](https://github.com/Pandora-Home-Security/Pandora/pull/42) - real-time notifikacije

### `Daniel4902`

Najvidljiviji doprinosi u povijesti:

- stranica alarma
- profil stranica
- inicijalna implementacija stranice senzora
- integracija featurea i rjesavanje konflikata pri mergeu

Relevantni pull requestovi i commitovi:

- [PR #41](https://github.com/Pandora-Home-Security/Pandora/pull/41) - popis alarma
- [PR #39](https://github.com/Pandora-Home-Security/Pandora/pull/39) - profil stranica
- [PR #49](https://github.com/Pandora-Home-Security/Pandora/pull/49) - popis senzora
- `ccd0f70` - resolve merge conflict: profil endpointi + alarm endpointi

### `paicmetro` / `Fran Ostojic`

Najvidljiviji doprinosi u povijesti:

- detalj kamere s live stream prikazom
- vizualni redizajn stranice senzora

Relevantni pull requestovi i commitovi:

- [PR #35](https://github.com/Pandora-Home-Security/Pandora/pull/35) - prikaz pojedinacne kamere
- [PR #50](https://github.com/Pandora-Home-Security/Pandora/pull/50) - redizajn IoT senzora

### `nivagion`

Najvidljiviji doprinosi u povijesti:

- integracija PR-ova i odrzavanje glavne grane
- docs i planiranje IoT smjera
- merge baze podataka i novijih mobilnih promjena

Relevantni pull requestovi i commitovi:

- [PR #33](https://github.com/Pandora-Home-Security/Pandora/pull/33) - baza podataka
- [PR #46](https://github.com/Pandora-Home-Security/Pandora/pull/46) - IoT docs plan
- [PR #51](https://github.com/Pandora-Home-Security/Pandora/pull/51) - mobile osnovni layout

## Predlozena organizacija zaduzenja za nastavak

Ako tim zeli imati jasniju podjelu za nastavak rada, najprirodnija podjela prema dosadasnjem radu izgleda ovako:

- **web frontend** - dashboard, kamere, alarmi, senzori, korisnicki UI
- **mobile frontend** - navigacija, auth flow, dashboard, kamere, account
- **backend i baza** - auth, CRUD endpointi, migracija mock podataka u bazu
- **IoT integracija** - device auth, ingest endpointi, ESP32 PoC
- **dokumentacija i planiranje** - wiki, WBS, PERT, milestone pregled

Ova podjela dobro prati stvarne doprinese koje se vec vide u repozitoriju.
