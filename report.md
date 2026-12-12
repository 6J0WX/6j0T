# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 07:00 EST Sat Dec 12.
Generated 07:05 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:15.

## Now
- **Wind (est.)** — — at **0 kt**, gust/peak est. **5 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = none.
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: 08:00 31, 09:00 39, 10:00 44 °F (wind chill)
- Temp/dew **31/29 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.30 · **DA -1710 ft** · KCAE sky CLR

## Next 6 h

| Time | Wind | Gust | Rwy 18 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 07:00 (obs/est) | — 0 | 5 | — / — (g —) | 31/29 | -1710 | 390 | 1 | none |  |
| 08:00 | 89° 3 | 6 | 0 / 3 L (g 6 L) | 36/30 | -1350 | 410 | 0 | none |  |
| 09:00 | 102° 3 | 7 | 1 / 3 L (g 7 L) | 42/32 | -930 | 700 | 0 | none |  |
| 10:00 | 113° 4 | 8 | 2 / 4 L (g 7 L) | 47/34 | -590 | 1230 | 4 | none |  |
| 11:00 | 118° 5 | 9 | 3 / 4 L (g 7 L) | 51/34 | -320 | 1670 | 12 | none |  |
| 12:00 | 137° 5 | 9 | 4 / 3 L (g 5 L) | 55/33 | -50 | 2370 | 28 | none |  |
| 13:00 | 147° 5 | 10 | 5 / 2 L (g 4 L) | 56/33 | 10 | 3010 | 43 | none |  |

**Outlook:** wind E–SSE 3–5 kt, peak gust ~10 kt around 13:00. Max 18 crosswind 4 kt sustained / 7 kt gust. DA up to 10 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 07:00 | 08:00 | 09:00 | 10:00 | 11:00 | 12:00 | 13:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 25 kt 279° -2°C | 24 kt 274° -1°C | 22 kt 263° -1°C | 23 kt 255° -1°C | 24 kt 248° -1°C | 26 kt 247° -2°C | 27 kt 246° -2°C |
| 10500 | 19 kt 280° -0°C | 17 kt 274° +0°C | 16 kt 263° +0°C | 17 kt 254° +0°C | 18 kt 247° +1°C | 20 kt 243° +0°C | 21 kt 242° -0°C |
| 9000 | 14 kt 283° +2°C | 12 kt 279° +2°C | 11 kt 267° +2°C | 11 kt 254° +2°C | 12 kt 243° +2°C | 14 kt 236° +2°C | 16 kt 235° +2°C |
| 7500 | 11 kt 283° +4°C | 9 kt 280° +3°C | 8 kt 272° +3°C | 6 kt 262° +3°C | 6 kt 243° +3°C | 8 kt 225° +4°C | 11 kt 222° +3°C |
| 6000 | 7 kt 277° +5°C | 6 kt 267° +5°C | 6 kt 259° +5°C | 5 kt 253° +4°C | 3 kt 233° +5°C | 5 kt 204° +5°C | 8 kt 205° +5°C |
| 4500 | 3 kt 228° +6°C | 5 kt 215° +6°C | 8 kt 219° +6°C | 7 kt 207° +6°C | 7 kt 195° +6°C | 8 kt 182° +6°C | 9 kt 187° +6°C |
| 3000 | 5 kt 146° +7°C | 6 kt 168° +7°C | 9 kt 181° +7°C | 10 kt 174° +7°C | 11 kt 166° +7°C | 12 kt 157° +7°C | 11 kt 162° +7°C |
| 1500 | **13 kt 087° +8°C** (inversion) | **13 kt 100° +8°C** (inversion) | **13 kt 116° +8°C** (inversion) | 13 kt 118° +8°C | 11 kt 121° +7°C | 9 kt 120° +8°C | 7 kt 130° +9°C |
| Surface 452' | 0 kt nan° G5 -1°C | 3 kt 089° G6 +2°C | 3 kt 102° G7 +6°C | 4 kt 113° G8 +8°C | 5 kt 118° G9 +11°C | 5 kt 137° G9 +13°C | 5 kt 147° G10 +13°C |
Flags: 07:00 1500 ft: inversion; 08:00 1500 ft: inversion; 09:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.30 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- KCAE webcam (EarthCam live stream): ok (VM): 1920x1080, captured 07:04 EST
- WPC Day 1 national forecast chart: ok; details from map.php
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20263461151 2400x2400 crop (910, 318, 1772, 866)
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 4 events within 90 nm; venues: FAA AIS Stadiums (live, cached 2026-12-12T04:05Z)
- METAR (aviationweather.gov): ok: KAGS, KCAE, KCUB
- KCAE METAR today (hi/lo so far): ok: 7 reports since midnight
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2026-12-12T10:00Z f01-f10 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 373 MB, 15.6 s, cache hits 0)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2026-12-12T06:30:56+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2026-12-12 1130Z cycle
- NBM NBH text (NOMADS): ok: 2026-12-12 11Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-11-23 15:50 EST (26835 min old)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20261212_115227_V06 0.5deg, GLM 46 files, 0 flashes, 61.7s
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 8 hour bins from 6J0_wn_20261211_00Z_full.csv, 6J0_wn_20261211_12Z_full.csv, 6J0_wn_20261212_00Z_full.csv

```
TAF KAGS 120520Z 1206/1306 00000KT P6SM SKC 
  FM121600 16005KT P6SM SCT120
TAF KCAE 120520Z 1206/1306 VRB03KT P6SM SKC 
  FM121600 16005KT P6SM SCT120
```
