# 6J0 Aviation Weather
*Experimental - Verify official sources*
Base time 04:00 EST Sat Jan 2.
Generated 04:52 EST. Winds kt, directions TRUE (magnetic = true + 7°). Sunset 17:26.

## Now
- **Wind (est.)** WSW 250° at **2 kt**, gust/peak est. **6 kt** — speed = mean of KCAE/KCUB/KAIK/KAGS obs (estimate); direction = 1-station METAR vector average (KCAE/KCUB calm, variable or stale).
- RC Winds Lexington County Airport: **unavailable this run**.
- Feels-like next 6 h: 06:00 36, 07:00 37, 08:00 38, 09:00 43 °F (wind chill)
- Rwy 18: headwind 0, crosswind 2 R · Rwy 36: headwind -0, crosswind 2 L (sustained).
- Temp/dew **37/34 °F** (KCAE/KCUB obs; 6J0 sensor broken) · Altimeter 30.12 · **DA -1040 ft** · KCAE sky SCT070 OVC090

## Next 6 h

| Time | Wind | Gust | Rwy 18 HW / XW | Temp/Dew °F | DA ft | Mix ft AGL | Sky % | Ceiling | Decay chk |
|---|---|---|---|---|---|---|---|---|---|
| 04:00 (obs/est) | 250° 2 | 6 | 0 / 2 R (g 6 R) | 37/34 | -1040 | 420 | 21 | 9,000 ft |  |
| 05:00 | 241° 2 | 7 | 1 / 2 R (g 7 R) | 37/31 | -1080 | 420 | 39 | none |  |
| 06:00 | 242° 3 | 8 | 1 / 3 R (g 7 R) | 36/31 | -1150 | 400 | 50 | none |  |
| 07:00 | 242° 3 | 8 | 1 / 3 R (g 7 R) | 35/31 | -1220 | 380 | 70 | 10,000 ft |  |
| 08:00 | 245° 3 | 8 | 1 / 3 R (g 8 R) | 37/32 | -1080 | 410 | 64 | 10,000 ft |  |
| 09:00 | 257° 4 | 9 | 0 / 4 R (g 9 R) | 42/36 | -720 | 460 | 56 | 7,000 ft |  |
| 10:00 | 261° 5 | 9 | 0 / 5 R (g 9 R) | 48/38 | -300 | 780 | 61 | 6,000 ft |  |

**Outlook:** wind WSW–W 2–5 kt, peak gust ~9 kt around 10:00. Max 18 crosswind 5 kt sustained / 9 kt gust. DA up to -300 ft.

## Winds aloft (ft MSL) — speed kt, true dir, temp °C; **bold** = flagged
| ft MSL | 04:00 | 05:00 | 06:00 | 07:00 | 08:00 | 09:00 | 10:00 |
|---|---|---|---|---|---|---|---|
| 12000 | 28 kt 309° -4°C | 30 kt 307° -4°C | 34 kt 304° -4°C | **35 kt 305° -4°C** (speed) | **35 kt 304° -4°C** (speed) | 34 kt 306° -4°C | 32 kt 306° -4°C |
| 10500 | 25 kt 303° -2°C | 28 kt 303° -2°C | 31 kt 303° -2°C | 33 kt 304° -2°C | 33 kt 303° -3°C | 32 kt 305° -3°C | 29 kt 305° -3°C |
| 9000 | 22 kt 301° -1°C | 25 kt 301° -1°C | 27 kt 302° -1°C | 27 kt 303° -1°C | 29 kt 301° -1°C | 29 kt 302° -1°C | 26 kt 305° -1°C |
| 7500 | 20 kt 305° +1°C | 22 kt 301° +1°C | 23 kt 299° +1°C | 22 kt 300° +1°C | 24 kt 298° +1°C | 26 kt 298° +1°C | 24 kt 302° +1°C |
| 6000 | 18 kt 313° +4°C | 18 kt 304° +4°C | 19 kt 295° +4°C | 19 kt 298° +4°C | 20 kt 296° +4°C | 22 kt 295° +4°C | 23 kt 300° +4°C |
| 4500 | 19 kt 313° +7°C | 17 kt 308° +7°C | 18 kt 298° +7°C | 21 kt 300° +7°C | 21 kt 298° +7°C | 21 kt 298° +8°C | 23 kt 300° +7°C |
| 3000 | 24 kt 303° +10°C | 23 kt 305° +10°C | 22 kt 303° +10°C | 26 kt 303° +10°C | 25 kt 299° +10°C | 24 kt 298° +10°C | 27 kt 295° +10°C |
| 1500 | **18 kt 270° +10°C** (inversion) | **19 kt 276° +11°C** (inversion) | **22 kt 291° +12°C** (inversion,shear) | **23 kt 293° +12°C** (inversion,shear) | **25 kt 287° +13°C** (inversion,shear) | **24 kt 281° +13°C** (inversion,shear) | **24 kt 279° +12°C** (inversion) |
| Surface 452' | 2 kt 250° G6 +3°C | 2 kt 241° G7 +3°C | 3 kt 242° G8 +2°C | 3 kt 242° G8 +2°C | 3 kt 245° G8 +3°C | 4 kt 257° G9 +6°C | 5 kt 261° G9 +9°C |
Flags: 07:00 12000 ft: speed; 08:00 12000 ft: speed; 04:00 1500 ft: inversion; 05:00 1500 ft: inversion; 06:00 1500 ft: inversion,shear; 07:00 1500 ft: inversion,shear; 08:00 1500 ft: inversion,shear; 09:00 1500 ft: inversion,shear; 10:00 1500 ft: inversion
Method: noaa_hrrr pressure-level profile at 6J0 (NOAA HRRR GRIB2 direct from NOAA, bilinear to 6J0), u/v/T linearly interpolated in height (geopotential, MSL); model only (CAE FB winds aloft retired 2026-11-03). Flags: arrow yellow ≥25 kt, red ≥35 kt; shear = vector difference ≥20 kt vs the level below, ≥35 kt vs the surface, or direction change ≥60° with both ≥10 kt; inversion = ≥2 °C warmer than the level/surface below; anomaly = layer lapse >3.5 °C/1000 ft between aloft levels or ≥20 °C from ISA.

## Method & sources
- Wind = ½ NWS gridpoint (6J0) + ½ mean of NBM/LAMP sustained wind at KCAE, KCUB, KAIK, KAGS. Gust = mean of NWS grid gust, the 4-station gust fit, and (17:00–21:00) 4.7+0.61·KCAE; ≥ wind+3. Decay column = sunset wind-decay model (sanity check only, ⚠ = differs >3 kt).
- Components (table and 6J0 Runway winds panel): true runway headings 171°/351° with true winds (≡ 178°/358° magnetic). XW R/L = wind from the right/left of the landing aircraft. DA uses forecast T/Td and current KCAE/KCUB altimeter 30.12 held constant (moist-air density: station pressure from the altimeter, Buck vapour pressure from Td; winds-aloft cells use the model level pressure and T/Td; surface cell = this DA).
- WPC Day 1 national forecast chart: ok; details from map.php
- FAA SEAMS stadium TFRs (NOTAM 0/0367): ok: 1 events within 90 nm; venues: FAA AIS Stadiums (live)
- GOES-19 GLM FED+GeoColor (STAR CDN): ok: 20270020941 2400x2400 crop (910, 318, 1772, 866)
- METAR (aviationweather.gov): ok: KAGS, KAIK, KCAE, KCUB
- KCAE webcam (EarthCam live stream): ok: 1920x1080, captured 04:52 EST [VM frame not used: VM frame stale (captured 23:05 EST, 21947 min old)]
- KCAE METAR today (hi/lo so far): ok: 4 reports since midnight
- TAF KCAE/KAGS: ok
- TAF KCAE cloud layers (json): ok
- NOAA HRRR pressure levels: ok: model noaa_hrrr cycle 2027-01-02T08:00Z f00-f09 (noaa-hrrr-bdp-pds.s3.amazonaws.com; 379 MB, 5.6 s, cache hits 0)
- NWS gridpoint raw: ok: https://api.weather.gov/gridpoints/CAE/58,51 (updated 2027-01-02T08:21:12+00:00)
- GFS LAMP (NOMADS lavtxt): ok: 2027-01-02 0930Z cycle
- NBM NBH text (NOMADS): ok: 2027-01-02 08Z cycle
- RC Winds Lexington County Airport 5-min: FAILED: stale: latest row 2026-11-23 15:50 EST (56943 min old)
- KCAE NEXRAD L2 + GLM (radar_panel.py): KCAE KCAE20270102_094405_V06 0.5deg, GLM 46 files, 0 flashes, 8.1s
- AWC G-AIRMET Tango LLWS/TURB-LO: ok
- WeatherNext 3 PoP (6J0, derived from 1 h precip percentiles): ok: 5 hour bins from 6J0_wn_20270101_00Z_full.csv, 6J0_wn_20270102_00Z_full.csv

```
TAF KAGS 020911Z 0209/0306 00000KT P6SM BKN080 
  TEMPO 0210/0213 4SM BR FEW025 
  FM021600 30004KT P6SM BKN050 
  FM022300 00000KT P6SM SCT080 SCT250
TAF KCAE 020912Z 0209/0306 00000KT P6SM SCT060 BKN080 
  TEMPO 0209/0213 6SM BR FEW025 
  FM021600 33006KT P6SM SCT080 SCT250 
  FM022300 VRB03KT P6SM SCT080 SCT250
```
