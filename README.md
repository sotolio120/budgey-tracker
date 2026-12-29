# Budgey Tracker — Android APK (via GitHub Actions)

Simple, offline-first personal budget tracker with an in-built calculator, 3 clean tabs (**Home, History, Settings**), privacy hide toggle, PIN lock, real CSV export, JSON backup/restore, and custom launcher icon.

## How to Get the `.apk` on GitHub (No Android Studio Needed)

1. **Create a new repository** on [GitHub](https://github.com/new) (e.g., `budgey-tracker`).
2. **Extract this ZIP** on your computer or phone.
3. **Upload all files inside the folder** (including the hidden `.github/workflows/build-apk.yml`, `assets/icon.png`, `www/`, `package.json`, and `capacitor.config.json`) to your new repository.
   - Important: Make sure `.github/workflows/build-apk.yml` is uploaded (on GitHub web UI, click **Add file → Create new file**, type `.github/workflows/build-apk.yml`, and paste its contents if your file uploader skips hidden `.github` folders).
4. Open the **Actions** tab in your GitHub repository.
5. Wait ~3–4 minutes for **Build Budgey Tracker APK** to show a green checkmark. (If it didn't start automatically, click the workflow on the left and press **Run workflow**.)
6. Click the completed workflow run, scroll down to **Artifacts**, and download **BudgeyTracker-debug-apk**.
7. Extract the downloaded ZIP on your Android phone, tap **`BudgeyTracker-debug.apk`**, allow *Install from unknown sources* if prompted, and install!

## What Was Fixed & Checked
- **Full-bleed mobile layout:** Removed desktop preview bar; uses `100dvh` and `viewport-fit=cover` safe-area insets for modern Android aspect ratios (19.5:9 / 20:9 / 16:9).
- **Offline-first inline SVG icons:** Zero external icon CDN required—works 100% offline.
- **Exact money math:** All values stored as integer minor units (paisa/cents) to eliminate floating-point rounding bugs.
- **Safe calculator:** Operator precedence (`× ÷` before `+ −`), trailing operator handling (`250+` → `250`), duplicate decimal blocking, divide-by-zero protection, and zero/negative Save guard.
- **Real exports & backups:** Working CSV download (with Excel UTF-8 BOM and formula-injection escaping) plus real JSON Backup/Restore file import so you can keep your data even if you uninstall the app.
- **Persistent settings:** Theme, currency, PIN lock, hide-amounts mode, auto-backup toggle, frequency, categories, and transactions all persist in localStorage safely wrapped in `try/catch`.
- **Clean edit & undo flow:** Captured edit state before closing Quick Add sheet so the success overlay always shows `"Updated"` vs `"Saved"` correctly, plus a 5-second soft-delete **Undo** banner.
