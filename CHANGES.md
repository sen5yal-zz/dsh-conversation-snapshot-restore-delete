# Fork changes

This repository is a community fork of [qingweimahuadong/dsh-conversation-snapshot-restore-delete](https://github.com/qingweimahuadong/dsh-conversation-snapshot-restore-delete) based on **v1.3.4**. The original project is MIT-licensed. This fork keeps the original license and adds the changes below.

## Host (`index.js`)

- Added startup `reconcileSessions()` to scan session directories and re-attach sessions that exist on disk but are missing from workspace lists.
- `reattachSession()` now returns structured `{ ok, reason, ... }` results instead of `null`.
- `/trash/restore` verifies that the restored file actually landed at its origin and returns an `attachError` when the session cannot be re-attached.
- `/session/attach` returns `attachError`; the client retries attach after a restore.
- Restore/attach failures are reported to the UI instead of being silently swallowed.

## Client (`client.js`)

- Added a "Delete conversation…" item to the session context menu (`sidebar.workspaces.session.menu.item`).
- Added a trash button to the sidebar footer (`sidebar.footer.action`) that opens the trash panel in a wide dialog.
- Added styles for the footer button and wide dialog.
- Trash restore retries session attach and shows partial-failure messages.
- `contextMenus`/`shortcuts` are resolved with `ctx.get(...)` fallbacks; the plugin now injects only `slots`, so it loads on hosts that do not expose those services.

## Notes

- `engines.dsh` and the DSH compatibility range are unchanged from v1.3.4 (`>=0.2.2-rc.1 <0.4.0-0`).
- This fork is not affiliated with the original author. Report fork-specific issues to this repository.
- The original author's `docs/RECREATE.md` and `test/` are retained for reference.
