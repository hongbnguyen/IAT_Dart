# IAT_Dart (PsychoPy)

A reproducible PsychoPy Builder experiment.

> **PsychoPy file:** `IAT_Dart.psyexp`

---

## Quickstart

### Option A — Conda (recommended)
```bash
conda env create -f environment.yml
conda activate psychopy-env
# Open PsychoPy GUI, then load `IAT_Dart.psyexp` and click 'Run'
```

### Option B — pip
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# Open PsychoPy GUI, then load `IAT_Dart.psyexp` and click 'Run'
```

---

## Repository Structure
```
IAT_Dart_repo/
├─ IAT_Dart.psyexp
├─ environment.yml
├─ requirements.txt
├─ LICENSE
├─ README.md
├─ CITATION.cff
├─ .gitignore
├─ .gitattributes
├─ code/
├─ stimuli/         # experiment images
├─ data/            # participant data (gitignored)
├─ assets/          # screenshots / demo gifs
└─ docs/
```

---

## Stimuli referenced

- `stimuli/sheep.png`
- `stimuli/dart.png`
- `stimuli/dart_arr_aligned.png`
- `stimuli/dart_arr_not_aligned.png`

---

## Good Practices
- Use **relative paths** for all stimuli (e.g., `stimuli/sheep.png`).
- Keep participant data out of git (covered by `.gitignore`).
- Track large binaries via **Git LFS** (see `.gitattributes`).
