# Flarum Social 1.2.1

This release fixes the Social Profile and Voice Settings entries in the profile/settings sidebar.

## Highlights

- **Sidebar alignment fixed.** The two Social entries now use Flarum `LinkButton` items, matching the layout of Gönderiler, Tartışmalar, Beğeniler, Medyalarım, Bahsetmeler, Ayarlar and Güvenlik.
- **Social profile.** Links directly to the signed-in member's Social profile.
- **Voice settings.** Opens the voice settings modal without changing the current page.

## Upgrade

```bash
composer update cengizkemec/flarum-social
php flarum cache:clear
php flarum assets:publish
```

No database changes are required.

## Verification

- Production frontend build completed and the committed `js/dist` assets were rebuilt.
- English and Turkish locale key trees remain in parity.
- PHP syntax checks passed.
