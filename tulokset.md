# Okunin lain analyysin tulokset — Suomi

- **Ajettu:** 2026-12-01 23:31:05 UTC
- **Datan viimeinen havainto (v/v-aineisto):** 2026Q3
- **Datan viimeinen havainto (q/q-aineisto):** 2026Q3
- **Lähde:** Tilastokeskuksen PxWeb-rajapinta (StatFin), haettu ajonaikaisesti — ei kovakoodattua tai simuloitua dataa.
- Tämä tiedosto on generoitu automaattisesti komennolla `python main.py` (ks. `okun_suomi/raportti.py`). Älä muokkaa käsin — muutokset ylikirjoittuvat seuraavalla ajolla. Committoi tiedosto versionhallintaan, jotta tulosten muutokset näkyvät diffinä.

---
## 1. Alkuperäinen spesifikaatio (v/v, OLS)

Malli: `Δtyöttömyysaste_t = a + b · BKT_kasvu_t + e_t` (Δtyöttömyysaste = muutos vuodentakaisesta, %-yks.; BKT_kasvu = volyymin muutos vuodentakaisesta, %)

Aikaväli: 2010Q1 – 2026Q3  N = 67

| Termi | Kerroin | Keskivirhe | t-arvo | p-arvo |
|---|---:|---:|---:|---:|
| Vakio (a) | 0.2446 | 0.1095 | 2.232 | 0.0290 |
| BKT-kasvu (b) | -0.1434 | 0.0471 | -3.042 | 0.0034 |

- Selitysaste R²: 0.1247
- Kynnyskasvu -a/b: **1.706 %/vuosi** (BKT:n kasvuvauhti, jolla työttömyysaste ei muutu)

## 2. Robustisuustarkastelu

### 2.1 Koko aineisto (v/v)

N = 67, selittäjiä (vakio mukaan lukien) k = 2, vapausasteet df_resid = N-k = 65

| Termi | Kerroin | OLS-SE | NW-SE | AM-SE (esivalk.) |
|---|---:|---:|---:|---:|
| const | 0.2446 | 0.1095 | 0.1822 | 0.2766 |
| bkt_kasvu | -0.1434 | 0.0471 | 0.0219 | 0.0262 |

- Newey–West-viiveet L = 4; Andrews–Monahan-esivalkaisun jälkeiset viiveet L = 3
- Päätulokseksi valittu (konservatiivisin): **Andrews–Monahan (esivalk.)** (suurempi SE kahdesta HAC-vaihtoehdosta BKT-kasvun kokonaisvaikutukselle)
- Durbin–Watson: 0.464 (2.0 = ei autokorrelaatiota; <2 → positiivinen)
- Breusch–Godfrey (L=4): LM=40.301, p=0.0000 (H0: ei jäljellä olevaa autokorrelaatiota)
- Kynnyskasvu -a/Σb: **1.706 %/vuosi**

### 2.2 Otosvertailu: koko aineisto / ilman 2020–2021 / covid-dummy

Keskivirheet ovat kunkin mallin konservatiivisimman HAC-vaihtoehdon mukaisia (suluissa on keskivirhe kertoimen jälkeen); -a/Σb on annualisoitu.

| Malli | Vakio a (SE) | BKT-kerroin b (SE) | Covid-dummy (SE) | R² | N | -a/Σb, %/v |
|---|---:|---:|---:|---:|---:|---:|
| Koko aineisto (v/v) | 0.245 (0.277) | -0.143 (0.026) | – | 0.1247 | 67 | 1.706 |
| Ilman 2020–2021 | 0.210 (0.283) | -0.137 (0.039) | – | 0.0803 | 59 | 1.535 |
| Covid-dummy mukana | 0.212 (0.300) | -0.139 (0.028) | 0.241 (0.414) | 0.1324 | 67 | 1.526 |

### 2.3 Kausitasoituksen varmistus (q/q-sarjat)

PxWeb-metatiedoista (GET-pyyntö taulukon metatietoihin ajon aikana) haettu ja tarkistettu, että kummankin sarjan selite mainitsee kausitasoituksen.

| Muuttuja | Taulukko | Sisältökoodi | PxWeb-selite |
|---|---|---|---|
| BKT:n neljännesmuutos (bkt_kasvu_qoq_L*) | `https://pxdata.stat.fi/PxWeb/api/v1/fi/StatFin/ntp/132h.px` | `vol_kk_kausitvv2015` | Kausitasoitetun ja työpäiväkorjatun sarjan volyymin muutos edellisneljänneksestä, % |
| Työttömyysasteen taso, josta q/q-muutos lasketaan | `https://pxdata.stat.fi/PxWeb/api/v1/fi/StatFin/tyti/135z.px` | `Tyottaste_kausi` | Työttömyysaste, %, kausitasoitettu sarja |

### 2.4 Neljännesmuutokset, viiveet 0-4 (q/q)

N = 66, selittäjiä (vakio mukaan lukien) k = 6, vapausasteet df_resid = N-k = 60

| Termi | Kerroin | OLS-SE | NW-SE | AM-SE (esivalk.) |
|---|---:|---:|---:|---:|
| const | 0.1047 | 0.0469 | 0.0447 | 0.0413 |
| bkt_kasvu_qoq_L0 | -0.1073 | 0.0352 | 0.0327 | 0.0318 |
| bkt_kasvu_qoq_L1 | -0.0972 | 0.0360 | 0.0345 | 0.0370 |
| bkt_kasvu_qoq_L2 | -0.0737 | 0.0356 | 0.0256 | 0.0256 |
| bkt_kasvu_qoq_L3 | -0.0239 | 0.0360 | 0.0221 | 0.0223 |
| bkt_kasvu_qoq_L4 | -0.0751 | 0.0350 | 0.0231 | 0.0218 |

- Newey–West-viiveet L = 3; Andrews–Monahan-esivalkaisun jälkeiset viiveet L = 3
- Päätulokseksi valittu (konservatiivisin): **Andrews–Monahan (esivalk.)** (suurempi SE kahdesta HAC-vaihtoehdosta BKT-kasvun kokonaisvaikutukselle)
- Durbin–Watson: 2.134 (2.0 = ei autokorrelaatiota; <2 → positiivinen)
- Breusch–Godfrey (L=3): LM=4.165, p=0.2442 (H0: ei jäljellä olevaa autokorrelaatiota)
- BKT-kasvun pitkän aikavälin vaikutus (Σb, 5 viivettä, Andrews–Monahan (esivalk.)-SE): Σb = -0.3773, SE = 0.0792, t = -4.764, p = 0.0000
- Viiveiden yhteismerkitsevyys (Wald F, H0: kaikki BKT-viiveiden kertoimet = 0): F(5,60) = 8.710, p = 0.0000
- Kynnyskasvu -a/Σb: 0.277 %/neljännes → annualisoituna **1.115 %/vuosi**

### 2.5 Jäännösten kausivaihtelutesti

Malli: Neljännesmuutokset, viiveet 0-4 (q/q). Apuregressio: OLS-jäännös ~ vakio + Q2 + Q3 + Q4 (Q1 = referenssi).

| Termi | Kerroin | SE | t | p |
|---|---:|---:|---:|---:|
| const | 0.0010 | 0.0845 | 0.012 | 0.9904 |
| Q_2 | -0.0387 | 0.1177 | -0.329 | 0.7435 |
| Q_3 | 0.0626 | 0.1177 | 0.531 | 0.5971 |
| Q_4 | -0.0295 | 0.1195 | -0.247 | 0.8056 |

Yhteismerkitsevyys (F-testi, H0: ei kausivaihtelua jäännöksissä): F(3,62) = 0.309, p = 0.8189

**p ≥ 0.05: ei tilastollista näyttöä jäljellä olevasta kausivaihtelusta** jäännöksissä.

## 3. Kynnyskasvu -a/Σb kaikissa spesifikaatioissa, annualisoituna

BKT:n kasvuvauhti (%/vuosi), jolla työttömyysaste ei muutu. q/q-mallien neljänneskohtainen kynnys annualisoidaan korkoa korolle -periaatteella `(1+g/100)^4 - 1`.

| Spesifikaatio | Alkuperäinen yksikkö | Kynnyskasvu, %/vuosi |
|---|---|---:|
| Alkuperäinen (v/v, OLS, ei-robusti) | v/v | 1.706 |
| Koko aineisto (v/v, konservatiivinen HAC) | v/v | 1.706 |
| Ilman 2020–2021 (v/v, konservatiivinen HAC) | v/v | 1.535 |
| Covid-dummy, ei-covid-tila (v/v, konservatiivinen HAC) | v/v | 1.526 |
| Neljännesmuutokset, Σb viiveille 0-4 (q/q, konservatiivinen HAC) | q/q | 1.115 |
