# Privacy Policy — NoNetwork

**Effective:** 31 December 2026
**App:** NoNetwork (`com.sudox.nonetwork`)
**Developer:** sudox

## Short version

NoNetwork tells you when your phone has no working internet. The developer collects nothing: there are
no accounts, no ads, no analytics and no tracking. The app only sends small, empty test requests to
Google and Cloudflare to see if the internet works.

## The internet test

- To check the connection, NoNetwork opens two tiny, empty pages:
  `www.gstatic.com/generate_204` (Google) and `cp.cloudflare.com/generate_204` (Cloudflare).
- It does this while the app is open, and in the background while **Alert me when offline** is on:
  when the network changes, and every 1 to 30 minutes, as you choose.
- The requests are encrypted (HTTPS). They contain only the app's name, "NoNetwork": nothing about you or
  your phone model.
- As with any website, the two companies see your IP address. Their own policies apply:
  [Google](https://policies.google.com/privacy), [Cloudflare](https://www.cloudflare.com/privacypolicy/).
- The developer receives nothing from these requests.

## What NoNetwork stores

Only on your device:

| Data | Why |
|---|---|
| Your settings | Alert, sound, vibration and how often to check |
| Outage log: start and end time | To show you past outages. Kept 30 days. Clear it in the app any time |

NoNetwork's data is not included in Android's backup.

## Permissions

| Permission | Why |
|---|---|
| Internet, network state | Test the connection and notice when the network changes |
| Notifications | Show the "No network" alert |
| Foreground service, run at startup | Keep watching in the background and after a restart, only when you turn it on |
| Ignore battery optimization | So Android doesn't pause the checks. Android asks you first |
| Vibration, keep awake | Vibrate for an alert, and finish a check while the phone sleeps |

NoNetwork does not use your location, contacts, files, camera or microphone.

## Children

NoNetwork is not directed at children. The developer collects no personal data from anyone, of any age.

## Deleting your data

Uninstall the app, or use **Settings → Apps → NoNetwork → Storage → Clear data**. Both remove
everything NoNetwork has saved.

## Changes

If this policy changes, the effective date above changes with it, and the updated version is
published at the same address.

## Contact

Questions about this policy or the app: **sudox.dev6@gmail.com**
