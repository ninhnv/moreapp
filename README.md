# moreapp: "More apps by Garvin" catalog

This repo is a **data store**. It publishes one JSON file and the images that go with it. Each Garvin app downloads `apps.json` and builds its own "More apps" screen from it, in its own UI style. There is no library to add. Edit the data, push, and every app shows the change without a new release.

```
apps.json                 catalog (source of truth)
icons/<packageId>.webp    512x512 icons
banners/<packageId>.webp  optional 1024x500 banners (when "hasBanner": true)
schema/apps.schema.json   rules for apps.json
```

## 1. Where to get the data

| What | URL |
|---|---|
| Catalog | `https://raw.githubusercontent.com/ninhnv/moreapp/refs/heads/main/apps.json` |
| Catalog (mirror) | `https://cdn.jsdelivr.net/gh/ninhnv/moreapp@main/apps.json` |
| Icon | `https://raw.githubusercontent.com/ninhnv/moreapp/refs/heads/main/icons/<id>.webp` |
| Banner | `https://raw.githubusercontent.com/ninhnv/moreapp/refs/heads/main/banners/<id>.webp` |

It is a plain HTTPS GET. No API key, no login. GitHub caches raw files for about 5 minutes, so a change can take that long to appear.

Example icon: `https://raw.githubusercontent.com/ninhnv/moreapp/refs/heads/main/icons/com.garvin.cubeemu.webp`

## 2. The data format

```json
{
  "schemaVersion": 2,
  "updatedAt": "2026-12-14",
  "apps": [
    {
      "id": "com.garvin.n64.emu",
      "title": "N64 Emulator",
      "platform": "N64",
      "tier": "free",
      "featured": true,
      "order": 5,
      "hidden": false,
      "versionName": "1.0",
      "versionCode": 28,
      "shortDesc": "Nintendo 64 emulator for Android.",
      "desc": "Play Nintendo 64 games with touch or gamepad controls...",
      "badge": null,
      "hasBanner": false
    }
  ]
}
```

| Field | Type | Meaning |
|---|---|---|
| `schemaVersion` | int | Format version. If it is higher than your app understands, ignore the file and use your fallback. |
| `updatedAt` | string | `YYYY-MM-DD`. |
| `id` | string | The Android package name. Also the file name of the icon and banner. |
| `title` | string | App name. |
| `platform` | string | Console or system label, such as `NDS` or `PSP`. |
| `tier` | `free` / `gold` / `max` | Edition. Default `free`. |
| `featured` | bool | Show in a highlighted section. Default `false`. |
| `order` | int | Sort ascending. |
| `hidden` | bool | Do not show this app. Default `false`. |
| `versionName` | string | Latest version label for display. |
| `versionCode` | int | Latest version code on Play. Used to decide **Update**. |
| `shortDesc` | string | One line, max 80 chars. For list cards. |
| `desc` | string | Full text, max 1000 chars. For a detail view. |
| `badge` | string, optional | Small label such as "New". |
| `hasBanner` | bool | `true` means `banners/<id>.webp` exists. |

Ignore fields you do not know. New optional fields may be added later without changing `schemaVersion`.

## 3. How to build the screen

Follow these steps in your own app, in any UI toolkit (Compose, XML views, Flutter, Unity).

### Step 1. Load the catalog

Try the sources in this order and use the first one that works:

1. `https://raw.githubusercontent.com/ninhnv/moreapp/refs/heads/main/apps.json`
2. `https://cdn.jsdelivr.net/gh/ninhnv/moreapp@main/apps.json`
3. A copy of `apps.json` bundled in your app (`assets/apps.json`). This covers the first launch while offline.

Use a short timeout (about 8 seconds) and an HTTP cache. Do the request off the main thread. If the JSON fails to parse, or `schemaVersion` is too high, move on to the next source.

### Step 2. Filter and sort

Keep an app only if all of these are true:
- `hidden` is not `true`
- `id` matches `^(com|ko)\.garvin\.[a-z0-9_.]+$` (guards against a bad entry)
- `id` is not your own package name (do not promote yourself)

Then sort by `order`. Use `featured` if you want a highlighted row.

### Step 3. Draw each app

Per app, show the icon (`icons/<id>.webp`), `title`, `platform`, `shortDesc`, and optionally `tier` and `badge`. Use an image loader with caching (Coil, Glide, Picasso). On a detail view, show `desc` and the banner when `hasBanner` is `true`.

### Step 4. Decide the button

Ask the system whether the app is installed and compare version codes:

| State | Button |
|---|---|
| Not installed | **Get** |
| Installed and its version code is lower than `versionCode` | **Update** |
| Installed and up to date | **Open** |

Kotlin:

```kotlin
fun actionFor(ctx: Context, app: PromoApp): String = try {
    val info = ctx.packageManager.getPackageInfo(app.id, 0)
    if (app.versionCode > PackageInfoCompat.getLongVersionCode(info)) "UPDATE" else "OPEN"
} catch (e: PackageManager.NameNotFoundException) { "GET" }
```

### Step 5. Handle the tap

- **Open:** `packageManager.getLaunchIntentForPackage(id)` and start it.
- **Get / Update:** open the store page. Try `market://details?id=<id>`, and if no Play Store is present, fall back to `https://play.google.com/store/apps/details?id=<id>`. Add `&referrer=utm_source%3D<yourPackage>%26utm_medium%3Dmore_apps` to see which app sent the install.

Build the store link in your code. Never take a link from the JSON.

## 4. Android setup your app needs

**Permission:**

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

**Package visibility.** Android 11+ hides other apps from `getPackageInfo` unless you declare them. Add this to your manifest, and do not use `QUERY_ALL_PACKAGES` (Play restricts it):

```xml
<queries>
    <package android:name="ko.garvin.j2me.emulator" />
    <package android:name="com.garvin.ndsemu" />
    <package android:name="com.garvin.ndsemu.gold" />
    <package android:name="com.garvin.dreamcast.emu" />
    <package android:name="com.garvin.cubeemu" />
    <package android:name="com.garvin.n64.emu" />
    <package android:name="com.garvin.pspemumax" />
    <package android:name="com.garvin.threedsemu" />
    <package android:name="com.garvin.threedsemu.gold" />
    <package android:name="com.garvin.nesemu" />
    <package android:name="com.garvin.nesemu.gold" />
    <package android:name="com.garvin.gbcemu" />
    <package android:name="com.garvin.snesemumax" />
    <package android:name="com.garvin.ps2emumax" />
    <package android:name="com.garvin.gba.ds" />
</queries>
```

Without a package in `<queries>`, that app always looks "not installed" and shows **Get**. A new app added to `apps.json` will not show the correct state until you add its package here and ship a release.

**Bundled fallback.** Copy the current `apps.json` to `app/src/main/assets/apps.json`.

## 5. Updating the data

| Task | Edit in `apps.json` |
|---|---|
| New release is live on Play | Raise `versionCode` and `versionName` for that app. Older installs then show **Update**. |
| Hide an app | `"hidden": true` |
| New app | Add an entry, add `icons/<id>.webp`, and tell app developers to add the package to `<queries>` |
| Change text | `shortDesc` (max 80), `desc` (max 1000) |

Raise `versionCode` only after the Play rollout reaches 100%, or users will see **Update** before it is available to them.
