# Arhitektura sustava

## Pregled

Pandora je organizirana kao **monorepo** s odvojenim web, mobile, backend i shared slojem:

- `web/` - React + Vite + TypeScript
- `mobile/` - React Native (Expo) + TypeScript
- `backend/` - Node.js + Express + TypeScript
- `shared/` - zajednicki tipovi
- `docs/` - dodatna projektna dokumentacija

## Logicka slika sustava

```mermaid
flowchart LR
    W["Web aplikacija<br/>(React + Vite)"] --> B["Backend API<br/>(Express + TypeScript)"]
    M["Mobilna aplikacija<br/>(Expo + React Native)"] --> B
    B --> D["PostgreSQL"]
    I["Buduci IoT uredaji<br/>(ESP32 + senzori)"] --> B
```

## Trenutna odgovornost pojedinih slojeva

### Web aplikacija

- javne stranice za prijavu i registraciju
- zasticene rute nakon prijave
- dashboard s pregledom stanja
- pregled kamera, detalj kamere i CRUD forme
- pregled alarma i notifikacija
- pregled senzora s filtriranjem
- stranica za upravljanje korisnickim profilom

Glavne datoteke:

- `web/src/App.tsx`
- `web/src/components/AppLayout.tsx`
- `web/src/components/ProtectedRoute.tsx`
- `web/src/components/ProtectedShell.tsx`
- `web/src/contexts/NotificationsContext.tsx`

### Mobilna aplikacija

- login i register flow
- stack navigacija izmedu glavnih ekrana
- dashboard
- popis kamera i detalj kamere
- placeholder ekrani za senzore, alarme, analitiku i korisnike
- ekran racuna

Glavne datoteke:

- `mobile/App.tsx`
- `mobile/src/navigation/RootStack.tsx`
- `mobile/src/screens/DashboardScreen.tsx`
- `mobile/src/screens/CamerasScreen.tsx`
- `mobile/src/screens/CameraDetailScreen.tsx`

### Backend

- registracija i prijava korisnika
- generiranje i provjera auth tokena
- autorizacija zasticenih ruta
- azuriranje profila i promjena lozinke
- dohvat kamera i alarma
- simulacija novog alarma
- CRUD za kamere

Glavne datoteke:

- `backend/src/index.ts`
- `backend/db/init.sql`
- `backend/db/schema.sql`
- `backend/.env.example`

## Stvarno stanje pohrane podataka

Trenutno je implementacija **mijesana**:

- `users` se spremaju u PostgreSQL
- tablica `alarms` postoji u bazi, ali alarm endpointi jos koriste mock podatke u memoriji
- kamere se trenutno drze u mock polju na backendu
- senzori su trenutno mockani na web strani

To znaci da je autentikacija vec spojena na bazu, ali dio domenskog modela jos ceka punu backend integraciju.

## API povrsina koja je trenutno vidljiva u kodu

### Auth i racun

- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `PUT /api/auth/profile`
- `PUT /api/auth/password`

### Alarmi

- `GET /api/alarms`
- `PATCH /api/alarms/read-all`
- `PATCH /api/alarms/:id/read`
- `POST /api/alarms/simulate`

### Kamere

- `GET /api/cameras`
- `GET /api/cameras/:id`
- `POST /api/cameras`
- `PUT /api/cameras/:id`
- `DELETE /api/cameras/:id`

## Planirani IoT smjer

Prema README-u i docs planu, preporuceni prvi IoT tok je:

`Senzor -> ESP32 -> backend API -> baza -> web/mobile`

Minimalni planirani endpointi za taj korak su:

- `POST /api/device-events`
- `POST /api/device-heartbeat`
- `GET /api/devices`
- `GET /api/events`

To je trenutna granica izmedu onoga sto je vec isporuceno i onoga sto predstavlja sljedecu vecu razvojnu cjelinu.
