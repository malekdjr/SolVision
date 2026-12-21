# SolVision · Every sheet, seen.

**AI inline inspection of the tissue paper web, before winding.**
🥈 **2nd place, Défi des Grandes Écoles (DGE) 2026**, FADERCO "Smart Quality Control" challenge, organised by CAP.

Team SolVision, ENSNN (École Nationale Supérieure de Nanoscience et Nanotechnology):
Nour Doha Belahreche · Chakib Abderraouf Boukoucha · Abdelaziz Chougui · Abdelmalek Djaaraoui · Imad Eddine Drias

---

## The problem

On a tissue converting line the paper runs at 500 m/min. A hole, a tear or a fold is born before winding, then disappears inside 25 metres of paper. When it is found later, a whole batch of rolls is thrown away, because nobody knows which roll is bad.

## The solution

SolVision is an AI quality inspector built into the line:

| Step | What happens |
|---|---|
| **See** | A 4K line-scan camera and two lights (low-angle above, backlight below) read 100 % of the web on the free span, before winding |
| **Decide** | An AI detector (YOLO11n) finds, locates and types each defect in under 50 ms per image tile; an anomaly model trained only on good paper is the backup check |
| **Act** | The encoder tracks the defect into the log; after the log saw an STM32 fires an air nozzle on that lane only: one roll out, the other 23 go to packing |
| **Learn** | Every flagged image is stored with its log, lane and the operator's answer; the model is retrained on the factory's own defects |

## Results (prototype, batch test of 1,200 photos)

| KPI from the brief | Industrial target | Prototype, measured |
|---|---|---|
| Accuracy | reported with precision and F1 | **94.1 %** (precision 97.2 %, F1 0.951) |
| Recall (defects caught) | ≥ 97 % of defective rolls | **93.1 %** (691 / 742) |
| False rejects | ≤ 0.5 % of good logs | **4.37 %** per photo (20 / 458) |
| Latency | ≤ 50 ms per tile | **44 ms** p95, 34 ms mean, standard PC CPU |

On the 10 real photos kept apart (never used for training or tuning): **10 / 10 correct**, and 80 / 80 rotated or flipped.
On the GPU in our bill of materials, YOLO11n runs at about 1.5 ms per image (Ultralytics' published T4 / TensorRT reference, not measured by us).

## Business case (per line, at the target spec)

CAPEX **2.86 M DA** · net savings **3.41 M DA / year** · payback **10.0 months** · NPV (5 years, 10 %) **10.1 M DA**.
At the prototype's 4.37 % false rejects the payback would be 59 months, which is why ejection is only switched on after the pilot's Gate A. All inputs come from public data and our assumptions, and can be changed in `roi_model.xlsx` or in the platform's finance view.

## What is in this repository

| Folder | Content |
|---|---|
| `1_Source_Code/AI_Model_and_Dashboard` | Training, inference, evaluation, tuning and the live dashboard (Flask + web page) |
| `1_Source_Code/Data_Simulation` | Our data simulator: 3,000 labelled images from 40 real, hand-labelled photos |
| `1_Source_Code/ROI_Model` | `roi_model.xlsx` and `roi_calc.py`, the same model in Python |
| `1_Source_Code/Web_Platform` | Source of the 3-role platform: technician, finance, floor screen |
| `2_Try_SolVision` | Try it: the platform (no install) and the live AI station (Python) |
| `3_AI_Model_v2` | Trained model v2: detector, anomaly model, fast engine (OpenVINO / ONNX), thresholds, evaluation. See `MODEL_CARD.md` |
| `4_Dataset_v2` | Dataset description, statistics and the exact train / val / test split. The 161 MB image archive is attached to the **Releases** page (over GitHub's file limit) |
| `5_Documents` | Cahier des charges (EN and FR), technical report, v2 test report, visual identity |

## Try it

**No install:** open `2_Try_SolVision/1_Web_Platform_no_install/SolVision_Platform.html` in Chrome or Edge.

**Live AI station (Windows, Python 3.11):**
1. Double-click `2_Try_SolVision/2_Live_AI_Station/INSTALL.bat` (first time only, needs internet).
2. Double-click `START_DASHBOARD.bat`, then open http://localhost:8000.
3. Drag a photo from `Try_these_photos` onto the "Test one photo" box, or use a camera: `python sv_app.py --source 0`.

## Licences

The detector is built on [Ultralytics YOLO11](https://github.com/ultralytics/ultralytics) (AGPL-3.0). The training images are the team's own photos. Code and dataset © Team SolVision.

Thanks to CAP, FADERCO, WellTech Center, the jury and coaches, our sponsors BNA, CAAR, Air Algérie and K Prestige, and ENSNN.
