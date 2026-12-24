# S3 Manager privacy policy

**App:** S3 Manager (`com.sudox.s3manager`)
**Developer:** sudox
**Last updated:** 24 December 2026

S3 Manager collects no data.

## What the app stores

- Your connections (name, endpoint, region, access key ID, secret access key). They stay on your device, encrypted with a key held in Android Keystore. They are not included in backups.
- Your settings (theme, accent colour, sort order, Wi-Fi only).
- A list of your transfers, so they can continue after the app is closed.
- Your sync pairs and the file list from each pair's last sync.

## Phone files

- Sync reads and writes only the phone folders you pick. It never touches other files.
- The image viewer keeps a temporary copy of the image in the app's cache. It is deleted when you close the viewer.
- Files you share to the app from another app are copied inside the app until they are uploaded, then deleted. The copy of an upload that failed or was cancelled is deleted when you clear the transfer list, or the first time the app starts after 7 days.

## Where data goes

The app talks only to the storage servers you add as connections. It has no analytics, no ads, no accounts and no servers of its own. The developer receives nothing.

## Files you create

- Downloads are saved to `Downloads/S3 Manager` on your device.
- An exported connections file contains your secret keys. With a password it is encrypted (AES-256). Without one it is plain text: anyone who gets the file gets the keys. Keeping it safe is up to you.
- A share link lets anyone who has it download that file until it expires.

## Permissions

| Permission | Why |
|---|---|
| Internet, network state | Reach your storage servers. |
| Foreground service (data sync) | Keep transfers running after you leave the app. |
| Notifications | Show transfer progress. Optional. |
| Wake lock, run at startup | Added by Android's WorkManager. Keep a transfer running with the screen off; restore queued transfers after a restart. |
| Storage (Android 9 and older only) | Save downloads to the Downloads folder. |
| Install apps | Open a downloaded APK in Android's installer. Android asks you first. |

## Unencrypted connections

The app allows `http://` endpoints for servers on a local network and warns when you enter one. Files sent over `http://` can be read by others on that network.

## Contact

sudox.dev6@gmail.com
