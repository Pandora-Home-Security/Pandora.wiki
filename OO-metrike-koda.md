# OO metrike koda

> Vježba 8 — analiza metrika koda, usporedba s uvriježenim vrijednostima i zaključci.

## Cilj i metoda

Cilj je kvantificirati veličinu i složenost koda te usporediti s uobičajenim
pragovima (vidi npr. [C# Corner — Code Metrics](https://www.c-sharpcorner.com/article/measure-your-code-using-code-metrics/)).

Kako je projekt u TypeScriptu (miješani objektno-orijentirani i funkcijski stil),
fokus je na metrikama koje se prirodno primjenjuju: **broj linija koda (LOC) po
datoteci**, **broj odgovornosti po modulu** te **veličina/složenost najvećih
jedinica**. Mjereno nad izvornim kodom (bez `node_modules`, `dist` i testova).

## Rezultati mjerenja

- **Ukupno: 16 101 linija koda u 68 datoteka.**
- API rute u jednoj datoteci (`backend/src/index.ts`): **25**.

Najveće datoteke:

| Linija | Datoteka |
|---|---|
| 1243 | `mobile/src/screens/AnalyticsScreen.tsx` |
| 971 | `mobile/src/screens/UsersScreen.tsx` |
| 956 | `mobile/src/screens/SensorsScreen.tsx` |
| 866 | `mobile/src/screens/CameraDetailScreen.tsx` |
| 743 | `backend/src/index.ts` |
| 682 | `mobile/src/screens/CamerasScreen.tsx` |
| 647 | `web/src/pages/SensorsPage.tsx` |
| 450 | `web/src/pages/CameraDetailPage.tsx` |
| 445 | `web/src/pages/UsersPage.tsx` |

## Usporedba s uvriježenim vrijednostima

| Metrika | Uvriježeni prag | Stanje u projektu |
|---|---|---|
| LOC po datoteci | ~200–400 (poželjno) | **11 datoteka > 450**, najveća **1243** ❌ |
| Odgovornosti po modulu | 1 (Single Responsibility) | `index.ts` drži 25 ruta + auth + mock podatke ❌ |
| Veličina komponente/ekrana | da stane "u glavu" | mobilni ekrani 600–1243 LOC ❌ |

Zaključak: nekoliko datoteka znatno premašuje uobičajene pragove, što je signal za
**previše odgovornosti po jedinici** (low cohesion / "god file").

## Učinjena poboljšanja

U sklopu vježbi već je smanjena složenost izdvajanjem čistih modula:
- `backend/src/lib/token.ts` i `validation.ts` — izvučeni iz `index.ts`,
- `web/src/lib/analytics.ts` — agregacije izvučene iz `AnalyticsPage`,
- uklonjeno **dupliciranje** validacije (3 ista bloka → jedan validator),
- ti su moduli sada pokriveni **jediničnim testovima**.

## Preporuke

1. **Razbiti `backend/src/index.ts`** na rute/kontrolere + repozitorijski sloj
   (vidi [Arhitektonski obrasci](Arhitektonski-obrasci)).
2. **Razbiti velike mobilne ekrane** (npr. `AnalyticsScreen` 1243 LOC) na manje
   komponente i *custom hookove* za logiku.
3. Postaviti "meki" prag (npr. ESLint `max-lines`, `complexity`) kako bi se rast
   datoteka pratio automatski.

## Reprodukcija

Brojanje linija po datoteci radi se skriptom nad `backend/src`, `web/src`,
`mobile/src` i `shared` (filtrirano bez `node_modules`, `dist`, `*.test.*`).
