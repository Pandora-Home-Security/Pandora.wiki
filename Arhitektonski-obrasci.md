# Arhitektonski obrasci

> Vježba 7 — koji softverski obrasci najviše odgovaraju projektu i koji su već prisutni u kodu.

## Pregled

Pandora je monorepo (web, mobile, backend, shared). Iako je kod pretežno
TypeScript/funkcijski (React komponente, Express rukovatelji), u njemu se prepoznaje
nekoliko ustaljenih obrazaca. Niže su navedeni **obrasci koji su već prisutni** te
**preporuka** za daljnje strukturiranje.

## Obrasci prisutni u kodu

### 1. Provider / Context (React Context API)
Globalno stanje alarma i *polling* izloženi su kroz `NotificationsContext`, pa ih sve
stranice koriste bez "prosljeđivanja kroz propse" (*prop-drilling*).
- `web/src/contexts/NotificationsContext.tsx`

### 2. Middleware lanac (Chain of Responsibility)
Express *middleware* funkcije obrađuju presječne odgovornosti (autentikacija,
autorizacija) i prosljeđuju zahtjev dalje preko `next()`:
- `authenticateRequest` — provjera JWT tokena korisnika
- `requireAdmin` — provjera uloge `admin`
- `authenticateDevice` — provjera API ključa IoT uređaja
- `backend/src/index.ts`

### 3. Izdvajanje modula / odvajanje odgovornosti
Čista logika izdvojena je iz velikih datoteka u zasebne, testabilne module:
- `backend/src/lib/token.ts` — potpisivanje/provjera JWT-a
- `backend/src/lib/validation.ts` — validatori (email, lozinka, ime)
- `web/src/lib/analytics.ts` — agregacije podataka za grafove

### 4. Zaštićena ruta (Guard / layout route)
Komponente koje omataju rute i provode autentikaciju prije prikaza:
- `web/src/components/ProtectedRoute.tsx`, `PublicRoute.tsx`, `ProtectedShell.tsx`

### 5. Singleton
Jedna instanca `pg.Pool` dijeli se kroz cijeli backend (jedan *connection pool*).

### 6. Zajednički tipovi (Shared types / DTO)
- `shared/types.ts` — tipovi dijeljeni među slojevima.

## Preporuka: Repository + slojevita arhitektura

Trenutno je pristup bazi (`pool.query(...)`) raspršen unutar HTTP rukovatelja u
`index.ts` (743 retka, 25 ruta). Predlaže se **Repository** obrazac — izdvojiti
podatkovni sloj (npr. `usersRepository`, `devicesRepository`) odvojen od HTTP sloja.

```mermaid
flowchart TD
    UI["Web / Mobile (prezentacija)"] --> API["Express rute (kontroleri)"]
    API --> SVC["Servisi (poslovna logika)"]
    SVC --> REPO["Repozitoriji (pristup podacima)"]
    REPO --> DB[("PostgreSQL")]
```

**Prednosti:**
- jasna podjela odgovornosti (kontroler ne zna za SQL),
- lakše testiranje (repozitorij se može zamijeniti *mockom*),
- manje datoteke umjesto jednog "god filea".

## Zaključak

Projekt već koristi nekoliko obrazaca (Provider, Middleware, Singleton, Guard).
Obrazac koji bi najviše doprinio održivosti je **slojevita arhitektura s Repository**
slojem, posebno za backend gdje su podaci i rute trenutno isprepleteni.
