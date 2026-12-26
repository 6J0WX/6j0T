# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 04:00 EST Sat Dec 26.
Generated 04:52 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:22.

## Now
- **Wind (est.)** SSW 191° at **2 kt**, gust/peak est. **5 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = 2-station METAR vector average (KCAE/KCUB calm, variable or stale).
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: no heat index/wind chill (wind chill only below 50 °F, heat index from 80 °F)
- Rwy 18: headwind 2, crosswind 1 R · Rwy 36: headwind -2, crosswind 1 L (sustained).
- Temp/dew **26/24 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.44 · **DA -2240 ft** · KCAE sky CLR

## Next 6 h

| Time | Wind | Gust | Rwy 18 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 04:00 (obs/est) | 191° 2 | 5 | 2 / 1 R (g 2 R) | 26/24 | -2240 | 400 | 1 | none |  |
| 05:00 | 207° 1 | 4 | 1 / 0 (g 2 R) | 26/23 | -2240 | 400 | 1 | none |  |
| 06:00 | 198° 1 | 4 | 1 / 0 (g 2 R) | 23/22 | -2460 | 380 | 1 | none |  |
| 07:00 | 196° 1 | 4 | 1 / 0 (g 2 R) | 24/21 | -2390 | 340 | 2 | none |  |
| 08:00 | 204° 1 | 4 | 0 / 0 (g 2 R) | 24/22 | -2390 | 350 | 1 | none |  |
| 09:00 | 220° 1 | 4 | 1 / 1 R (g 3 R) | 32/27 | -1810 | 430 | 1 | none |  |
| 10:00 | 221° 1 | 4 | 1 / 1 R (g 3 R) | 39/30 | -1310 | 570 | 1 | none |  |

**Outlook:** wind SSW–SW 1–1 kt, peak gust ~4 kt around 10:00. Max 18 crosswind 1 kt sustained / 3 kt gust. DA up to -1310 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 04:00 | 05:00 | 06:00 | 07:00 | 08:00 | 09:00 | 10:00 |
|---|---|---|---|---|---|---|---|
| 12000 | **35 kt 252° +0°C** (speed) | **36 kt 254° +0°C** (shear,speed) | 35 kt 256° -0°C | 34 kt 254° -0°C | 32 kt 253° -0°C | 32 kt 249° -0°C | 33 kt 247° -0°C |
| 10500 | 30 kt 252° +3°C | 32 kt 256° +3°C | 30 kt 260° +3°C | 28 kt 258° +2°C | 27 kt 257° +2°C | 27 kt 253° +2°C | 28 kt 251° +2°C |
| 9000 | 23 kt 247° +5°C | 24 kt 253° +5°C | 24 kt 260° +5°C | 23 kt 261° +5°C | 22 kt 260° +5°C | 22 kt 257° +5°C | 23 kt 257° +5°C |
| 7500 | 16 kt 233° +6°C | 17 kt 241° +6°C | 17 kt 250° +6°C | 17 kt 257° +6°C | 16 kt 258° +6°C | 17 kt 261° +6°C | 18 kt 263° +6°C |
| 6000 | 9 kt 222° +6°C | 10 kt 224° +6°C | 10 kt 233° +5°C | 10 kt 241° +6°C | 10 kt 243° +6°C | 11 kt 256° +5°C | 11 kt 265° +5°C |
| 4500 | 3 kt 244° +5°C | 2 kt 209° +5°C | 4 kt 200° +5°C | 4 kt 200° +5°C | 5 kt 193° +5°C | 5 kt 203° +4°C | 5 kt 218° +4°C |
| 3000 | 3 kt 314° +4°C | 1 kt 355° +3°C | 1 kt 130° +3°C | 2 kt 142° +3°C | 5 kt 154° +3°C | 5 kt 154° +3°C | 6 kt 166° +3°C |
| 1500 | **11 kt 316° +4°C** (inversion) | **7 kt 309° +3°C** (inversion) | **5 kt 289° +3°C** (inversion) | **4 kt 269° +2°C** (inversion) | **5 kt 258° +3°C** (inversion) | **5 kt 271° +3°C** (inversion) | 4 kt 249° +3°C |
| Surface 452' | 2 kt 191° G5 -3°C | 1 kt 207° G4 -3°C | 1 kt 198° G4 -5°C | 1 kt 196° G4 -4°C | 1 kt 204° G4 -4°C | 1 kt 220° G4 +0°C | 1 kt 221° G4 +4°C |
Flags: 04:00 12000 ft: speed; 05:00 12000 ft: shear,speed; 04:00 1500 ft: inversion; 05:00 1500 ft: inversion; 06:00 1500 ft: inversion; 07:00 1500 ft: inversion; 08:00 1500 ft: inversion; 09:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.44 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- WPC Day 1 national forecast chart: ok; details from map.php
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263600941 2400x2400 crop (910, 318, 1772, 866)
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 2 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-25T09:56Z)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 4 reports since midnight
- TAF KCAE/KAGS: ok
- KCAE webcam (EarthCam live stream): ok: 1920x1080, captured 04:52 EST [VM frame not used: VM frame stale (captured 23:05 EST, 11867 min old)]
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-26T08:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 378 MB, 5.6 s, cache hits 0)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-26T06:21:15+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-26 0930Z cycle
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261226_094209_V06 0.5deg, GLM 46 files, 0 flashes, 7.5s
- NBM NBH text (NOMADS): ok: 2026-12-26 08Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-11-23 15:50 EST (46863 min old)
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 5 hour bins from 6J0_wn_20261226_00Z_full.csv

```
TAF KCAE 260530Z 2606/2706 00000KT P6SM SKC 
  FM261500 VRB03KT P6SM FEW250
TAF KAGS 260530Z 2606/2706 00000KT P6SM SKC 
  FM261500 VRB03KT P6SM FEW250
```
