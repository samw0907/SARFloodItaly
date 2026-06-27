# Claude Code Handoff — SAR Flood Mapping
## Emilia-Romagna, Italy | May 2023
## Status: RTC processing running — pre-flight complete, all issues resolved

---

## Project Overview

Production-grade SAR flood extent mapping pipeline. Sentinel-1 GRD scenes
processed through pyroSAR/SNAP to gamma-naught RTC backscatter, change detection
between pre and post-flood scenes, flood classification, validated against
Copernicus EMS reference delineation.

Repo: github.com/samw0907/SARFloodItaly
Local: C:\Users\swill\dev\SARFloodItaly
Python 3.14, Windows. Run all scripts from project root.
Use `python -m pip install` not `pip install`.

This pipeline was developed and validated on the LA Wildfire SAR project
(F1 0.80 against CAL FIRE DINS) and adapted from SARFloodWroclaw. The
Wroclaw event (Storm Boris, Sep 2024) was investigated fully but the
September agricultural landscape made the flood signal indistinguishable
from seasonal change — see SARFloodWroclaw/CLAUDE_CODE_HANDOFF_FLOOD.md
for the full diagnostic. Emilia-Romagna was selected as the primary case
study because: flat Po plain produces clean specular open-water SAR signal,
May timing means less agricultural background change, and published papers
exist to benchmark against.

---

## Event Context

Catastrophic river flooding across Emilia-Romagna, northern Italy, May 2023.
Multiple rivers (Savio, Ronco, Montone, Rabbi, Lamone) overflowed their banks
after two successive storm systems — a smaller event on May 2-3 and the
catastrophic peak on May 16-18. The Romagna plain between the Apennines and
the Adriatic coast was the worst-affected area. Copernicus EMS was activated
multiple times (EMSR660, EMSR661, EMSR662, EMSR663).

Two Sentinel-1 scenes, descending orbit, VV+VH, EPSG:32632 UTM Zone 32N:
- Pre:  2023-05-05 (candidate — verify with check_scenes.py)
- Post: 2023-05-17 (candidate — day of flood peak, verify with check_scenes.py)

Note: Only Sentinel-1A was operational in May 2023 (S-1B was down since
Dec 2021 and only reactivated Dec 2023). This means a 12-day repeat cycle
rather than 6-day. Adjust dates by +/-1 day if check_scenes.py returns MISSING.

---

## Pipeline Status

```
[COMPLETE] Scene check      2023-05-05 pre, 2023-05-17 post confirmed on CDSE
[RUNNING]  Download         python scripts/run_processing.py (started 2026-06-27)
[RUNNING]  RTC Processing   pyroSAR/SNAP gamma-naught, 20m, EPSG:32632
[COMPLETE] JRC mask         jrc_water_italy.tif — tile 10E_40N (40-50N), confirmed
                            correct for Italy 44-45N
[COMPLETE] EMS reference    EMSR664 AOI01 — peak (1,153 polygons) + recession
                            (462 polygons). No maximumFloodExtentA for this
                            event — pipeline adapted to calibrate against peak.
[TODO]     Composites       Single-scene pre/post (fast, <1 min)
[TODO]     Change detection change_vv.tif, change_vh.tif, change_combined.tif
[TODO]     Validation       IoU against EMSR664 reference
[TODO]     Figures
[TODO]     S3 sync
[TODO]     CI/CD
[TODO]     Docker
[TODO]     README
```

---

## Pre-flight Checks — COMPLETED (2026-06-27)

All manual setup steps done and verified. Issues found and resolved below.

### Step 1 — config/.env — DONE

### Step 2 — Scene dates — DONE
2023-05-05 pre and 2023-05-17 post confirmed available on CDSE.

### Step 3 — EMS reference shapefiles — DONE
**Activation used: EMSR664** (not EMSR660 as originally templated — EMSR660
was a wildfire event in Sweden, not relevant to this project).

Files in data/external/:
- EMSR664_AOI01_DEL_PRODUCT_observedEventA_v1.shp  — 1,153 polygons, peak flood
- EMSR664_AOI01_DEL_MONIT01_observedEventA_v1.shp  — 462 polygons, recession

No maximumFloodExtentA product exists for EMSR664. Pipeline adapted:
validate.py now handles optional references gracefully — calibrates against
'peak' if 'maximum' is absent. See code notes below.

Coverage verified: lon 11.55-12.43, lat 44.11-44.59 — squarely in the
Romagna plain processing bbox.

### Step 4 — JRC water mask — DONE
Tile 10E_40N downloaded (covers 40-50°N — correct for Italy at 44-45°N).
Bounds confirmed via rasterio: left=10.0, bottom=40.0, right=20.0, top=50.0.

Note: download_jrc.py was briefly edited to reference tile 10E_50N (which
covers Poland/Germany, not Italy). This was caught in pre-flight — the
already-downloaded file had the correct 10E_40N data. Script URL has been
corrected to match the actual downloaded tile.

### Code fixes applied during pre-flight
1. change.py line 195: JRC path was hardcoded as `jrc_water_wroclaw.tif`
   (copied from Wroclaw project). Fixed — JRC path now read from
   config["paths"]["jrc_water"], consistent with validate.py.
2. change.py apply_flood_mask docstring: referenced "Storm Boris" and
   described the Wroclaw failure mode. Replaced with generic description.
3. validate.py: made all three EMSR reference products optional. Calibration
   target selected dynamically (maximum → peak → first available).
4. validate.py: removed duplicate __main__ block inherited from Wroclaw.
5. config: added paths.jrc_water key so JRC path is single-source-of-truth.

---

## Running the Pipeline

After all manual steps:

```bash
# 1. Download + RTC processing (~1-2 hours for 2 scenes)
python scripts/run_processing.py

# 2. Composites + change detection + validation (< 1 minute)
python -c "
from src.pipeline.composite import run_composites
from src.pipeline.change import run_change_detection
from src.pipeline.validate import run_validation

run_composites()
run_change_detection()
summary, _ = run_validation()

print(f'Threshold: {summary[\"calibrated_threshold_db\"]} dB')
for name, m in summary['metrics'].items():
    print(f'{name}: IoU={m[\"iou\"]}, F1={m[\"f1\"]}, Detected={m[\"detected_area_ha\"]} ha')
"
```

---

## Config (current state)

```yaml
study_area:
  name: "Emilia-Romagna Floods — May 2023"
  combined_bbox: [11.0, 43.8, 13.0, 45.0]
  processing_bbox: [11.5, 44.0, 12.8, 44.7]

scenes:
  pre:  ["2023-05-05"]   # confirmed on CDSE
  post: ["2023-05-17"]   # confirmed on CDSE
  orbit_direction: DESCENDING

processing:
  crs: 32632             # UTM Zone 32N (Italy — different from Wroclaw 32633)
  spacing: 20
  polarizations: [VV, VH]
  dem: SRTM 1Sec HGT

change_detection:
  threshold_db: 3.0      # baseline — calibrated to optimal during validation run

permanent_water:
  jrc_occurrence_threshold: 75

validation:
  emsr_peak:      data/external/EMSR664_AOI01_DEL_PRODUCT_observedEventA_v1.shp
  emsr_recession: data/external/EMSR664_AOI01_DEL_MONIT01_observedEventA_v1.shp
  # emsr_maximum not available for EMSR664 — pipeline calibrates against peak

aws:
  bucket: sam-sar-flooding
  prefix: emilia-romagna-flood-2023
  region: eu-north-1

paths:
  jrc_water: data/external/jrc_water_italy.tif   # tile 10E_40N, confirmed correct
```

---

## Key Files

```
config/pipeline_config.yaml     All parameters
scripts/check_scenes.py         Verify S-1A scene availability before download
scripts/download_jrc.py         Download JRC water mask (10E_40N tile)
scripts/run_processing.py       Download + RTC processing
src/pipeline/
  composite.py                  Build pre/post composites (single scene = fast)
  change.py                     Change detection and flood classification
  validate.py                   EMSR validation and threshold calibration
data/analysis/                  Populated after pipeline run
data/external/                  JRC tile + EMS shapefiles (manual download)
data/validation/
  validation_summary.json       IoU, precision, recall (populated after run)
```

---

## Expected Signal

Emilia-Romagna May 2023 flooding on the flat Romagna plain should produce:
- Clear negative VV change at inundated areas (open water specular reflection)
- Corresponding negative VH change
- Clean combined magnitude signal where flood replaced bare/low-veg soil
- May timing = post-winter-crop, pre-summer-crop = lower agricultural noise
  than September (Poland) or August events

Target IoU: 0.3-0.5 against EMSR maximum extent reference.
Published SAR studies on this event confirm Sentinel-1 detects it well.

---

## Why This Event Was Chosen

The previous case study (SARFloodWroclaw — Storm Boris, Sep 2024) was
investigated exhaustively and found to be unsuitable: September agricultural
VH backscatter change (harvest/tillage) was physically indistinguishable from
the flood signal in every tested SAR metric. IoU was 0.029 with no threshold
producing meaningful improvement. See SARFloodWroclaw/CLAUDE_CODE_HANDOFF_FLOOD.md
for the full diagnostic. The pipeline code was preserved and transplanted here.

Emilia-Romagna was selected for: flat plain terrain, May timing (lower agri
noise), strong published SAR signal, European NatCat relevance, and multiple
Copernicus EMS reference products for rigorous validation.

---

## Notes on Python Environment

- Python 3.14 on Windows
- GDAL installed via Gohlke wheel (not pip source)
- SNAP GPT on PATH
- pyroSAR 0.36.2
- All data in data/ directories (gitignored)
- GitHub secrets set: CDSE_USER, CDSE_PASSWORD, AWS_ACCESS_KEY_ID,
  AWS_SECRET_ACCESS_KEY, AWS_DEFAULT_REGION

---

## Related Projects

- LAwildfireSAR: same pipeline, F1 0.80 achieved. Reference for expected output quality.
- SARFloodWroclaw: Storm Boris Wroclaw flood — pipeline preserved, validation
  exhausted due to agricultural signal confusion. Full diagnostic documented.
