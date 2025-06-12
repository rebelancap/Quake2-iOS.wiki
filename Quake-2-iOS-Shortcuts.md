# Quake 2 iOS Shortcuts Guide

This guide explains how to create iOS shortcuts to launch Quake 2 directly into vanilla or modded gameplay.

## Prerequisites

- Quake 2 for iOS installed on your device
- Game data files in the Documents directory:
  - `baseq2` folder (required)
  - `xatrix` folder (optional - The Reckoning)
  - `rogue` folder (optional - Ground Zero)
- iOS Shortcuts app (comes pre-installed)

## Creating Shortcuts

### Vanilla Quake 2 Shortcut

1. Open the **Shortcuts** app
2. Tap the **+** button to create a new shortcut
3. Tap **Add Action**
4. Search for **Open URLs** and select it
5. In the URL field, enter:
   ```
   quake2://vanilla
   ```
6. Tap **Next**
7. Name your shortcut (e.g., "Quake 2")
8. Choose an icon and color
9. Tap **Done**
10. Tap **Add to Home Screen** to create an app icon

### Mission Pack Shortcuts

Follow the same steps as above, but use these URLs:

#### The Reckoning (Mission Pack 1)
```
quake2://mod?mod=xatrix
```

#### Ground Zero (Mission Pack 2)
```
quake2://mod?mod=rogue
```

### Launching Specific Maps

You can also launch directly into specific maps:

#### Vanilla Quake 2 Maps
- The Edge: `quake2://vanilla?map=q2dm1`
- Tokay's Towers: `quake2://vanilla?map=q2dm2`
- The Frag Pipe: `quake2://vanilla?map=q2dm3`
- Lost Hallways: `quake2://vanilla?map=q2dm4`
- The Pits: `quake2://vanilla?map=q2dm5`
- Lava Tomb: `quake2://vanilla?map=q2dm6`
- The Slimy Place: `quake2://vanilla?map=q2dm7`
- WareHouse: `quake2://vanilla?map=q2dm8`

#### Mission Pack Maps
- Xatrix map: `quake2://mod?mod=xatrix&map=xswamp`
- Rogue map: `quake2://mod?mod=rogue&map=rmine1`

## Custom Mod Support

If you have custom mods installed in your Documents folder:
- URL format: `quake2://mod?mod=MODNAME`
- Replace `MODNAME` with your mod's folder name

#### Action Quake 2
```
quake2://mod?mod=action
```

## Important Notes

1. **App Restart Required**: When using shortcuts, the app will prompt you to restart to load the selected game mode. This is normal behavior for Quake 2.

2. **Folder Structure**: Make sure your Documents folder has the proper structure:
   ```
   Documents/
   ├── baseq2/
   │   ├── pak0.pak
   │   ├── pak1.pak
   │   └── pak2.pak
   ├── xatrix/  (optional - The Reckoning)
   │   └── pak0.pak
   ├── rogue/   (optional - Ground Zero)
   │   └── pak0.pak
   └── action/  (optional - Action Quake 2)
       ├── pak0.pak
       └── pak1.pak
   ```

3. **First Launch**: If launching via shortcut on first run, the app may show a "missing data" alert if the game files aren't in place yet.

## Troubleshooting

- **Shortcut opens but doesn't load the mod**: Verify the mod folder exists in Documents with the correct name
- **"Game data missing" alert**: Ensure baseq2 folder with pak files is in the Documents directory
- **Map not found**: Check that you're using the correct map name for the game/mod you're loading