# Pandora wiki

Ova wiki dokumentira projekt **Pandora - kucni sigurnosni sustav**. Sadrzaj je inicijalno slozen prema stvarnom stanju repozitorija, povijesti commitova, granama, pull requestovima i otvorenim temama razvoja.

Stanje dokumentacije je uskladeno sa sadrzajem repozitorija na dan **20. 4. 2026.**

## Sto je Pandora

Pandora je aplikacijski sustav za nadzor i upravljanje kucnom sigurnosti kroz tri glavna sloja:

- **web aplikacija** za pregled stanja sustava, kamera, alarma i senzora
- **mobilna aplikacija** za mobilni pristup dashboardu i kljucnim ekranima
- **backend API** za autentikaciju, poslovnu logiku i pristup podacima

Trenutna implementacija kombinira **trajnu pohranu korisnika u PostgreSQL-u** i **mock podatke** za dio domena koje jos nisu spojene na stvarni IoT sloj.

## Trenutno implementirano

- registracija i prijava korisnika na webu i mobilnoj aplikaciji
- zasticene rute i osnovni auth flow
- dashboard s pregledom sustava
- popis kamera, detalj kamere i CRUD upravljanje kamerama na webu
- popis alarma, oznacavanje procitanog i simulacija novih alarma
- real-time notifikacije preko pollinga i toast obavijesti
- profil korisnika na webu i mobilnoj aplikaciji
- web prikaz IoT senzora s filtriranjem i redizajniranim suceljem
- mobilni osnovni layout, dashboard te ekran popisa i detalja kamera
- WBS i PERT dokumenti u `docs/`

## Sto jos nije dovrseno

- backend ingest za stvarne IoT senzore i uredaje
- trajna pohrana alarma, kamera i dogadaja u bazi
- pune stranice za analitiku i upravljanje korisnicima
- ESP32 proof of concept i autentikacija uredaja

## Navigacija kroz wiki

- [Arhitektura sustava](Arhitektura-sustava)
- [Zahtjevi projekta](Zahtjevi-projekta)
- [Uloge i zaduzenja](Uloge-i-zaduzenja)
- [Procesi i operativne procedure](Procesi-i-operativne-procedure)
- [Kompleksni dijelovi koda](Kompleksni-dijelovi-koda)
- [Razrijeseni problemi](Razrijeseni-problemi)
- [Planiranje i napredak](Planiranje-i-napredak)
- [WBS i PERT razrada projekta](WBS-i-PERT-razrada-projekta)

## Korisni vanjski linkovi

- [Glavni repozitorij](https://github.com/Pandora-Home-Security/Pandora)
- [README](https://github.com/Pandora-Home-Security/Pandora/blob/main/README.md)
- [Pull requestovi](https://github.com/Pandora-Home-Security/Pandora/pulls?q=is%3Apr)
- [Issue backlog](https://github.com/Pandora-Home-Security/Pandora/issues)
