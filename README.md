# Kiosk Launcher

A Device Owner + Lock Task Mode Android kiosk launcher. Admin picks which
apps are allowed (PIN-gated), everything else is locked out.

## Get an installable APK — no PC, no Android Studio needed

1. Create a **new, public or private GitHub repo** (e.g. `kiosk-launcher`).
2. Upload this entire project folder into it (drag-and-drop on github.com
   works fine, or `git push` if you have git).
3. Go to the repo's **Actions** tab. A workflow called
   **"Build Kiosk Launcher APK"** will run automatically on push
   (or click **Run workflow** to trigger it manually).
4. When it finishes (green check, ~2 minutes), open that run and download
   the **`kiosk-launcher-debug-apk`** artifact — it's a zip containing
   `app-debug.apk`.
5. Transfer `app-debug.apk` to your phone (email it to yourself, Google
   Drive, USB — any method) and tap it to install.
   - You'll need **"Install unknown apps"** permission enabled for
     whatever app you use to open the file (Settings will prompt you the
     first time).

That's it — this produces a real, signed (debug-signed) installable APK.

## First run on the phone

1. Install and open the app. It will appear as a normal app first —
   full lockdown only activates once it's made **Device Owner** (step 3).
2. Tap the **top-right corner 5 times** within 3 seconds to open the
   hidden admin screen.
3. Set an admin PIN, then check the apps you want allowed. Tap **Save**.
4. The kiosk grid now shows only your chosen apps.

## Enabling true lockdown (Device Owner)

Without Device Owner status, this app behaves like a normal launcher
(user can still swap launchers via Settings). To get real, unremovable
kiosk lockdown:

1. The device must have **no Google/user accounts** added (factory reset
   or a fresh work profile-free device), since Android won't grant
   Device Owner otherwise.
2. Enable **Developer Options → USB debugging** on the phone.
3. Connect the phone to a computer with `adb` installed (Android
   platform-tools; free download, no Android Studio required), and run:
   ```
   adb shell dpm set-device-owner com.kiosklauncher.app/.KioskAdminReceiver
   ```
4. Relaunch the app. It will now call `startLockTask()` automatically,
   block the back/home/recents gestures, and survive reboots via
   `BootReceiver`.
5. To ever fully exit kiosk mode: 5-tap the corner → enter PIN →
   **Exit Kiosk**.

## Project structure

- `LauncherActivity` — the locked kiosk home screen (grid of allowed apps)
- `AdminActivity` — PIN-gated settings: choose allowed apps, change PIN, exit
- `KioskAdminReceiver` — DeviceAdminReceiver required for Device Owner
- `BootReceiver` — re-applies the lock task allowlist and relaunches on boot
- `data/PrefsManager` — stores allowed packages + salted/hashed PIN
- `data/AppInfo` — shared display model
- `adapter/AppListAdapter` — one adapter, reused by both the launcher grid
  (tap-to-launch) and the admin checklist (tap-to-toggle); exposes
  `getItems()` / `getCheckedPackages()` directly, no reflection.

## Notes / limitations

- Debug builds are signed with the default debug key — fine for personal/
  pilot use. For production fleet deployment, add a release signing config
  and distribute via your MDM or a proper release pipeline.
- `QUERY_ALL_PACKAGES` is deliberately avoided — the admin app list uses a
  `<queries>` filter for `LAUNCHER` category apps only, which is
  Play-Store-policy-safe.
