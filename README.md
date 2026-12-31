<p align="right">
  <strong>English</strong> | <a href="./README.zh-TW.md">繁體中文</a>
</p>

# FrameAlign for PowerPoint

**FrameAlign** is a free Windows PowerPoint COM Add-in built for fast, precise slide layout—covering 9-way alignment, distribution, configurable-gap edge packing, cross-slide geometry copy/paste, proportional frame pasting, batch image cropping, fixed-ratio grid frame creation, and grid-based object sorting.

> Supports **Windows 10 / 11** and **Microsoft PowerPoint Desktop** (both 64-bit and 32-bit). Per-user installation requires **no administrator rights**, and all multi-step actions support **single-step `Ctrl + Z` undo**.
>
> *Note: The Ribbon button labels and built-in User Guide are currently in Traditional Chinese, and the add-in works seamlessly on any language edition of Windows PowerPoint.*

---

## Features

> For step-by-step workflows, selection prerequisites, and tips, see the **[User Guide (USER_GUIDE.md, 繁體中文)](./USER_GUIDE.md)** (also available offline via the Ribbon's Help button).

| Group | What It Does |
|---|---|
| **Relative / Absolute Align** | 9-way alignment (edges, corners, horizontal center, vertical middle) relative to selected objects or the slide |
| **Close-To & Custom Gap** | Pack shapes tightly (`0 pt`) or with an exact spacing (`0 / 4 / 6 / 8 / 12 / 16 / 24 pt` or custom `pt / cm`) in 4 directions; supports `0° / 90° / 180° / 270°` rotated shapes |
| **Relative / Absolute Distribute** | Distribute shapes evenly horizontally or vertically across the selection bounds or full slide |
| **Position & Size Sync** | Copy a shape's visual position and size and apply it across slides—either in full or partially (Position / Size / Width / Height only) |
| **Frame Paste (Contain)** | Paste clipboard content (pictures, shapes, groups, OLE objects) proportionally into selected frames with 9-way alignment |
| **Frame Fill (Cover & Crop)** | Scale clipboard pictures to fill selected frames edge-to-edge and automatically apply non-destructive native PowerPoint cropping |
| **Batch Frame Crop** | Crop one picture by one or multiple unrotated rectangle frames in a single click; supports scaled, H/V flipped, and `0° / 90° / 180° / 270°` rotated pictures |
| **Create Grid Frames** | Generate clean guide frames matching a selected shape's aspect ratio or fixed `16:9`, `4:3`, `1:1` ratios (single frame or 2–6 per row) |
| **Sort Objects** | Arrange mixed-ratio shapes into a fixed 2–6 column grid while preserving aspect ratio, either by selection order or on-slide position |
| **Z-Order** | Bring selected shapes to front or send to back in one click |

---

## System Requirements

- **OS**: Windows 10 / Windows 11
- **PowerPoint**: Microsoft PowerPoint Desktop (Office 2013 / 2016 / 2019 / 2021 / Microsoft 365, 64-bit & 32-bit)
- **Runtime**: Built-in Windows .NET Framework 4.8 (no VSTO Runtime or admin privileges required)
- **Not supported**: PowerPoint for macOS, PowerPoint for the web

---

## Installation (No Admin Rights Required)

1. Go to the [Releases page](https://github.com/mujikawa/FrameAlign/releases) and download the latest **`FrameAlign-v1.1.0-Setup.exe`**.
2. **Close all PowerPoint windows** completely.
3. Double-click `FrameAlign-v1.1.0-Setup.exe` and follow the installer wizard (supports English and Traditional Chinese).
4. Reopen PowerPoint — the **`FrameAlign`** tab will appear on the Ribbon.

> **Tips**:
> - Every multi-step crop, paste, or sort action can be undone with a single `Ctrl + Z`.
> - Right-click any button on the `FrameAlign` tab → **Add to Quick Access Toolbar** to trigger it from any tab with `Alt` shortcuts.

### Uninstall

1. Close all PowerPoint windows completely.
2. Open Windows **Settings → Apps → Installed apps**, find **FrameAlign for PowerPoint**, and click **Uninstall**.

---

## FAQ

**Q: Windows SmartScreen shows "Windows protected your PC" when running `FrameAlign-v1.1.0-Setup.exe`?**  
FrameAlign is an independent freeware project without a paid commercial code-signing certificate. Verify the file's `SHA-256` checksum listed on the Releases page, then click **More info → Run anyway** to proceed.

**Q: The `FrameAlign` tab doesn't appear after installation?**  
In PowerPoint, go to **File → Options → Add-ins**, choose **COM Add-ins** in the bottom **Manage** dropdown, click **Go**, and ensure **FrameAlign** is checked. If it appears under **Disabled Items**, re-enable it and restart PowerPoint.

**Q: How can I report a bug or request a feature?**  
On the `FrameAlign` tab, open **About → Version Info** and click **Copy Environment Info**, then submit an issue on [GitHub Issues](https://github.com/mujikawa/FrameAlign/issues) with your reproduction steps.

---

## License (Freeware)

FrameAlign is distributed as **Freeware** — see [LICENSE](./LICENSE) for full terms.  
Free for personal, educational, and internal team use. Reverse engineering, decompilation, modification, or commercial resale without written authorization is prohibited.

Copyright © 2026 **KeithLee**. All rights reserved.
