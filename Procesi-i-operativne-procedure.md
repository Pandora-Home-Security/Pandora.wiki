# Procesi i operativne procedure

Ova stranica opisuje kako projekt trenutno funkcionira u praksi: od rada na granama do lokalnog pokretanja i osnovnog smoke testiranja.

## Git i razvojni workflow

Prema README-u i povijesti rada, preporuceni proces je:

1. otvoriti issue ili odabrati zadatak iz backloga
2. napraviti zasebnu granu iz `main`
3. implementirati promjenu lokalno
4. otvoriti pull request
5. obaviti pregled i merge u `main`

### Pravila koja se vec vide u projektu

- ne pushati direktno na `main`
- koristiti feature grane za odvojene zadatke
- raditi merge preko pull requesta
- zadrzati dokumentaciju uz implementaciju kad god je feature veci

### Primjeri grana iz povijesti

- `feature/mobile-osnovni-layout`
- `feature/realtime-notifikacije`
- `feature/crud-kamere`
- `Popis-senzora`
- `codex-iot-sensor-plan`

### Uoceni problem procesa

Imenovanje grana nije jos potpuno standardizirano. Za nastavak bi bilo dobro drzati se jednog obrasca, npr.:

- `feature/<ime-featurea>`
- `fix/<ime-problema>`
- `docs/<tema>`

## Lokalno pokretanje projekta

### 1. Backend

```bash
cd backend
npm install
npm run dev
```

Default adresa:

- `http://localhost:3001`

### 2. Web

```bash
cd web
npm install
npm run dev
```

Default adresa:

- `http://localhost:5173`

### 3. Mobile

```bash
cd mobile
npm install
npx expo start
```

Za mobilni pregled koristi se Expo Go.

## Procedura za setup baze

### 1. Kreirati app usera i bazu

```bash
"C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -f db/init.sql
```

### 2. Kreirati tablice

```bash
"C:\Program Files\PostgreSQL\18\bin\psql.exe" -U pandora_app -d pandora -f db/schema.sql
```

### 3. Kopirati env datoteku

```bash
cp .env.example .env
```

### 4. Pokrenuti backend

```bash
npm run dev
```

Ako je sve u redu, backend prijavljuje da radi i da je DB konekcija dostupna.

## Operativna procedura za smoke test nakon mergea

Nakon svakog veceg mergea preporucuje se barem ovaj kratki test:

1. registrirati novog korisnika ili se prijaviti postojecim
2. otvoriti dashboard i provjeriti da se ucitavaju kamere
3. otvoriti stranicu kamera i provjeriti filtre
4. dodati novu kameru, urediti je i obrisati
5. otvoriti detalj kamere i provjeriti live/offline prikaz
6. otvoriti alarme, simulirati novi alarm i provjeriti toast notifikaciju
7. oznaciti jedan alarm kao procitan i potom sve kao procitano
8. otvoriti senzore i provjeriti tip/status filtre
9. otvoriti moj racun i provjeriti promjenu profila i lozinke
10. na mobile aplikaciji provjeriti login, dashboard, kamere i account ekran

## Operativna procedura za testiranje alarma

Za brzi test notifikacija vec postoji namjenski backend endpoint:

- `POST /api/alarms/simulate`

Prakticni tok:

1. prijaviti se u web aplikaciju
2. otvoriti stranicu alarma
3. kliknuti `Simuliraj alarm`
4. potvrditi da se pojavljuje novi zapis, unread count i toast
5. za kriticne tipove provjeriti i zvucni signal

## Operativna procedura za dokumentiranje novih promjena

Kad se mergea nova veca funkcionalnost, preporuceni minimalni update wiki-ja je:

1. azurirati [Zahtjevi projekta](Zahtjevi-projekta)
2. po potrebi dopuniti [Kompleksni dijelovi koda](Kompleksni-dijelovi-koda)
3. ako je rijesen vazan problem, dodati ga u [Razrijeseni problemi](Razrijeseni-problemi)
4. u [Planiranje i napredak](Planiranje-i-napredak) zapisati novu fazu ili milestone pomak

## Operativna procedura za tipicne kvarove

### Problem: backend javlja da `DATABASE_URL` nije postavljen

Koraci:

1. provjeriti postoji li `backend/.env`
2. ako ne postoji, kopirati `backend/.env.example`
3. ponovno pokrenuti backend

### Problem: web ili mobile dobiju 401

Koraci:

1. prijaviti se ponovno
2. provjeriti je li backend pokrenut
3. provjeriti koristi li frontend pravi `Authorization` header

### Problem: merge konflikt pri spajanju featurea

Koraci:

1. povuci najnoviji `main`
2. integrirati promjene lokalno
3. posebno paziti na `backend/src/index.ts` jer se tamo spaja vise domena
4. nakon rjesavanja obaviti smoke test auth, kamera i alarma
