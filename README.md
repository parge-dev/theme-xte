# Theme XTE Lite

A lightweight theme and dynamic wallpaper manager built for **Windows 96** (`v3.2.40+`), created by **XTEct and parge dev XTEct did most of coding (XTEct is not on github)**.

Easily apply custom CSS themes live, install them permanently across reboots, and manage animated `.dwp` wallpapers from one simple interface.

---

## Features
- **Live CSS Theme Engine:** Apply custom `.css` themes instantly without waiting for a reboot.
- **Persistent Boot Installation:** Automatically saves your active theme to `C:/system/boot/` so it loads every time Windows 96 starts.
- **Animated Wallpaper (`.dwp`) Manager:** Install custom dynamic wallpapers straight to `C:/system/wallpapers/dynamic/` and launch `dynwp-prefs` in one click.
- **One-Click Reset:** Quickly revert back to default Windows 96 styles.

---

## Archive Contents (`theme xte lite.zip`)
```text
theme xte lite/
├── theme-xte-lite.js      # Main Windows 96 GUI application
├── themes/
│   └── red.css            # Custom Red Theme (red taskbar, titlebars & green active app tabs)
└── dwp/
    └── red-clouds.dwp     # Animated Red Clouds dynamic wallpaper
```

---

## Installation & Usage

1. Download **`theme xte lite.zip`** from the repository.
2. Upload **`theme xte lite.zip`** into Windows 96 using **`uploader`** in Terminal or by dragging and dropping it into an Explorer window.
3. Double-click **`theme xte lite.zip`** inside Windows 96 to mount it, then copy the **`theme xte lite`** folder into:
   ```text
   C:/user/desktop/dev/apps/theme xte lite/
   ```
4. Double-click **`theme-xte-lite.js`** in Explorer (or run it from Terminal):
   ```bash
   "C:/user/desktop/dev/apps/theme xte lite/theme-xte-lite.js"
   ```
5. Pick a theme from `themes/` and click **Apply & Install Theme**, or pick an animated wallpaper from `dwp/` and click **Install & Open Wallpaper Picker**.

---

## Adding Your Own Themes & Wallpapers
- **Custom CSS Themes:** Drop any `.css` file into the `themes/` folder and reopen **Theme XTE Lite** to see it in the dropdown.
- **Custom Animated Wallpapers:** Drop any `.dwp` file into the `dwp/` folder and reopen **Theme XTE Lite**.

---

## Author
Created by **XTEct and parge dev** for Windows 96.
