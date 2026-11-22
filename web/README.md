# Rep Coach – website version

A website version of the Rep Coach iPhone app, for an **ESP32-C3 + MPU6050 wrist sensor**
instead of an Apple Watch. It is one self-contained page (`index.html`: no frameworks, no
external files, works offline).

| Tab | What it shows |
|---|---|
| **Today** | Start workout / "Workout in progress" banner, last-7-days stats, reps per day, last workout with its form score, sensor status |
| **History** | Workouts → sets → per set: exercise (tap to correct), reps and weight, coaching feedback, range of motion / tempo / lifting-speed charts per rep |
| **Exercises** | Bicep curl, lateral raise and shoulder press with an animated figure, form cue, how the sensor tracks it and your history |
| **Settings** | Sensor diagnostics (model, test accuracy, sample rate, inference time, free RAM), voice count, vibration, kg/lb, demo data, export, delete |

The **live workout** screen shows a side view of the arm moving, the rep count, a cue after
every rep, the top 3 exercise guesses (tap to lock one), a rest timer and End set / Discard /
End workout. When a set ends, a **Set done** sheet lets you confirm the exercise, fix the rep
count and add the weight. The feedback and form score are a JavaScript port of
`Shared/Processing/FeedbackEngine.swift`.

## Where the data comes from

The ESP32 does all the sensing. It recognises the exercise with an on-device model and counts
reps, detects sets and measures every rep. The page only displays the results and keeps the
workout history in the phone's browser (`localStorage`). There is no account and no server.

The ESP32 serves this same file as `dashboard.html` from its own Wi-Fi network:

1. Join the Wi-Fi **ExerciseAI** (password set in the ESP32's `config.py`).
2. Open **http://192.168.4.1**.

It reads `/data` (live state, about 2–3 times a second), `/sets?after=N` (finished sets) and
`/cmd?op=end_set|discard` (the End set and Discard buttons).

## Hosted copy (Netlify)

A copy served over **https** (Netlify, or any other host) cannot read the sensor: browsers
block an https page from talking to the plain-http device at 192.168.4.1. The hosted copy
detects this and does not try. It offers **Try the live demo**, which runs a pretend sensor,
and still keeps a history on the phone. Use it to show the app; use http://192.168.4.1 on the
ESP32's Wi-Fi for real tracking.

### Deploy on Netlify

`netlify.toml` (repository root) publishes this folder, with no build step.

1. In Netlify: **Add new project → Import an existing project → GitHub**, and allow
   access to `firas256/Excercise-tracker`.
2. **Branch to deploy:** the branch that contains this folder.
3. Leave the build command empty. The publish directory (`web`) is read from `netlify.toml`.
4. Click **Deploy**. Every push that changes `web/` redeploys automatically; app-only
   commits are skipped.

## Try it locally

Open `index.html` in any browser and tap **Try the live demo**, or **Load demo workout**
on the Today tab.
