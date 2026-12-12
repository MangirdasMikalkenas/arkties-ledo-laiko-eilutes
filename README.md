# Arkties jūros ledo ploto laiko eilutės analizė ir prognozavimas (1979–2025)

Mėnesinės Arkties jūros ledo ploto eilutės analizė R kalba: nuo duomenų nuskaitymo ir stacionarumo testų iki modelių palyginimo ir prognozių vertinimo testo imtyje. Laiko eilučių analizės kurso projektas, 2026 m.

![Arkties jūros ledo plotas 1979–2025](figures/laiko_grafikas.png)

## Pagrindiniai rezultatai

- **Eilutė stacionari aplink deterministinį trendą** (d = 0, D = 0). Trendas kiekvienam mėnesiui savas, o 2004 m. liepą lygis nukrinta maždaug 0,43 mln. km². Išvada dėl sezoninio diferencijavimo silpnesnė, todėl palyginimui įvertintas ir SARIMA modelis su D = 1.
- **Ledo plotas mažėja vidutiniškai ~0,56 mln. km² per dešimtmetį**, bet rugsėjį–spalį (~0,84) maždaug 2,3 karto sparčiau nei gegužę (~0,36). Dėl to sezoninė amplitudė didėja: 1980-aisiais vidutiniškai 8,66, 2010-aisiais 10,01 mln. km².
- **Geriausias modelis – regresija su mėnesių trendais, lygio lūžiu ir AR(2) paklaidomis.** Testo imtyje (2021–2025 m.) jo RMSE 0,401 mln. km², MAPE 4,1 %, RMSE 29 % mažesnė nei sezoninio naiviojo etalono. Jis tiksliausias ir rolling-origin patikroje, ir neįtraukus 2025 m., kai pasikeitė duomenų šaltinis.
- **2021–2025 m. ledo buvo daugiau, nei prognozavo visi modeliai**, ypač vasarą–rudenį. Rolling-origin patikroje (2010–2020 m.) tokio poslinkio nebuvo. Paaiškinimas: po 2007 m. rugsėjo minimumai nustojo nuosekliai mažėti, o tiesiniai mėnesių trendai šį kritimą tęsia.
- **Ribotumas:** geriausio modelio prognozės intervalai per siauri birželį–lapkritį (95 % intervalo padengimas 76,7 %). Bootstrap intervalai to neištaiso.

## Duomenys

- **Šaltinis:** NSIDC [Sea Ice Index (G02135), 4.0 versija](https://nsidc.org/data/g02135/versions/4), DOI [10.7265/a98x-0f50](https://doi.org/10.7265/a98x-0f50).
- **Kintamasis:** Šiaurės pusrutulio ledo plotas *extent*, mln. km² (25 × 25 km langeliai, kuriuose ledo koncentracija ne mažesnė kaip 15 %).
- **Laikotarpis:** 1979-01–2025-12, 564 mėnesiniai stebėjimai. Mokymo imtis 1979–2020 m. (504 mėn.), testo imtis 2021–2025 m. (60 mėn.).
- **Trūkstamos reikšmės:** 1987-12 ir 1988-01 (palydovo gedimas). Įrašytos regresija, įvertinta tik mokymo imtyje.
- **Šaltinio pasikeitimas:** nuo 2025-01 duomenys gaunami iš AMSR2 prietaiso (NSIDC-0803), anksčiau – iš SSMIS (NSIDC-0051). Visi AMSR2 mėnesiai patenka tik į testo imtį, o tikslumas papildomai perskaičiuotas be jų.

Repozitorijoje yra 2026-12-06 atsisiųsta duomenų kopija, todėl rezultatus galima atkurti tiksliai.

## Analizės eiga

| Dalis | Turinys |
|---|---|
| A. Duomenys | Nuskaitymas iš NSIDC, trūkstamos reikšmės, mokymo ir testo imtys |
| B. Žvalgomoji analizė | Laiko grafikas, ACF/PACF, STL dekompozicija, mėnesių trendai, amplitudės ir lygio ryšys |
| C. Stacionarumas | ADF, KPSS, Zivot–Andrews (struktūrinis lūžis), HEGY ir Canova–Hansen (sezoninės vienetinės šaknys), testų regresijų liekanų patikra |
| D. Modeliai | Regresija su ARMA paklaidomis (BIC paieška tarp 144 modelių, 4 deterministinės dalies specifikacijos), ETS, SARIMA su sezoniniu skirtumu |
| E. Liekanų diagnostika | Ljung–Box, Jarque–Bera, ARCH, QQ grafikai, sklaida pagal mėnesius |
| F. Prognozių vertinimas | Tikslumas testo imtyje, intervalų padengimas pagal sezoną, bootstrap intervalai, rolling-origin patikra, patikra be AMSR2 mėnesių |
| G. Išvados | Rekomenduojamas modelis ir ribotumai |

## Modelių palyginimas

Prognozės 60 mėnesių į priekį (2021–2025 m.). RMSE ir MAE – mln. km², padengimas – kiek faktinių reikšmių pateko į intervalą (%). Rolling-origin stulpelyje – RMSE prognozuojant 12 mėn. į priekį, 2010–2020 m.

| Modelis | RMSE | MAE | MAPE, % | 80 % padengimas | 95 % padengimas | RMSE, rolling-origin |
|---|---|---|---|---|---|---|
| **Mėn. trendai + lygio lūžis + AR(2)** | **0,401** | **0,345** | **4,09** | 63,3 | 86,7 | **0,373** |
| Mėn. trendai + ARMA(1,1), be lūžio | 0,460 | 0,401 | 4,80 | 51,7 | 86,7 | 0,382 |
| Bendras trendas + ARMA(2,0)(1,1)₁₂ | 0,482 | 0,413 | 4,23 | 51,7 | 88,3 | 0,423 |
| SARIMA(1,0,1)(0,1,1)₁₂ + dreifas | 0,494 | 0,433 | 4,89 | 48,3 | 88,3 | 0,381 |
| ETS(A,N,A) | 0,553 | 0,493 | 5,80 | 96,7 | 100,0 | 0,543 |
| Sezoninis naivusis (etalonas) | 0,565 | 0,463 | 5,78 | 85,0 | 95,0 | 0,431 |

![Testo imties prognozės su 80 % ir 95 % intervalais](figures/prognozes.png)

Rugsėjo (metinio minimumo) prognozės rodo, kur modeliai klysta labiausiai: mėnesių trendų modeliai tęsia statų rugsėjo kritimą, o faktinės reikšmės 2021, 2022 ir 2025 m. išeina už 95 % intervalo.

![Rugsėjo prognozės 2021–2025 m.](figures/rugsejo_prognozes.png)

## Ką parodo šis projektas

- Visą laiko eilutės analizės ciklą: nuo neapdorotų duomenų iki pagrįstos rekomendacijos.
- Stacionarumo tyrimą su struktūriniu lūžiu ir sezoninėmis vienetinėmis šaknimis. Testų išvados neimamos aklai: tikrinama, ar galioja pačios testų regresijos.
- Modelių atranką pagal BIC su leistinumo sąlyga (šaknų moduliai) ir dviejų požiūrių palyginimą: deterministinio trendo (TS) ir stochastinio (DS).
- Sąžiningą prognozių vertinimą: atskira testo imtis, naivusis etalonas, rolling-origin patikra, intervalų padengimas, bootstrap.
- Kritišką rezultatų vertinimą: aiškiai aprašyti modelio ribotumai ir ką daryčiau kitaip.
- Atkuriamą kodą: fiksuota imties pabaiga, išsaugota duomenų kopija, `set.seed()`, nurodytos paketų versijos.

## Kaip paleisti

Reikia R (rezultatai gauti su R 4.6.1) ir Jupyter su R branduoliu (IRkernel).

```r
install.packages(c("forecast", "urca", "uroot", "FinTS", "ggplot2", "dplyr", "patchwork", "IRkernel"))
IRkernel::installspec()
```

```bash
jupyter notebook arkties_ledo_analize.ipynb
```

Užrašų knygelė ieško duomenų kopijos `NSIDC_N_extent_v4.0_atsisiusta_*.csv` tame pačiame aplanke. Jei jos nėra, duomenys atsisiunčiami iš NSIDC iš naujo. Tada rezultatai gali šiek tiek skirtis, nes preliminarios AMSR2 reikšmės perskaičiuojamos.

Paketų versijos: forecast 9.0.2, urca 1.3.4, uroot 2.1.3, FinTS 0.4.9, ggplot2 4.0.3, dplyr 1.2.1, patchwork 1.3.2.

## Failai

```
├── README.md
├── arkties_ledo_analize.ipynb                      # užrašų knygelė su kodu ir rezultatais
├── arkties_ledo_analize.html                       # ta pati ataskaita HTML formatu
├── NSIDC_N_extent_v4.0_atsisiusta_2026-12-06.csv   # naudota duomenų kopija
└── figures/                                        # README grafikai
```

`.ipynb` failą GitHub atvaizduoja su visais grafikais. HTML versiją atsisiųskite ir atidarykite naršyklėje.

Kaip rengiant darbą naudotas dirbtinis intelektas, aprašyta užrašų knygelės priede.

## Duomenų citavimas

National Snow and Ice Data Center. *Sea Ice Index (G02135), Version 4.* Boulder, Colorado, USA. https://doi.org/10.7265/a98x-0f50

---

### In English

Time series analysis of monthly Arctic sea ice extent (NSIDC Sea Ice Index, 1979–2025) in R. The project covers exploratory analysis, unit-root testing with a structural break and seasonal unit roots (ADF, KPSS, Zivot–Andrews, HEGY, Canova–Hansen), model selection by BIC, residual diagnostics and out-of-sample forecast evaluation (hold-out set, rolling origin, interval coverage, bootstrap). The selected model is a regression with month-specific trends, a level shift in July 2004 and AR(2) errors. On the 2021–2025 test set it achieved RMSE 0.401 million km² (MAPE 4.1 %), 29 % lower than the seasonal naive benchmark, and it outperformed ETS and SARIMA alternatives. The notebook text is in Lithuanian.
