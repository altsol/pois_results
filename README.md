# POIS — Open Irrigation Field Dataset

**Period:** 27 August–28 September 2026  
**Project:** POIS (Precise Olive Irrigation Solution) / OpenAgri  
**Organization** Altsol
**Contact Email** [ma.fragkopoulos@gmail.com](mailto:ma.fragkopoulos@gmail.com)

Field measurements from an olive-orchard smart-irrigation pilot: **soil moisture at 30 cm**, **water pressure**, and **flow**. **Field A** used a cloud-based Agricultural Digital Solution (ADS), **Field B** an edge-based ADS, and **Field C** was a regional bulletin-guided reference. Irrigation-command and equipment-event logs are not part of this dataset.

## Dashboard summary

| Indicator | Reported value |
|---|---:|
| Water volume: A / B / total | ~58 / ~83 / **~140 m³** |
| Completed irrigation zone-sessions | **31** |

*Volumes are rounded because they are affected by missing data (89.8% data completeness).*

## Pilot conditions and interventions

- **Zones A (cloud-based) and B (edge-based) share the same water supply infrastructure and are therefore subject to the same water availability and pressure fluctuations.**
- **Irrigation threshold:** The original agronomically calculated irrigation parameters included a **25.2% soil-moisture threshold (VWC)**, an irrigation dose of **46.8 mm (93.6 L/tree)**, and an estimated duration of **195 minutes**. During field validation, the threshold for Zones A and B was intentionally reduced to **21%** to account for sensor calibration discrepancies and **prevent excessively frequent irrigation (e.g., daily triggering in some cases)**, allowing more time between irrigation events. This was a pilot-specific operational adjustment, not a revised agronomic recommendation.
- **Reference Field C:** Bulletins indicated **8 m³/stremma** in each week **27 Aug–2 Sep**, **3–9 Sep**, **10–16 Sep**; and **0** for **17–23 Sep** and **24–30 Sep** (**24 m³/stremma** in total). These are bulletin quantities, **not independently metered Field C volumes**.
- **4 and 9 September:** The **common water-supply pressure was manually reduced** to test adaptation to restricted supply and gradual irrigation.
- **15–17 and 20–22 September:** Both gateways were affected by problems with their **shared photovoltaic power supply** due to extended cloudy periods. Voltage drops and communication failures caused **gaps in measurements** and missed LoRaWAN commands.
- **Rainfall:** **98.77 mm** was reported for 10–28 September, including **63.72 mm on 17 September**. Daily amounts (mm): 10 Sep 0.30; 16 Sep 13.34; 17 Sep 63.72; 18 Sep 1.20; 23 Sep 2.75; 24 Sep 1.50; 26 Sep 0.12; 27 Sep 11.69; 28 Sep 4.15. An additional **0.30 mm on 29 September** falls outside the dataset period. Rainfall reduced irrigation demand and the opportunities for comparison.
- **Data-quality notice:** These measurements include intentional interventions, sensor-calibration limitations, power and communication outages, and missing records.

## Project KPI Assessment

The pilot evaluated water consumption, fuel use, and farmer time requirements across three equivalent olive fields (3 stremmata each): **Zone A (Cloud ADS)**, **Zone B (Edge ADS)**, and **Zone C (conventional irrigation)**.

Seasonal water consumption for Zones A and B was estimated by extrapolating measurements from **27 August–15 September 2026**, using the actual irrigation consumption of reference **Zone C** as the baseline. This period was selected because substantial rainfall during the second half of September significantly reduced irrigation demand, making those observations less representative of normal irrigation conditions. Differences between the cloud- and edge-based systems primarily reflect field characteristics, irrigation tubing, and elevation rather than differences in ADS decision-making.

| KPI | Estimated result |
|---|---:|
| Water consumption reduction (A+B combined) | **13.71%** |
| Fuel consumption reduction — routine operation | **53.3%** |
| Fuel consumption reduction — including corrective visits | **36.7%** |
| Reduction in required travel and on-site presence — routine operation | **71–82%** |

The **routine-operation scenario** assumes one inspection visit every 15 days for both automated zones (A+B), compared with **18 actual visits to reference Zone C**, including two unsuccessful visits due to water unavailability and one additional visit for divided irrigation. The **corrective-visits scenario** additionally accounts for three exceptional visits required to resolve equipment failures during the monitoring period. These exceptional visits are counted only once and are not extrapolated across the season. Irrigation operating time represents required on-site presence rather than exclusively active labour, as other agricultural activities may take place during irrigation.

---

<p align="center">
  <a href="https://european-union.europa.eu/">
    <img src="https://rea.ec.europa.eu/sites/default/files/styles/embed_medium/public/2026-10/eu_funded_en_0.jpg?itok=fI6Otcjw" alt="Funded by the European Union" width="300">
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://horizon-openagri.eu/">
    <img src="https://raw.githubusercontent.com/agstack/OpenAgri-UserDashboard/main/public/logo.png" alt="OpenAgri" width="180">
  </a>
</p>

---

*This dataset is part of a sub-project that has received funding from the European Union's Horizon Europe research and innovation programme under project OpenAgri (grant agreement No 101134083)*
