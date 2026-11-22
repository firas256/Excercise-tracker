# Rep Coach – website version

A website version of the Rep Coach iPhone app, for an **ESP32-C3 + MPU6050 wrist sensor**
instead of an Apple Watch. It is one self-contained page (`index.html`: no frameworks, no
external files).

| Tab | What it shows |
|---|---|
| **Today** | Connect sensor / Start workout / "Workout in progress" banner, last-7-days stats, reps per day, last workout with its form score, sensor status |
| **History** | Workouts → sets → per set: exercise (tap to correct), reps and weight, coaching feedback, range of motion / tempo / lifting-speed charts per rep |
| **Exercises** | Bicep curl, lateral raise and shoulder press with an animated figure, form cue, how the sensor tracks it and your history |
| **Settings** | Sensor diagnostics (model, test accuracy, sample rate, inference time, free RAM), Bluetooth connect / disconnect, voice count, vibration, kg/lb, demo data, export, delete |

The **live workout** screen shows a side view of the arm moving, the rep count, a cue after
every rep, the top 3 exercise guesses (tap to lock one), a rest timer and End set / Discard /
End workout. When a set ends, a **Set done** sheet lets you confirm the exercise, fix the rep
count and add the weight. The feedback and form score are a JavaScript port of
`Shared/Processing/FeedbackEngine.swift`.

## Where the data comes from

The ESP32 does all the sensing. It recognises the exercise with an on-device model and counts
reps, detects sets and measures every rep. The page only displays the results and keeps the
workout history in the browser (`localStorage`). There is no account and no server.

There are two ways to connect, and the ESP32 runs both at once:

| | **Bluetooth** – this hosted website | **Wi-Fi** – the page served by the ESP32 |
|---|---|---|
| How | Open the site, tap **Connect sensor**, pick **ExerciseAI** | Join the Wi-Fi **ExerciseAI**, open **http://192.168.4.1** |
| Browsers | Chrome on Android, Windows, macOS, ChromeOS; on iPhone the free **Bluefy** app (Safari and Firefox have no Web Bluetooth) | Any browser, including iPhone Safari |
| Needs | An https page (Netlify provides it) | Nothing – fully offline |

Web Bluetooth only works on secure (https) pages, which is why this copy is hosted. The
plain-http Wi-Fi page can't use Bluetooth, and an https page can't read the http device, so
each copy uses the link that works for it.

### Bluetooth protocol (for the ESP32 firmware, `blelink.py`)

- Service `8f1d0001-5a3b-4c2a-9e6f-2b7c1a0e5d10`
  - `…0002`: notify, binary packets of at most 20 bytes:
    - `L`: live state (5 per second)
    - `R`: new rep
    - `F`: rep's final timing
    - `D`: dropped rep
    - `E`: finished set
    - `X`: set not kept
    - `S`: timing and memory stats
  - `…0003`: read, JSON info (classes, model, test accuracy, boot id)
  - `…0004`: write, `E` = end set, `D` = discard set
- The Wi-Fi page uses `/data`, `/sets?after=N` and `/cmd?op=end_set|discard` instead.

## Deploy on Netlify

Live at **https://rep-coach-esp32.netlify.app**, auto-deployed from the `web-version` branch.

`web/netlify.toml` publishes this folder, with no build step. To set it up again on another
Netlify project:

1. In Netlify: **Add new project → Import an existing project → GitHub**, pick
   `firas256/Excercise-tracker`.
2. **Branch to deploy:** the branch with this folder.
3. **Base directory:** `web`. This matters: without it, Netlify tries to build the Swift
   package at the repository root and fails.
4. Leave the build command empty, then click **Deploy**.

Every push that changes `web/` redeploys automatically; app-only commits are skipped.

## Try it without the sensor

Open the site (or `index.html` locally) and tap **Try the live demo**, or **Load demo
workout** on the Today tab.
