# Snack Attack Fighters (Android)

The game lives in `app/src/main/assets/index.html`. The rest is a small Android app
that shows it full screen, sideways. GitHub builds the APK for you every time you upload a change.

Keep this repository **private**: the game contains the kids' pictures.

## How to get the APK
1. On github.com, create a new **private** repository.
2. Upload every file and folder from this zip (keep the folders exactly as they are).
3. Open the **Actions** tab, click the latest "Build APK" run, wait for the green tick.
4. Under **Artifacts**, download `snack-attack-apk`. Unzip it to get `app-debug.apk`.
5. Copy the APK to the phone, open it, and allow "install unknown apps" when asked.

To change the game later, replace `app/src/main/assets/index.html` and GitHub builds a new APK.
