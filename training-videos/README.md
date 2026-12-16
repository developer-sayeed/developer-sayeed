# Housekeeping Training Videos

Daily presentation videos for Abu Sayeed Riday's housekeeping team training,
hosted free on GitHub (no extra hosting). Each video is stored as base64 text
(`YYYY-MM-DD.mp4.b64`) because GitHub snapshot pushes only accept UTF-8 text —
the same method as the HK Inventory Android app update APK.

`videos.json` is the manifest: date, topic, file, size, sha256 for every
video. The HK Inventory website (Staff Training detail) and the Android app
(Training detail) read this manifest and show the player directly under the
topic heading. The app downloads a video once into the phone, then it plays
offline. Adding a new daily video needs no website or app update.

Daily upload (one step):

```bash
python3 ~/workspace/training-videos-release/upload-training-video.py \
  YYYY-MM-DD "Topic Title" ~/workspace/goals/housekeeping-team-micro-training/files/YYYY-MM-DD-presentation-video.mp4
# then run the github push-files command it prints (one Allow approval)
```

Limits: one file max 100 MB on GitHub; each training video is about
1.3–2.2 MB, so hundreds of daily videos fit easily.
