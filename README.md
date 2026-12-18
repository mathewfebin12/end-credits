# End Credits – housekeeping alert app (Android)

Load the TMS schedule (.xlsx or .csv). The app lists date, screen, movie and end-credit time
in Saudi Arabia time and alerts the phone:

- **Get ready** – 5 minutes before end credits (3, 5, 10 min or Off in settings)
- **End credits now** – loud alarm with a full-screen alert over the lock screen, at the exact time

Only shows still to come ring. **End duty · clear schedule** stops every alert.

## Get the APK with GitHub (nothing to install)

1. Sign in at github.com and click **New repository**. Give it a name such as `end-credits`, pick **Private**, then click **Create repository**.
2. On the new page, click **uploading an existing file**. Drag **everything inside this folder** onto the page, including the `.github` folder, then click **Commit changes**.
3. Open the **Actions** tab. A run called **Build APK** starts by itself. It takes about 5 minutes.
4. When it shows a green tick, open the run. Under **Artifacts**, download **EndCredits-APK**. It is a zip with `EndCredits.apk` inside.
5. Copy `EndCredits.apk` to the phone, open it and allow "Install unknown apps" when Android asks.

If the `.github` folder doesn't upload, create the file `.github/workflows/build-apk.yml` with
**Add file > Create new file** and paste in the contents from this folder.

## Or build it in Android Studio

Open this folder in Android Studio, wait for it to sync, then go to **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## First start on the phone

When asked, allow notifications. Tap **Allow** on any warning cards (alarms, full-screen alert, battery).
Then press **Test alerts** and lock the phone: you should hear the reminder, then the alarm 8 seconds later.

On Xiaomi, Oppo, Vivo, Huawei or Samsung phones, also set the app's battery setting to
**No restrictions** and allow **Autostart** if the phone has that option. These phones can stop alarms otherwise.

Every build is signed with the same key (`app/endcredits.jks`), so a new APK installs over the old one.
