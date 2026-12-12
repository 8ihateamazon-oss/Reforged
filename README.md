# Reforged Enhancements

Reforged is a Da Hood script for Potassium. This build includes the original UE theme presets, Silent Aim with shared Targeting controls, a colourable Sticky Aim tracer, hybrid Manipulation, and Magic Bullet.

Global Hit Check is built in for supported native gunfire, including manual shooting and Silent Aim. Ordinary predicted misses and uncertain attempts are held. One predicted pellet hit permits the whole shotgun shell. Fake Bullets use full native shooting effects and sound, with Custom Bullet Tracers taking priority over skin beams and normal or Magic Bullet spread.

Double Tap replaces kill targets vehicle under Main → exploits. It defaults OFF and queues one follow-up to a valid Rifle or Revolver shot for manual fire and active targeting. Allow Knocked ON permits immediate follow-ups against the existing knocked/dead target. With it OFF, the follow-up waits for the next native firing window and rechecks target state and geometry. Active Ragebot always permits knocked/dead follow-ups; other weapon and firing conditions remain. Pending client callbacks can be cancelled; forwarded requests cannot. The paired round uses native effects after its ammunition decrement is observed, including the equipped skin appearance. Hit sounds normally follow server HitMarker feedback. A validated paired hit on a knocked/dead body can also play cosmetic impact sound after a short confirmation grace period; this does not indicate damage. Existing mute controls still apply. Pair timing is shared with Auto Fire and Full Auto. A queued request can still consume ammunition later if circumstances change; switching the setting off cannot recall requests already forwarded. Other weapons are excluded pending validation. The mandatory policy for future active Ragebot is independent of Main toggles; Ragebot gameplay itself remains deferred.

Main → gun has separate Full Auto and Auto Fire controls, both OFF by default. Auto Fire sits between Full Auto and Auto Reload, fires with effective Silent Aim or Sticky Aim, and includes Prefire. Full Auto supplies hold-to-fire, per-frame weapon-aware pacing and individual supported burst rounds. Non-policed guns use bounded latency-aware scheduling; shotguns retain conservative timing. Unacknowledged attempts are limited to avoid queued firing. Targeting alone no longer starts shooting. Disable Auto Fire to stop automatic targeting shots.

Prefire uses closing speed over 60 ms, capped at 40 studs, to start real attempts shortly before range. Shotguns and weapons carrying SecurityTolerance are excluded from the early allowance. Each gun retains its range and native readiness checks. Early requests can be refused or accepted and consume ammunition. Faster client attempts do not guarantee a particular accepted server firing rate.

Hit Check predicts from current client state. An allowed shot can still miss after the server processes it. Unsupported native layouts are held and reported. Exact Fake Bullets require available muzzle and spread data. Existing tracer-disable and zero-lifetime settings control visibility.

Main → Exploits → Magic Bullet combines zero shotgun spread and bounded range enhancement based on each weapon's own Range. Its checkbox controls both effects and defaults off.

Enable Manipulation under Main → Exploits while using Silent Aim or Sticky Aim. It defaults off. For a feature with a Toggle keybind, enable its master switch and press the key to start. Further key presses pause and resume it while the master stays checked.

Run this permanent loader to retrieve the published script.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/8ihateamazon-oss/Reforged/main/loader.lua"))()
```

The timestamp form is also supported.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/8ihateamazon-oss/Reforged/main/loader.lua?v=" .. tostring(os.time())))()
```

Each loader execution requests main.lua with a timestamp query. HTTP caches can affect freshness. Re-execute the loader to pick up a published update.

release.json records the SHA-256 and byte length of main.lua for publication verification. The loader does not validate this manifest at runtime.

Sticky Aim selects the nearest eligible player within the acquisition FOV each time it starts. Pause and reactivate its key to choose a new player while keeping the master enabled. During an activation, the player stays locked outside the FOV and through temporary invalid states.
