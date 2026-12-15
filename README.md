# Drought and extreme rainfall in Syria under climate change

How could droughts and extreme daily rainfall change over Syria and the Euphrates–Tigris basin at **+1.5 °C, +2 °C and +3 °C of global warming**? This repository contains an open, reproducible analysis of the CMIP6 multi-model ensemble and the ERA5 reanalysis from the Copernicus Climate Change Service (C3S). It runs in Google Colab with a free Climate Data Store account.

> Individual analysis developed in the context of the *GeoHumanitarian Action* course, Copernicus Master in Digital Earth (Paris Lodron University of Salzburg), as a contribution to a group assignment on water resources in Syria.
> It describes how the climate **hazard** may change. It is not a hydrological forecast or a risk assessment.

![Study area and analysis regions](figures/fig0_study_area.png)

---

## Background: why water matters in Syria

**A country that lives from winter rain.** Most of Syria's cereals are rain-fed, so a poor winter quickly turns into a food crisis. The 2007–2010 drought is the best-known example.

In 2024/25 Syria went through one of its worst droughts in almost 40 years. FAO estimated the 2025 wheat harvest at 0.9–1.1 million tonnes, compared with about 4.1 million tonnes a year before 2011 [1, 2]. The UN put around 16 million people at risk of food insecurity [3]. A year later, the Euphrates rose quickly and flooded riverside fields at harvest time [4]. This is why the analysis looks at **both** drought and extreme rainfall.

**Water that comes from upstream.** Almost 90 % of the Euphrates flow originates in Turkey [5]. The dams of the Southeastern Anatolia Project (Atatürk, Keban, Ilısu) regulate how much water reaches Syria and Iraq [6].

- A 1987 Turkey–Syria protocol sets an average of more than 500 m³/s at the border.
- A 1989 Syria–Iraq agreement splits the incoming water 42 % / 58 %.
- There is no binding agreement covering the whole basin [7].

In dry years, flows far below 500 m³/s have been reported, for example about 250 m³/s in April 2025 [8]. The reasons for these low flows are politically disputed.

**Two water systems in one country.** The Euphrates matters for the whole of Syria, not only the east. The north-east is the country's breadbasket, the Euphrates dams produce hydropower, and Aleppo's drinking water is pumped from the Euphrates at al-Khafsa, on Lake Assad [16]. By contrast, Damascus, Homs, Hama and the coast depend on local rainfall, karst springs and groundwater in smaller basins (Orontes, coastal, Barada–Awaj, Yarmouk).

For this reason the analysis **splits Syria by river basin**. This is a functional split, and it largely follows the climate gradient from the Mediterranean west to the semi-arid interior.

**Capacity to adapt.** After more than 14 years of conflict, irrigation networks are damaged and groundwater is over-extracted, so the same climate hazard has a larger impact [1, 9]. Climate is one stress factor among others. The role of the 2007–2010 drought in the onset of the conflict [10] is contested [11], and it is not assumed here.

## Regions

The regions overlap by design.

| Region | Why it is included |
|---|---|
| **Syria** | Whole country; also used for the ERA5 reference drought |
| **Western Syria** (outside the basin) | The cities: Orontes, coastal, Barada–Awaj and Yarmouk basins, fed by local rain and springs |
| **Eastern Syria** (inside the basin) | Food, hydropower and Aleppo's water, fed by the Euphrates |
| **Basin: headwaters (Turkey)** | Where the Euphrates and Tigris water is generated |
| **Basin: Iraq (downstream)** | Downstream user of the same water |
| **Euphrates–Tigris basin** | The whole system (within Turkey, Syria and Iraq) |

## Data

| Dataset | Use | Licence |
|---|---|---|
| [C3S Interactive Climate Atlas dataset](https://cds.climate.copernicus.eu/datasets/multi-origin-c3s-atlas): CMIP6 (historical, SSP2-4.5, SSP5-8.5) and ERA5 (1940–2025) | Rx1day, SPEI-6, SPI-6 and monthly precipitation, 1° grid | CC-BY 4.0 |
| [CMIP6 warming-level table](https://github.com/ecmwf-projects/c3s-atlas) (C3S Atlas) | 20-year window in which each model reaches each warming level | Apache-2.0 |
| [HydroBASINS](https://www.hydrosheds.org/products/hydrobasins) level 4 [12] | Euphrates–Tigris basin boundary | HydroSHEDS licence (attribution) |
| [Natural Earth](https://www.naturalearthdata.com) | Countries, rivers, lakes | Public domain |

## Method

1. **Global warming levels (IPCC AR6 approach).** For each model, the 20-year window in which it reaches +1.5, +2 or +3 °C is compared with 1995–2014. This way "+2 °C" means the same for every model, whatever year it gets there.
2. **Validation.** The annual precipitation cycle of CMIP6 is compared with ERA5 for 1995–2014.
3. **Extreme rainfall (Rx1day).** Each model's annual maximum 1-day precipitation is normalised by that model's own 1995–2014 mean. The normalised values are pooled across models and fitted with a GEV distribution, with bootstrap 5–95 % ranges. The outputs are the new return period of today's 1-in-20-year event and its change in intensity.
4. **Drought (run theory [13]).** A drought event is a run of consecutive months with index < 0 that reaches ≤ −1 at least once; index values are capped at ±3. For each region and period the analysis reports:
   - drought frequency and duration;
   - the share of months in severe drought (index ≤ −1.5);
   - the return period of a drought as severe as the reference event, which is the **ERA5 drought covering the hydrological year 2007/08**, the core of the 2007–2010 drought.
5. **Two drought indices.**
   - **SPEI-6** [14] measures rainfall *minus* evaporative demand, so it includes the effect of heat.
   - **SPI-6** measures rainfall only.

   Temperature-based evaporation can overstate drying under strong warming, so the real change probably lies between the two indices.
6. **Robustness.** The maps mark grid cells where at least 80 % of the model–scenario samples agree on the direction of change.

## Key results

### When would these warming levels be reached?

| Scenario | +1.5 °C | +2 °C | +3 °C |
|---|---|---|---|
| SSP2-4.5 (intermediate emissions) | ~2031 (2008–2047) | ~2049 (2024–2079) | ~2066, only 10 of 24 models reach it |
| SSP5-8.5 (high emissions) | ~2026 (2008–2041) | ~2039 (2023–2055) | ~2056 (2041–2077) |

Each cell gives the median central year of the 20-year window across models, with the range across models in brackets.

### Drought

| Region | Metric | 1995–2014 | +2 °C | +3 °C |
|---|---|---|---|---|
| Syria | SPEI-6: % of months in severe drought | 9 % | 37 % | 53 % |
| Syria | SPI-6: return period of a 2007/08-like drought | ~83 yr | ~27 yr | ~18 yr |
| Western Syria | SPI-6: return period of a 2007/08-like drought | ~71 yr | ~19 yr | ~13 yr |
| Eastern Syria | SPI-6: return period of a 2007/08-like drought | ~62 yr | ~33 yr | ~18 yr |
| Euphrates–Tigris basin | SPEI-6: % of months in severe drought | 6 % | 31 % | 44 % |

- **Heat makes drought the norm.** With SPEI-6, the share of months in severe drought in Syria rises from 9 % today to about 37 % at +2 °C and 53 % at +3 °C. Droughts merge into multi-year episodes: their mean duration grows from about 14 to 36 months. This signal is robust across the whole region.
- **Less rain alone already matters.** With SPI-6, a rainfall deficit like that of 2007/08 would occur about 3 times more often at +2 °C and 5 times more often at +3 °C.
- **The two halves of Syria dry for different reasons.**
  - Rainfall decline (SPI) is strongest, and robust across models, in **western Syria**, Lebanon and the **Euphrates headwaters in south-eastern Turkey**. This is the Mediterranean drying signal.
  - Heat-driven drying (SPEI) peaks in the **semi-arid interior**: eastern Syria, the Euphrates valley and southern Iraq.
  - Further east, the models disagree on whether rainfall will increase or decrease.

![Severe drought maps](figures/fig8_severe_drought_map.png)

### Extreme rainfall

| Region | Warming | Today's 1-in-20-yr event becomes 1-in-… yr (5–95 %) | Intensity of that event (5–95 %) |
|---|---|---|---|
| Syria | +2 °C | 9.0 (7.7–12.0) | +11.5 % (6.0–14.9) |
| Syria | +3 °C | 7.1 (6.2–8.5) | +14.8 % (11.3–17.6) |
| Western Syria | +3 °C | 8.6 (7.0–10.9) | +11.6 % (7.9–15.9) |
| Eastern Syria | +3 °C | 6.8 (5.9–8.2) | +19.0 % (14.2–23.4) |
| Basin: Iraq (downstream) | +3 °C | 5.9 (4.9–7.6) | +24.9 % (17.5–31.0) |
| Euphrates–Tigris basin | +3 °C | 4.6 (4.0–5.4) | +20.5 % (16.3–23.8) |

- **Drier on average, but heavier when it rains.** Today's 1-in-20-year daily rainfall extreme becomes roughly a 1-in-7 to 1-in-9-year event over Syria.
- **The signal grows with warming.** At +2 °C it is still weak and only partly robust. At +3 °C, increases are widespread and robust over the interior, the Euphrates basin and Iraq, and are largest in the south-east (+20–25 %).
- **The Mediterranean coast shows little change.** In western Syria, model agreement remains low (62–77 % of models show an increase).

![Extreme rainfall change](figures/fig4_rx1day_change_map.png)

The full tables are in [`results/`](results/) and all figures are in [`figures/`](figures/).

## Limitations

**Data and resolution**
- At 1° (~100 km), the results are regional tendencies, not local projections.
- Raw (not bias-adjusted) model output is used. Relative changes and standardised indices reduce the effect of model biases.
- Compared with ERA5, CMIP6 underestimates winter–spring rain in the Turkish headwaters and in Iraq, probably because the Taurus and Zagros mountains are not resolved. Projections for the headwaters are therefore less constrained than for Syria.
- Each index is available for a different subset of CMIP6 models (SPEI-6: 20, SPI-6: 25). The two drought indices therefore do not come from exactly the same ensemble.
- +3 °C is reached by fewer models. Model–scenario samples are not fully independent, so model agreement may be slightly overstated.

**Methods**
- Pooling the GEV fit across models assumes the models share one distribution shape, and the 20-year windows are short, so read the ranges rather than the central values. The drought table has no uncertainty ranges.
- SPEI may overstate drying under strong warming; SPI acts as a lower bound. At +3 °C, SPEI droughts merge into very long events, so event counts saturate. The share of severe months is the better metric there.
- The west/east split is basin-based. Western Syria also contains the arid southern desert, which is included for Rx1day and excluded for drought because the index is undefined there. The individual western basins are too small to separate at 1°, and coastal cells are partly masked as sea.
- The Iranian tributaries of the Tigris lie partly outside the data box.

**From climate to water to people**
- This is a meteorological analysis, not a hydrological one. River flow, snowmelt, reservoirs and groundwater are not modelled, and the operation of upstream dams can amplify or buffer the climate signal.
- The results describe the **hazard**, not the **risk**. The natural next step is to combine them with exposure data (population, rain-fed and irrigated agriculture).

**Next steps:** higher-resolution data (CORDEX-MENA, DestinE Climate DT), soil moisture and runoff, a climate-based regional split, and exposure data.

## Repository structure

```
├── notebooks/
│   └── syria_drought_extremes.ipynb   # full analysis, with outputs
├── figures/                           # all figures (fig0–fig8, warming-level timing)
├── results/                           # result tables (CSV)
├── requirements.txt
└── README.md
```

## Reproducing the analysis

1. Create a free [Climate Data Store](https://cds.climate.copernicus.eu) account, copy your Personal Access Token, and accept the dataset licence on the *Download* tab of the [dataset page](https://cds.climate.copernicus.eu/datasets/multi-origin-c3s-atlas).
2. Open `notebooks/syria_drought_extremes.ipynb` in Google Colab and run all cells. The token is requested interactively and is never stored in the notebook.
3. The notebook downloads a small regional subset (30–42 °N, 34–49 °E) from the CDS, plus HydroBASINS and Natural Earth. The CDS queue and the GEV bootstrap can take some time. Figures and tables are exported to `syria_climate_results.zip`.

## Tools

Python · Google Colab · xarray · regionmask · GeoPandas · SciPy · pandas · Matplotlib · cdsapi · Copernicus Climate Data Store

## References

[1] FAO (2025). *The Syrian Arab Republic: Farmers struggle amid worst agricultural crisis in decades.* [Online](https://www.fao.org/syria/news/details/the-syrian-arab-republic--farmers-struggle-amid-worst-agricultural-crisis-in-decades/en)

[2] FAO GIEWS. *Country brief: Syrian Arab Republic.* [Online](https://www.fao.org/giews/countrybrief/country.jsp?code=SYR)

[3] Al-Monitor / AFP (2025). *Syria's wheat war: drought fuels food crisis for 16 million.* [Online](https://www.al-monitor.com/originals/2025/06/syrias-wheat-war-drought-fuels-food-crisis-16-million)

[4] Wikifarmer (2026). *Syria: from drought to Euphrates flood.* [Online](https://wikifarmer.com/library/en/article/syria-drought-euphrates-flood-farmers)

[5] AFP / phys.org (2021). *Shrinking Euphrates threatens disaster in Syria.* [Online](https://phys.org/news/2021-08-euphrates-threatens-disaster-syria.pdf)

[6] Asharq Al-Awsat. *Floods, drought raise questions over Türkiye's Tigris, Euphrates leverage.* [Online](https://english.aawsat.com/node/5288598)

[7] Syrian Network for Human Rights (SNHR). Report on Euphrates water flows. [Online](https://snhr.org/?p=78248)

[8] Enab Baladi (2025). *AANES warns of escalating Euphrates water crisis.* [Online](https://english.enabbaladi.net/archives/2025/04/aanes-warns-of-escalating-euphrates-water-crisis/)

[9] The National (2025). *Syria left high and dry as water system evaporates, experts say* (Mercy Corps report). [Online](https://www.thenationalnews.com/news/mena/2025/08/06/syria-drought-crisis-deepening/)

[10] C. P. Kelley, S. Mohtadi, M. A. Cane, R. Seager and Y. Kushnir, "Climate change in the Fertile Crescent and implications of the recent Syrian drought", *PNAS*, vol. 112, no. 11, pp. 3241–3246, 2015.

[11] J. Selby, O. S. Dahi, C. Fröhlich and M. Hulme, "Climate change and the Syrian civil war revisited", *Political Geography*, vol. 60, pp. 232–244, 2017.

[12] B. Lehner and G. Grill, "Global river hydrography and network routing: baseline data and new approaches to study the world's large river systems", *Hydrological Processes*, vol. 27, no. 15, pp. 2171–2186, 2013.

[13] T. B. McKee, N. J. Doesken and J. Kleist, "The relationship of drought frequency and duration to time scales", *8th Conference on Applied Climatology*, Anaheim, CA, 1993.

[14] S. M. Vicente-Serrano, S. Beguería and J. I. López-Moreno, "A multiscalar drought index sensitive to global warming: the Standardized Precipitation Evapotranspiration Index", *Journal of Climate*, vol. 23, no. 7, pp. 1696–1718, 2010.

[15] IPCC, *Climate Change 2021: The Physical Science Basis*, Chapter 11 and Atlas, 2021.

[16] UN News. *Syria: water restored in Aleppo after a 48-day shutdown, UNICEF reports.* [Online](https://news.un.org/en/node/523712)

## Author

Rocío López Peco — [rociolopeth.github.io](https://rociolopeth.github.io)
