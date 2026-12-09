# Reforged Enhancements

Reforged is a Da Hood script for Potassium. This build includes the original UE theme presets, Silent Aim with shared Targeting controls, a colourable Sticky Aim tracer, hybrid Manipulation, and Magic Bullet.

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
