<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/5590c510-3ed4-4606-a952-f8272ae4387e" />

**Morphs PixelSand** is a lightweight, 100% free, client-side falling-sand and cellular-automata physics sandbox. Draw with 8 interactive elements—Sand, Water, Fire, Oil, Gunpowder, Acid, Ice, and Wood—and watch real-time chemical and thermal reactions unfold at up to 60 FPS, complete with PNG snapshot export, shake-to-toss physics, and 10 high-contrast themes plus a custom Theme Mixer.

---

### Detailed Description & Feature Breakdown

#### Interactive Physics & Element Engine
* **High-Speed Cellular Automata:** Runs a `192×240` typed-array simulation grid with live active-pixel and FPS telemetry, smooth line-interpolated touch/mouse drawing, and an adjustable `1px–16px` brush.
* **8 Core Elements + Erase:**
  * **Sand & Gunpowder:** Granular solids that pile naturally; Gunpowder triggers explosive chain reactions and flying **Embers** when ignited.
  * **Water, Oil & Acid:** Flowing liquids with density separation (Oil floats on Water) and reactive physics—**Acid** corrodes Sand, Wood, Ice, and Gunpowder.
  * **Fire, Ice & Wood:** **Fire** rises, ignites Oil and Wood, melts **Ice** into Water, and boils Water into **Steam** (which rises and can condense back into Water) and **Smoke**.

#### Simulation & Export Controls
* **Precision Playback:** Play/Pause, single-frame **Step**, **Clear**, and **Reset** (restores the starter basin demo).
* **Tactile & Motion Physics:** **Shake** button to toss loose particles into the air, plus an optional **Tilt/Motion** accelerometer mode with automatic fallback if blocked by a browser or WebView.
* **PNG Snapshot Export:** Capture and save canvas snapshots via **UniversalDownloader** (supports Native Share Sheet, standard browser download, and Android WebView HTTPS bridge).
* **Adaptive Layout:** Responsive portrait and compact landscape split-grid UI, plus a one-tap **Fullscreen** toggle.

#### Themes, Accessibility & Privacy
* **10 WCAG AAA Themes + Theme Mixer (#11):** Includes *Soft Slate*, *Dark Stealth*, *Matrix Green*, *Cyber Yellow*, *Cyberpunk Pink*, *Dracula Purple*, *Blood Matrix*, *Nordic Frost*, *Solarized Ocean*, and *Sunset Amber*—plus a live **Theme Mixer** slider that blends any two themes with automatic contrast protection.
* **Ergonomics:** Small, Medium, and Large typography scaling, hardware back-button modal handling, and a **Top Notch Safe-Zone Buffer** for notched mobile screens.
* **100% Offline & Private:** Zero accounts, zero tracking, zero paywalls, and an **In-Memory Master Reset** that clears preferences and resets the simulation cleanly without reloading the page.
