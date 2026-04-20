# Zahtjevi projekta

Ova stranica rekonstruira projektne zahtjeve prema issue backlogu, pull requestovima i stvarno implementiranom kodu. Slijedi stvarno stanje, a ne idealizirani popis.

## Osnovni cilj projekta

Pandora treba omoguciti korisniku da preko web i mobilne aplikacije:

- prati stanje kucnog sigurnosnog sustava
- upravlja kamerama i vidi njihov status
- prima i obraduje alarme
- prati stanje senzora
- upravlja vlastitim korisnickim racunom
- kasnije spoji stvarne IoT uredaje i dogadaje

## Funkcionalni zahtjevi - implementirano

- [x] Registracija korisnika  
  Podrzano kroz web i backend, povezano s `POST /api/auth/register`.  
  Povezano s [Issue #2](https://github.com/Pandora-Home-Security/Pandora/issues/2) i [PR #26](https://github.com/Pandora-Home-Security/Pandora/pull/26).

- [x] Prijava korisnika  
  Podrzano kroz web i mobilnu aplikaciju, uz izdavanje tokena i zasticene rute.  
  Povezano s [PR #25](https://github.com/Pandora-Home-Security/Pandora/pull/25), [PR #28](https://github.com/Pandora-Home-Security/Pandora/pull/28) i [Issue #34](https://github.com/Pandora-Home-Security/Pandora/issues/34).

- [x] Zasticene rute i osnovni layout aplikacije  
  Web koristi `ProtectedRoute`, `PublicRoute` i zajednicki layout s navigacijom.  
  Povezano s [Issue #6](https://github.com/Pandora-Home-Security/Pandora/issues/6), [PR #27](https://github.com/Pandora-Home-Security/Pandora/pull/27) i [PR #30](https://github.com/Pandora-Home-Security/Pandora/pull/30).

- [x] Dashboard s pregledom sustava  
  Web i mobile imaju osnovni dashboard s pregledom kamera, alarma i statusa.  
  Povezano s [Issue #8](https://github.com/Pandora-Home-Security/Pandora/issues/8), [Issue #37](https://github.com/Pandora-Home-Security/Pandora/issues/37), [PR #31](https://github.com/Pandora-Home-Security/Pandora/pull/31), [PR #32](https://github.com/Pandora-Home-Security/Pandora/pull/32) i [PR #51](https://github.com/Pandora-Home-Security/Pandora/pull/51).

- [x] Popis kamera i prikaz pojedinacne kamere  
  Web i mobile podrzavaju listu kamera, a web i mobile imaju i detalj kamere.  
  Povezano s [Issue #7](https://github.com/Pandora-Home-Security/Pandora/issues/7), [Issue #10](https://github.com/Pandora-Home-Security/Pandora/issues/10), [Issue #43](https://github.com/Pandora-Home-Security/Pandora/issues/43), [Issue #44](https://github.com/Pandora-Home-Security/Pandora/issues/44), [PR #35](https://github.com/Pandora-Home-Security/Pandora/pull/35) i [PR #51](https://github.com/Pandora-Home-Security/Pandora/pull/51).

- [x] CRUD upravljanje kamerama na webu  
  Dodavanje, uredivanje i brisanje kamere rade preko modala i backend endpointa.  
  Povezano s [Issue #12](https://github.com/Pandora-Home-Security/Pandora/issues/12), [Issue #45](https://github.com/Pandora-Home-Security/Pandora/issues/45) i [PR #40](https://github.com/Pandora-Home-Security/Pandora/pull/40).

- [x] Popis alarma i upravljanje procitanim statusom  
  Implementirano filtriranje, prikaz i oznacavanje alarma kao procitanog.  
  Povezano s [Issue #9](https://github.com/Pandora-Home-Security/Pandora/issues/9), [Issue #11](https://github.com/Pandora-Home-Security/Pandora/issues/11) i [PR #41](https://github.com/Pandora-Home-Security/Pandora/pull/41).

- [x] Real-time notifikacije za alarme  
  Implementirano polling osvjezavanje, toast notifikacije, unread count i zvucni signal.  
  Povezano s [Issue #13](https://github.com/Pandora-Home-Security/Pandora/issues/13) i [PR #42](https://github.com/Pandora-Home-Security/Pandora/pull/42).

- [x] Upravljanje profilom korisnika  
  Korisnik moze promijeniti ime, email i lozinku.  
  Povezano s [Issue #21](https://github.com/Pandora-Home-Security/Pandora/issues/21) i [PR #39](https://github.com/Pandora-Home-Security/Pandora/pull/39).

- [x] Web prikaz senzora  
  Postoji stranica s popisom senzora, filtrima i redizajniranim vizualnim prikazom.  
  Povezano s [Issue #14](https://github.com/Pandora-Home-Security/Pandora/issues/14), [PR #49](https://github.com/Pandora-Home-Security/Pandora/pull/49) i [PR #50](https://github.com/Pandora-Home-Security/Pandora/pull/50).

- [x] Projektna dokumentacija u repozitoriju  
  WBS, PERT i osnovna uputstva za setup baze postoje u repo dokumentaciji.  
  Povezano s commitovima `f84b1b5`, `bcbb148`, [PR #33](https://github.com/Pandora-Home-Security/Pandora/pull/33) i [PR #46](https://github.com/Pandora-Home-Security/Pandora/pull/46).

## Funkcionalni zahtjevi - djelomicno implementirano

- djelomicno je implementirana pohrana podataka  
  Korisnici su u PostgreSQL-u, ali kamere, alarmi i senzori jos nisu konzistentno povezani na trajnu pohranu.

- djelomicno je implementiran IoT dio sustava  
  UI i plan integracije postoje, ali stvarni `device-events` i `device-heartbeat` endpointi jos nisu uvedeni.

- djelomicno je implementirana mobilna aplikacija  
  Postoje login, register, dashboard, kamere i racun, ali dio sekcija je jos placeholder.

## Funkcionalni zahtjevi - planirano

- [ ] backend upravljanje senzorima i autorizirani event ingest  
  [Issue #47](https://github.com/Pandora-Home-Security/Pandora/issues/47)

- [ ] prikaz stvarnih podataka senzora u web aplikaciji  
  [Issue #48](https://github.com/Pandora-Home-Security/Pandora/issues/48)

- [ ] ESP32 + 1 senzor proof of concept  
  [Issue #15](https://github.com/Pandora-Home-Security/Pandora/issues/15)

- [ ] analitika i upravljanje korisnicima  
  Routeovi postoje, ali stranice jos nisu dovrsene funkcionalno.

## Nefunkcionalni zahtjevi koji su vidljivi iz implementacije

- TypeScript se koristi u sva tri glavna sloja
- web sucelje je responzivno i koristi zasticene rute
- mobilna aplikacija koristi stack navigaciju i zajednicki vizualni identitet
- backend ima odvojenu konfiguraciju preko `.env`
- baza je standardizirana kroz `init.sql` i `schema.sql`
- razvoj je organiziran kroz grane, pull requestove i merge workflow
