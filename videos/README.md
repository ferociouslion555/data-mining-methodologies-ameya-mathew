# Video walkthroughs

The brief asks for a detailed code and artifact walkthrough video for each project: three videos in total.

| # | Methodology | Script | Target length | YouTube link |
|---|---|---|---|---|
| 1 | CRISP-DM — NYC taxi | [`01_crisp_dm_walkthrough.md`](01_crisp_dm_walkthrough.md) | 10–11 min | [Watch on YouTube](https://www.youtube.com/watch?v=P8jLDNBdcq8) |
| 2 | SEMMA — student performance | [`02_semma_walkthrough.md`](02_semma_walkthrough.md) | 9–10 min | [Watch on YouTube](https://www.youtube.com/watch?v=i13D2LYZAeI) |
| 3 | KDD — online retail | [`03_kdd_walkthrough.md`](03_kdd_walkthrough.md) | 10 min | [Watch on YouTube](https://www.youtube.com/watch?v=qcxt4CgJ60o) |

Each script gives timings, what to show on screen, narration, and a ready-to-paste YouTube description with chapter timestamps. The main screen for each video is the project's Colab notebook, so **nothing needs to run locally** except the optional live API demo in video 1.

## Before each recording

1. Open the project's Colab badge in the repository README and choose **Runtime → Run all**. Wait for it to finish (CRISP-DM about 2 min, SEMMA under 1 min, KDD about 3 min).
2. Set the browser zoom to 125% so that tables and code are readable at 1080p.
3. Keep a second tab open on the project's GitHub folder, for the intro and the critique log.

## Optional: live API demo for video 1 (Windows PowerShell)

```powershell
cd "C:\SJSU courses\1st sem\Data mining\data-mining-methodologies-ameya-mathew"
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cd crisp-dm-nyc-taxi\deployment
python train_model.py
uvicorn app:app --reload
```

Then open `http://127.0.0.1:8000/docs` in a browser. Stop the server with Ctrl + C.

## Recording on Windows

- **Snipping Tool:** press Win + Shift + S, switch to the video (record) option, select the screen area, and click Start. Turn on the microphone in the toolbar first.
- **OBS Studio** (free): add a *Display Capture* source and your microphone, then click Start Recording.
- Don't use Xbox Game Bar (Win + Alt + R): it records only one app window, and you will be switching between the browser tabs.
- To trim and join clips, use Clipchamp (included with Windows 11).

## Uploading to YouTube

1. Go to studio.youtube.com → **Create → Upload videos**.
2. Paste the title and description from the script. The `0:00` timestamps become chapters automatically; adjust them to match your recording.
3. Set **Audience** to "No, it's not made for kids" and **Visibility** to *Unlisted* or *Public* → **Save**.
4. Paste the link into the table above, into the matching Medium article, into the root `README.md`, and into `index.html` (search for `YOUTUBE_`).
