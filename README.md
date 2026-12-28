# Mahi International — Safe Upgrade Package (v3)

This package is a **100% data-safe in-place upgrade** for your existing Mahi International app.

## Why Your Old Saved Data Will NOT Be Deleted
- Uses the **exact same IndexedDB database (`MahiInternationalDB`)** and storage keys (`catalogs`, `stock`, `orders`, `customLogo`).
- Automatically migrates old v1 orders in-place (preserves all orders under `Previous Orders` so nothing disappears in the new multi-user History tab).
- Keeps the exact same `manifest.json` scope so your installed PWA / APK updates smoothly without wiping local storage.
- Includes **Full Backup & Restore (JSON)** in the **Users** tab for Stock, Orders, Users, and Logo.

## How to Upgrade Without Losing Any Data
1. **DO NOT uninstall** your existing app/APK and **DO NOT create a new GitHub repository**.
2. Extract `mahi-international-github-v3.zip`.
3. Open your **same existing GitHub repository** (`mahi-international`), click **Add file → Upload files**, upload all 7 files to overwrite the old files, and click **Commit changes**.
4. Wait 1–2 minutes, then close and reopen your app on your phone. Your app will upgrade automatically with all old PDF catalogs, stock, and orders preserved.
