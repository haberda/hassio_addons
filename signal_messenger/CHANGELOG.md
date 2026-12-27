This release adds account removal and automatic attachment cleanup, and helps the add-on recover when signal-cli hangs. It still uses signal-cli-rest-api 0.102.

## New

- **Remove an account in the web UI.** **Account & devices** now has **Unlink account** and **Delete local data**. Both ask you to type the account number first. Neither one deletes your Signal account. If the account is linked to your phone, also remove the device there under Settings → Linked devices.
- **Delete old attachments automatically.** Set the new `ATTACHMENT_RETENTION_DAYS` option to permanently delete downloaded attachments older than that many days. It is off by default (`0`).

## Fixed

- In `json-rpc` and `json-rpc-native` modes, the health check now notices when signal-cli stops answering. With **Watchdog** on, Supervisor should restart the add-on within about 10 minutes of a hang.
- An invalid `AUTO_RECEIVE_SCHEDULE` no longer stops the REST API from starting. The add-on logs an error and uses the default, daily at 22:00.
- The web UI no longer shows "Connected" after a failed refresh.
- **Refresh** in the web UI now works after an add-on restart without reloading the page.
- The device name stays filled in after you generate a QR code.

## Before you turn on attachment cleanup

- Everything already older than your limit is deleted the next time the add-on starts, so copy out anything you want to keep.
- The limit applies to all accounts, because they share one attachments folder.
- Add-on backups don't include attachments, so deleted files can't be restored from them.

## Known issue

A request that is in progress when signal-cli crashes can still hang. This comes from the upstream REST API.