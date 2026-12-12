This python based on https://github.com/viventriglia/PyTECGg

# GNSS TEC reduction: TEC, ROTI, dTEC and S4 from RINEX

Turns one day of GNSS RINEX data from one station into:

- calibrated **STEC / VTEC**
- **ROTI**
- **dTEC**: de-trended TEC, i.e. VTEC with its slow trend removed
- the amplitude scintillation index **S4**

The results are CSV files and a quick-look plot. The heavy numerical work (RINEX reading, orbits, TEC calibration) is done by [PyTECGg](https://pypi.org/project/pytecgg/).

| Quantity | What it tells us | Unit |
|---|---|---|
| **STEC**: slant total electron content | electrons in a 1 m² column along the satellite → receiver path | TECU (10¹⁶ el/m²) |
| **VTEC**: vertical TEC | STEC converted to vertical, so satellites can be compared | TECU |
| **ROTI**: rate of TEC index | fast TEC fluctuations → small-scale irregularities (e.g. plasma bubbles) | TECU/min |
| **dTEC**: de-trended TEC | VTEC minus its slow trend → waves such as TIDs | TECU |
| **S4**: amplitude scintillation index | flicker of the received signal power | – |

## Requirements

```bash
pip install pytecgg polars numpy matplotlib pymap3d
```

- Jupyter (VS Code, JupyterLab or Notebook).
- *Optional:* **CRX2RNX** (`crx2rnx.exe` in the repo root on Windows). It is only used if pytecgg cannot read a Hatanaka `.crx` file.
- ⏳ A 1 s daily file can take a few minutes and several GB of memory.

## Folder layout

```
<REPO>/
├── RINEX/                               input (searched recursively)
│   ├── CM0100THA_R_20253160000_01D_01S_MO.crx.gz    OBS, 1 s, mixed constellations
│   └── CM0100THA_R_20253160000_01D_MN.rnx.gz        NAV, mixed constellations
├── result/pytec_full/                   output (created)
└── crx2rnx.exe                          optional
```

Only **daily (`_01D_`) RINEX 3** files with **mixed observations (`_MO`)** are recognised. The NAV file must have the **same marker** as the OBS file. 
If several sampling rates exist for one day, the fastest is used, because S4 needs 1 s data.


On Windows, `crx2rnx.exe` placed in the repo root is also found.

## Quick start

1. Open the notebook and set the repo folder in **Step 0b** ✏️:
   ```python
   REPO = Path(r"D:/path/to/TEC")
   ```
   ⚠️ Do **not** write `Path = r"..."`. That overwrites `pathlib.Path`, and the next line fails with `'str' object has no attribute 'cwd'`.
   If you already did it, fix the line and **restart the kernel**.
3. Choose the data in `CFG` ✏️:
   ```python
   "station": ["CM01"],     # None = all stations found
   "year": 2025,            # e.g. "2025" or "2024-2025"
   "doy": "316",            # e.g. "316-320,330"
   ```
4. **Run all cells from the top** (Shift + Enter). Cells marked ✏️ are the ones you may edit.
5. Check the table printed by **Step 1**. `n_nav = 0` means there is no NAV file for that day, so it cannot be processed.

We add S4 calculation based on MATLAB from KMILT teams.

# 🤝 Contributing

* The Total Electron Content(TEC) calculation on MATLAB from RINEX 3.04
Calculate TEC based on dual-frequency receiver (GPS) 
* Original by **Napat Tongkasem, Somkit Sopan, Jirapoom Budtho, Nantavit Wongthodsarat**

KMILT laboratory website
- http://iono-gnss.kmitl.ac.th/

```text"
Advisor: Prof.Dr. Pornchai Supnithi
CSSRG Laboratory
School of Telecommunication Engineering
Faculty of Engineering
King Mongkut's Institute of Technology Ladkrabang
Bangkok, Thailand
```
## 📜 License

© 2026 CM01 | Aekawit (jumboaekawit@gmail.com) n Tatphicha (ptatphicha@gmail.com)
