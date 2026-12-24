# Privacy Policy — FilterSMS

**Last updated:** 24 December 2026
**App:** FilterSMS (`com.sudox.filtersms`)
**Developer:** sudox

## Short version

FilterSMS collects nothing, sends nothing, and has no servers. Everything it reads stays on your phone.

## No network access

The app does not request the `INTERNET` permission. Android therefore blocks it from making any network connection, so no data can be transmitted — no analytics, no crash reporting, no ads, no accounts.

SMS and MMS travel through your carrier via Android's own messaging service, like with any SMS app. The app itself still has no network access.

## Permissions and why

| Permission | Purpose |
|---|---|
| `READ_SMS` | Read your messages from the system message store to show them. |
| `RECEIVE_SMS` | Notice a new message so it can notify you, or stay silent if a mute rule matches. |
| `SEND_SMS` | Default app only. Send what you write. |
| `RECEIVE_MMS`, `RECEIVE_WAP_PUSH` | Default app only. Receive picture and group messages. |
| `READ_CONTACTS` | Show the sender's name and photo instead of a bare number. |
| `POST_NOTIFICATIONS` | Show the new-message notification. |
| `READ_PHONE_STATE` | Optional. Name the SIM a message came through (slot + the name you gave the SIM). Nothing else is read. |

FilterSMS works only as your default SMS app. It stores incoming messages, sends what you write, marks messages read and deletes what you delete — all in the phone's own message store. If another app becomes the default, FilterSMS stops reading your messages until you set it back.

## What is stored on your device

Stored in the app's private storage, readable only by FilterSMS:

- Your mute and ad rules (muted and ad senders included), theme and text-size choices.
- Per-sender "read up to" marks, used to show unread counts.
- A cache of your conversation list, including the latest message text, so the list appears instantly at startup.

Uninstalling the app deletes all of it. No backup of it is uploaded anywhere by the app. Android cloud backup and device-to-device transfer are switched off for it too.

## When data leaves your phone

Only when you choose it:

- **Messages you send** — to the recipients, through your carrier.
- **Export chat as .txt** or **Export rules** — you pick the destination app (mail, Drive, notes). That app then holds the copy, under its own privacy policy.
- **Tapping a link** in a message opens your browser, which behaves as it normally does.

## Children

The app is not directed at children and collects no data from anyone.

## Changes

Changes to this policy are published on this page, with the date above updated.

## Contact

sudox.dev6@gmail.com
