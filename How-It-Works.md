# how gMate works

## 1. custom lobby UI
when minecraft opens, gMate replaces the default title/lobby screen with a custom 4 player squad lobby layout. all UI textures were upscaled to 4k so buttons and icons stay crisp even on high resolution monitors.

## 2. vanilla menu toggle (useVanillaMenu)
not everyone wants a custom menu every single time. so there is a `useVanillaMenu` option built in. when you turn it on, the mod switches back to normal minecraft screens without breaking account sync. this setting gets synced to your account backend so if you delete and reinstall the mod later, your preference comes back automatically.

## 3. login and single session lock
earlier logins had issues where random passwords or multiple logins could sneak in. now login checks strict salted password hashes and locks one active session per username at a time.

## 4. per-smp stats
instead of showing fake numbers, the mod fetches real player stats and balance tied to `user_id` + `server_id` synced by `gMate-Bridge`. so if you play on two different smps, each server shows its own real stats.
