# 🌊 OceanBox HEN

A custom, streamlined PS5 WebKit userland & native bootstrap environment built for system firmwares **14.00** through **14.23**.

Designed with an ocean-inspired PS5 interface, **OceanBox HEN** automates the WebKit exploit chain directly from your console's browser, displaying real-time progress inside the live **Logs** terminal and automatically initializing the ELF loader (`elfldr.elf`) on port **9021** for instant payload injection.

## Quick Setup & Activation

1. **Configure Network DNS:** Navigate to **Settings → Network → Set Up Internet Connection**, select your active network, choose **Advanced Settings**, and set **Primary DNS** to **`45.56.67.85`** (leave **Secondary DNS** blank / `0.0.0.0`).
2. **Launch Console Browser:** Go back to **Settings** and open **User's Guide** to trigger the built-in web browser while blocking official system updates.
3. **Initiate OceanBox HEN:** Enter **`https://emirhasan443.github.io/OceanBox-HEN/`** in the address bar. The bootstrap sequence will execute automatically—monitor the **Logs** panel until completion.

## Compatibility Matrix

| System Firmware | Compatibility Status | ELF Loader (Port 9021) |
| :-------------: | :------------------: | :--------------------: |
| **14.23**       | 🟢 Ready & Supported | ✅ Auto-Loaded          |
| **14.22**       | 🟢 Ready & Supported | ✅ Auto-Loaded          |
| **14.20**       | 🟢 Ready & Supported | ✅ Auto-Loaded          |
| **14.10**       | 🟢 Ready & Supported | ✅ Auto-Loaded          |
| **14.00**       | 🟢 Ready & Supported | ✅ Auto-Loaded          |

## Credits

- **BreadJS**, **Ascend** & **GK1899** — authors
- **SSN (Jaden Miller)** — gave us userland R/W
- **TFujiwara** — gave NaN subscription for GLM 5.3
- **discodrew** — for using Claude subscription
- **UnknownLabs community** — thanks for the ride and the fun calls
- **Modification and activation for personal use** : OceanBox Repack

## PR Credits

- **n13ldo** — small fixes for 14.00 support
