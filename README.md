# dwm-hellbound

A customized, hellishly efficient build of the **dynamic window manager (dwm 6.7)** for the Devilslap workstation.

![dwm](dwm.png)

## ⚡ Features & Patches
This build is heavily modified to improve aesthetics and workflow. The following patches have been integrated:

* **Alpha**: True transparency support (requires a compositor like `picom`).
* **ActiveTagIndicatorBar**: Better visual feedback for tags with active windows.
* **AlternativeTags**: Toggle between workspace numbers and symbols.
* **AttachDirection**: Full control over where new windows appear (Aside, Below, Top, etc.).
* **Backlight**: Hardware backlight control integration.

## 🛠️ Requirements
To build this version of dwm, you need the `Xlib` header files and a compositor for transparency:
* `libX11`
* `libXft`
* `libXinerama`
* `picom` (for Alpha transparency)

## 🚀 Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/PotatoPoweredDev/dwm-hellbound.git](https://github.com/PotatoPoweredDev/dwm-hellbound.git)
   cd dwm-hellbound
