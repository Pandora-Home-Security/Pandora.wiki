# Profiliranje koda

> Vježba 6 — analiza (dijela) programskog koda, zaključci i pokušaj poboljšanja.

## Cilj

Izmjeriti veličinu produkcijskog *bundlea* web aplikacije, identificirati najveći
doprinos i predložiti konkretno poboljšanje inicijalnog učitavanja.

## Što i kako mjerimo

Produkcijski build web aplikacije (Vite + Rollup):

```bash
cd web
npm run build
```

Vite ispisuje veličinu svakog izlaznog *chunka* (sirovo i nakon gzip kompresije).

## Rezultat mjerenja (baseline)

| Datoteka (dist) | Veličina | gzip |
|---|---|---|
| `assets/index-*.js` | **701.44 kB** | 197.11 kB |
| `assets/index-*.css` | 75.45 kB | 12.60 kB |
| `index.html` | 0.42 kB | 0.29 kB |

- Transformirano **695 modula** u **jedan** JS *chunk*.
- Vite automatski upozorava:
  > *(!) Some chunks are larger than 500 kB after minification. Consider using dynamic `import()` to code-split the application.*

## Analiza i zaključak

Cijela aplikacija učitava se kao **jedan monolitni JS *chunk* od ~701 kB**. Glavni
pojedinačni doprinos je biblioteka za grafove **`recharts`** (uvlači i `d3` module),
a ona se koristi **samo** na stranici *Analitika*. Trenutno se ipak učitava odmah pri
prvom otvaranju aplikacije (npr. na *Login* ekranu), iako većini korisnika nije
potrebna prije nego dođu na analitiku.

Zaključak: inicijalno učitavanje je nepotrebno teško jer se kod rijetko korištene
stranice učitava unaprijed.

## Predloženo poboljšanje

**Code-splitting** pomoću `React.lazy` + `<Suspense>` za rute, prvenstveno za
*Analitiku* (i ostale teže stranice). Time se `recharts` izdvaja u zaseban *chunk*
koji se učitava tek kad korisnik otvori analitiku.

```tsx
// umjesto: import AnalyticsPage from './pages/AnalyticsPage';
const AnalyticsPage = lazy(() => import('./pages/AnalyticsPage'));

// rute omotane u Suspense s fallbackom (spinner)
<Suspense fallback={<LoadingState />}>
  <Routes>...</Routes>
</Suspense>
```

**Očekivani učinak:** glavni *chunk* pada ispod Viteovog praga od 500 kB, a `recharts`
(~nekoliko stotina kB) se prebacuje u zasebni *chunk* koji se dohvaća na zahtjev →
brže prvo učitavanje i prijava.

## Reprodukcija

Mjerenje je ponovljivo s `npm run build` u `web/`; usporedba prije/poslije radi se
na temelju ispisanih veličina *chunkova*.
