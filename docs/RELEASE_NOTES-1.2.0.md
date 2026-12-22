# Flarum Social 1.2.0

This release adds Flarum 2.1 support.

## Highlights

- **Flarum 2.1 compatible.** The extension now requires `flarum/core` `^2.1.0`.
- **Themed confirmation dialogs.** Deleting posts, comments, stories, media, messages, rooms, categories and channels, resolving reports and running cleanup now ask with Flarum 2.1's `app.confirm()` instead of the browser's `confirm()`.
- **Updated frontend toolchain.** Built with `flarum-webpack-config` 3.1 and TypeScript 5.9, and the committed `js/dist` assets are rebuilt.
- **Realtime unchanged.** The Flarum Realtime / Pusher bridge continues to work on Flarum 2.1.

## Upgrade

```bash
composer update cengizkemec/flarum-social
php flarum cache:clear
php flarum assets:publish
```

No database changes are required.

## Verification

- Production frontend build completed; the committed `js/dist` assets are rebuilt.
- PHP syntax checks passed over `src/`, `migrations/` and `extend.php`.
- English and Turkish locale key trees are in parity.
- Confirmation dialogs now return a promise and wait for the user's answer before acting.
