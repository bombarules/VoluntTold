# VoluntTold

* `web/`  : the VoluntTold app (a website that also installs on a phone from the browser).
* `app/` + Gradle files : the Android app. It packages the `web/` folder inside the app and shows it
  full screen with no browser bar, no web header, and it works offline.
* `.github/workflows/main.yml`  : builds the Android APK (download it from Actions > Artifacts).
* `.github/workflows/pages.yml` : publishes the website at https://bombarules.github.io/FieldReport/

Reports and photos are stored on the device. Use Export on the Reports screen to save a CSV.
