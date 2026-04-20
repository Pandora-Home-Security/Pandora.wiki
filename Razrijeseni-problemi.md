# Razrijeseni problemi

Ovdje su dokumentirani vazniji problemi koji su kroz projekt stvarno razrijeseni i ostavili trag u commit historyju ili pull requestovima.

## Problemi u kodu

### 1. Hrvatski tekst se prikazivao s krivim encodingom

Problem:

- dio UI tekstova imao je krivo prikazane znakove

Rjesenje:

- uveden je fix za encoding u web dijelu aplikacije

Trag u repozitoriju:

- commit `ecfc23e` / `1a2ee64`
- [PR #29 - Fix Croatian text encoding](https://github.com/Pandora-Home-Security/Pandora/pull/29)

### 2. Auth je isprva bio privremen i nije koristio bazu

Problem:

- login i register logika nisu bile povezane na trajnu pohranu korisnika

Rjesenje:

- uveden je PostgreSQL setup
- dodani su `init.sql`, `schema.sql` i `.env.example`
- auth endpointi su prilagodeni radu s bazom

Trag u repozitoriju:

- [PR #33 - Baza podataka](https://github.com/Pandora-Home-Security/Pandora/pull/33)

### 3. Spajanje profila i alarma izazvalo je merge konflikt

Problem:

- promjene na backendu i webu zahvacale su iste dijelove sustava, posebno `backend/src/index.ts`

Rjesenje:

- konflikt je rucno razrijesen tako da su zadrzani i profil endpointi i alarm endpointi

Trag u repozitoriju:

- commit `ccd0f70` - `Resolve merge conflict: kombiniraj profil endpointe iz main s alarm endpointima`

### 4. Novi alarmi nisu bili odmah vidljivi korisniku

Problem:

- bez mehanizma osvjezavanja korisnik nije odmah znao za nove alarme

Rjesenje:

- uveden je polling svakih 10 sekundi
- dodani su unread count, toastovi i zvucni signal
- dodatno je uveden `POST /api/alarms/simulate` za brzo testiranje

Trag u repozitoriju:

- [PR #42 - Real-time notifikacije](https://github.com/Pandora-Home-Security/Pandora/pull/42)

### 5. Upravljanje kamerama bilo je ograniceno samo na pregled

Problem:

- postojali su pregled i detalj, ali bez punog upravljanja listom kamera

Rjesenje:

- uvedeni su create, edit i delete tokovi preko modala i potvrdnih dijaloga

Trag u repozitoriju:

- [PR #40 - Upravljanje kamerama](https://github.com/Pandora-Home-Security/Pandora/pull/40)

## Problemi u popratnim aktivnostima

### 1. Projektna dokumentacija nije bila centralizirana

Problem:

- planerski artefakti nisu bili dovoljno vidljivi kao dio glavne dokumentacije projekta

Rjesenje:

- WBS i PERT su dodani u `docs/`
- wiki sada povezuje artefakte planiranja i implementacije

Trag u repozitoriju:

- commit `f84b1b5` - upload WBS dijagrama
- commit `bcbb148` - dodan PERT graf

### 2. IoT smjer projekta bio je presirok za prvi korak

Problem:

- bilo je potrebno suziti opseg IoT integracije na nesto provedivo za prvu iteraciju

Rjesenje:

- README i docs plan su usmjereni na minimalni event-based tok `Senzor -> ESP32 -> backend API -> baza -> web/mobile`

Trag u repozitoriju:

- [PR #46 - promjena IoT docs](https://github.com/Pandora-Home-Security/Pandora/pull/46)
- commit `0b35eeb` - add IoT sensor integration milestone plan

### 3. Stranica senzora je funkcionalno postojala, ali joj je trebalo jace vizualno i informacijsko uredenje

Problem:

- osnovna funkcionalnost je postojala, ali pregled i citljivost nisu bili na razini ostatka aplikacije

Rjesenje:

- uveden je redizajn sa statistikama, segmented filterima, jacim statusnim oznakama i jasnijim karticama/tablicom

Trag u repozitoriju:

- [PR #50 - Redizajn stranice IoT senzora](https://github.com/Pandora-Home-Security/Pandora/pull/50)

## Otvorene teme koje jos nisu razrijesene

Ova stranica namjerno ne tretira sljedece stavke kao razrijesene:

- stvarni backend za senzore
- trajna pohrana alarma i kamera
- potpuno dovrsena mobilna aplikacija
- pune stranice za analitiku i korisnike
