# Video walkthroughs

| # | Methodology | Script | Target length | YouTube link |
|---|---|---|---|---|
| 1 | CRISP-DM — NYC taxi | [`01_crisp_dm_walkthrough.md`](01_crisp_dm_walkthrough.md) | 9–10 min | *add after upload* |
| 2 | SEMMA — student performance | [`02_semma_walkthrough.md`](02_semma_walkthrough.md) | 8–9 min | *add after upload* |
| 3 | KDD — online retail | [`03_kdd_walkthrough.md`](03_kdd_walkthrough.md) | 9–10 min | *add after upload* |

Each script lists what to show on screen, the timing, the narration, and a ready-to-paste YouTube description with chapter timestamps.

## One-time setup (run locally)

```bash
cd ~/path/to/data-mining-methodologies-ameya-mathew
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Regenerate every artifact so that what you show on screen matches the repository:

```bash
(cd crisp-dm-nyc-taxi/analysis && python data_understanding.py && python data_preparation.py && python modeling.py && python evaluation.py)
(cd semma-student-performance/analysis && python semma_sample.py && python semma_explore.py && python semma_modify.py && python semma_model.py && python semma_assess.py)
(cd kdd-online-retail/analysis && python kdd_selection.py && python kdd_preprocess.py && python kdd_transform.py && python kdd_mining.py && python kdd_interpret.py)
```

`requirements.txt` does not pin versions. Under a newer scikit-learn the boosting and random-forest metrics shift slightly (for example, June RMSLE 0.3526 instead of 0.3508). If you regenerate the artifacts, quote the numbers your screen shows, or say "about 0.35". To reproduce the committed numbers exactly, install the scikit-learn version you originally used (check with `pip show scikit-learn` in that environment) and pin it in `requirements.txt`.

The committed `model.joblib` may not load under a different scikit-learn version, so retrain it before the CRISP-DM demo:

```bash
cd crisp-dm-nyc-taxi/deployment
python train_model.py
uvicorn app:app --reload      # then open http://127.0.0.1:8000/docs
```

## Recording (macOS)

1. Press **Cmd + Shift + 5** → **Options** → set Microphone to your headset or built-in mic → choose **Record Entire Screen** (or a selected portion) → **Record**.
2. Before you start, set the browser zoom to 125% and the VS Code font size to 16 or larger, so that the code is readable at 1080p.
3. Record one take per section if that is easier. You can trim and join clips in QuickTime (**Edit → Add Clip to End**) or iMovie.
4. Stop recording from the menu-bar stop button. The file is saved to the Desktop.

## Uploading to YouTube

1. Go to studio.youtube.com → **Create → Upload videos** and choose the file.
2. Paste the title and description from the script. The `0:00` timestamps in the description become chapters automatically; adjust them to match your actual recording.
3. Set **Audience** to "No, it's not made for kids", then set **Visibility** to *Unlisted* (or *Public*) → **Save**.
4. Copy the link into the table above, into the matching Medium article, into the root `README.md`, and into `index.html`.
