<h1 align="center">🚁 UAV Aerial Mapping</h1>
<p align="center"><strong>Drone Pilot · Indonesia · December 2022</strong><br>UAV · Aerial photography</p>

<p align="center"><a href="Methods.txt">📖 Method guide</a> · <a href="example.csv">📊 Practice data</a></p>

## My role

I planned flight paths and captured aerial photographs for a land-clearing base map. I checked image quality and coverage during acquisition. The imagery was later processed into a map for spatial planning.

## 📷 Field photos

[![Preparing the UAV and controller before flight](assets/flight-preparation.jpg)](assets/flight-preparation.jpg)

*Preparing the UAV and controller before flight.*

*Original field photographs, cropped or redacted for privacy. Location metadata removed.*

## Can a high image acceptance rate hide a gap?

> **Simulated example** · All values below are invented for practice. The project description above reflects my field experience.

| strip | captured | blurred only | exposure only | usable | usable percent | coverage review |
|---|---|---|---|---|---|---|
| A | 20 | 2 | 0 | 18 | 90 | complete |
| B | 20 | 0 | 1 | 19 | 95 | gap |
| C | 25 | 1 | 1 | 23 | 92 | complete |

Strip B has 19 usable frames out of 20, yet a gap remains. Strip A has fewer usable frames and complete coverage. The footprint review changes which strip needs follow-up.

## Try it yourself

Open [example.csv](example.csv) in a spreadsheet and follow [Methods.txt](Methods.txt) to reproduce the calculations. The guide explains which checks require additional field records.

## What to deliver

A strip-level quality register and a list of coverage gaps. The register does not measure the positional accuracy of a finished map.
