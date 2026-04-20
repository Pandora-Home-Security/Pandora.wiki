# Kompleksni dijelovi koda

Ovdje su dokumentirani dijelovi implementacije koji imaju vise logike, stanja ili rizika od "obicnih" komponenti.

## 1. Rucna implementacija auth tokena i middleware-a

Datoteka:

- `backend/src/index.ts`

Sto radi:

- generira token pomocu `crypto.createHmac`
- validira potpis i istek tokena
- sprema korisnika u PostgreSQL
- stiti privatne rute kroz `authenticateRequest`

Zasto je kompleksno:

- auth nije samo forma nego ukljucuje potpisivanje, provjeru, istek i autorizaciju
- middleware mora uskladiti payload tokena s korisnikom iz baze
- backend mora vratiti jasne 401 i 409 scenarije

Napomena:

Trenutna implementacija je dobra za razvojni projekt, ali za produkciju bi bilo sigurnije koristiti standardnu JWT biblioteku i odvojiti auth logiku iz jedne velike datoteke.

## 2. Protected route + shell za notifikacije

Datoteke:

- `web/src/App.tsx`
- `web/src/components/ProtectedRoute.tsx`
- `web/src/components/PublicRoute.tsx`
- `web/src/components/ProtectedShell.tsx`

Sto radi:

- razdvaja javne i privatne rute
- prijavljenom korisniku prikazuje zajednicki layout
- unutar istog shell-a injektira provider za notifikacije i toast container

Zasto je kompleksno:

- mora ostati konzistentan auth flow izmedu login/register i privatnog dijela aplikacije
- notifikacije ne smiju raditi za anonimnog korisnika
- layout, routing i stanje notifikacija moraju se sloziti bez dupliciranja logike po stranicama

## 3. Real-time notifikacije preko pollinga

Datoteka:

- `web/src/contexts/NotificationsContext.tsx`

Sto radi:

- svakih 10 sekundi poziva backend
- usporeduje nove alarme sa setom prethodno vidjenih ID-eva
- za nove alarme generira toastove
- za kriticne alarme aktivira zvucni signal
- upravlja unread countom i akcijama oznacavanja procitanog

Zasto je kompleksno:

- mora razlikovati "prvo ucitavanje" od stvarno novog alarma
- mora drzati vise stanja istovremeno: listu alarma, toast queue, seen IDs, loading i refresh
- audio signal mora graceful failati u browserima koji traze user gesture

## 4. Detalj kamere i simulirani live stream

Datoteka:

- `web/src/pages/CameraDetailPage.tsx`

Sto radi:

- dohvat kamere po ID-u
- prikaz online i offline stanja
- simulacija video feeda sa scanline, noise i vignette efektima
- play/pause i fullscreen kontrole
- auto-hide kontrola i timestamp overlay
- uredivanje i brisanje iz istog ekrana

Zasto je kompleksno:

- kombinira network state, UI state i browser fullscreen API
- mora pokriti i online i offline scenarij
- koristi vise `useEffect`, `useRef` i `useCallback` mehanizama koji se lako pokvare ako se logika kasnije mijenja

## 5. Upravljanje kamerama kroz modale i refresh ciklus

Datoteke:

- `web/src/pages/CamerasPage.tsx`
- `web/src/components/CameraFormModal.tsx`
- `web/src/components/ConfirmModal.tsx`

Sto radi:

- dohvat liste kamera
- filtriranje po statusu
- otvaranje modala za create i edit
- potvrdu brisanja
- ponovno ucitavanje popisa nakon svake mutacije

Zasto je kompleksno:

- jedna stranica pokriva vise tokova: list, create, edit, delete
- akcije na kartici ne smiju nehotice aktivirati navigaciju na detalj
- nakon svake promjene stanje mora ostati sinkronizirano s backendom

## 6. Stranica senzora s dva prikaza i vise filtera

Datoteka:

- `web/src/pages/SensorsPage.tsx`

Sto radi:

- koristi tipove senzora i statusa
- filtrira po tipu i statusu
- prikazuje iste podatke kao kartice i kao tablicu
- mapira tipove senzora na vlastite SVG ikone i vizualni stil

Zasto je kompleksno:

- ista domena se renderira u dva razlicita prikaza
- vizualni sustav mora ostati konzistentan za vise tipova senzora
- komponenta je trenutno spremna za kasniju zamjenu mock podataka API pozivom

## 7. Mobilna navigacija i sirenje aplikacije

Datoteke:

- `mobile/App.tsx`
- `mobile/src/navigation/RootStack.tsx`
- `mobile/src/components/DrawerMenu.tsx`
- `mobile/src/screens/CamerasScreen.tsx`
- `mobile/src/screens/CameraDetailScreen.tsx`

Sto radi:

- postavlja globalnu navigaciju i temu
- razdvaja auth ekrane i glavne ekrane
- omogucuje sirenje mobilne aplikacije bez rusenja osnovnog toka

Zasto je kompleksno:

- mobilni flow mora biti konzistentan s web auth flowom
- broj ekrana raste pa je navigacijska struktura vec sada vazna arhitektonska odluka
- dio ekrana je stvarno implementiran, a dio placeholder, pa je bitno da routing ostane cist i prosiriv
