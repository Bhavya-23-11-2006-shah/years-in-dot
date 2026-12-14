<div align="center">
  <img src="assets/repo-cover.svg" alt="Years in Dot — one year, one dot a day" width="100%" />
  <br />
  <p><strong>A year is a lot of days. Keep them one dot at a time.</strong></p>
  <p>
    <a href="https://bhavya-23-11-2006-shah.github.io/years-in-dot/"><strong>VISIT THE WEBSITE</strong></a>
    &nbsp; · &nbsp;
    <a href="https://bhavya-23-11-2006-shah.github.io/years-in-dot/year-in-dots-2.16-release.apk"><strong>DOWNLOAD FOR ANDROID</strong></a>
  </p>
  <p>Android 8.0+ &nbsp;·&nbsp; Private by design &nbsp;·&nbsp; Works offline</p>
</div>

---

## A little space for the whole year

**Years in Dot** turns every day of the year into a dot. See time pass, write a small note when you want, and keep the moments that matter close.

| See the year | Keep the moments | Make it yours |
|:--|:--|:--|
| A calm 365-day dot calendar, with today easy to find. | Add a line, a photo, or a longer story to any day. | Choose a pure black or white app theme. Set widgets to black, white, or frosted Glass. |
| Home-screen widgets for the year, month, days left, and saved memories. | Mark birthdays and special days; keep countdowns. | Choose a personal photo while adding the 4×2 widget; replace it later in Settings. |

## The Glass photo widget

Choose a picture of someone you love, a favourite place, or anything you want to see each day. Pick it while adding the widget and it stays saved until you change it in Settings. The photo stays on your phone. **Glass has a softly frosted, translucent tint** that keeps a gentle hint of wallpaper visible while keeping the calendar easy to read.

<div align="center">
  <img src="assets/photo-month-widget.png" alt="4 by 2 personal photo and month widget in softly frosted Glass style, shown with a sample sunset illustration" width="760" />
  <br />
  <sub>Preview artwork is illustrative. The widget displays the photo you choose on your phone.</sub>
</div>

## Time Portal memory widget

The new 4×2 Time Portal revisits a saved, non-future journal entry. It shows the entry photo when available, follows your selected widget style, and opens the memory when tapped. Choose **Another memory** to cycle through saved days.

## More reliable saves

Journal entries, special days, month notes and countdowns now wait for their database write to finish before the app leaves the editor. If a write fails, the editor keeps your changes and shows an error so you can retry. Photo import supports modern image formats and reports failures instead of silently doing nothing.

The personal photo widget now refreshes its preview and home-screen image when you replace its photo. While adding the widget, the add button waits until the selected image is saved and the widget has refreshed. The Time Portal now redraws immediately when you save or remove a journal memory, so it does not wait for a background refresh.

## Photos and backups

The photo picker now imports large and newer phone image formats into private app storage, so the widget does not depend on the original gallery file. Replacing a photo keeps the previous one until the new copy is safely saved. Manual backup files now include the personal widget photo too. Android device backup can also save the app database, photos, and settings when enabled in the phone's backup settings.

A normal app update keeps the data already on the phone; you do not need to export a backup for every version update. Android device backup is an extra recovery option if app data is removed or the phone is replaced.

## Get the app

**Latest release: 2.16** · Android 8.0+ · 3.85 MB

1. [Download the signed APK](https://bhavya-23-11-2006-shah.github.io/years-in-dot/year-in-dots-2.16-release.apk) to your Android phone.
2. Open the downloaded file. If Android asks, allow your browser or file manager to install apps.
3. Tap **Install**, then open **Years in Dot**.

Already have an earlier version? This release uses the same signing key and can update it in place.

### Verify the download

SHA-256:

```text
8e61471fd34cb5cf9f6bb03a8e780b6d800238bdcfe398610c9a654cffa43ac7
```

## Privacy, simply

- No account needed. Journaling works offline; the app uses internet for the lightweight release check and APK download. Android device backup is managed separately by your phone.
- Your notes and photos are stored on your phone by default. If Android device backup is enabled, Android may also save app data to your Google backup account.
- The personal widget photo is stored separately from journal entries and included in manual and Android device backups.
- Manual backups remain available, and Android can back up app data automatically when device backup is enabled. A normal app update also keeps the data already on the phone.

When online, the app checks the public `release.json` file for a newer version and shows a download option in the app. This check sends no journal data.

## About this repository

This repository publishes the **official download website, widget preview, and signed Android releases**. It does not contain the Android app's source code. Start at the [download website](https://bhavya-23-11-2006-shah.github.io/years-in-dot/) for the latest release and installation details.







