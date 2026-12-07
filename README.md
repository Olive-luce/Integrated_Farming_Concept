# Floating Integrated Duck–Fish–Aquaponic System

An interactive single-file HTML/SVG/JavaScript explanatory pilot model illustrating a proposed **Floating Integrated Duck–Fish–Aquaponic System** for a pond in southern Bangladesh.

> **Disclaimer:** This application is an educational and explanatory visual model—**not** a construction blueprint, engineering specification, dosing calculator, or farm operating threshold. It intentionally omits design dimensions, stocking densities, flow rates, pump sizing, chemical dosing amounts, and financial projections, all of which must be established through pilot testing and local fisheries/agricultural expertise.

---

## Overview

The model visualizes how ducks, fish, and floating vegetable rafts can share a single pond while water quality is supported by a controlled filtration and root-channel loop:

* **Shared Pond & Access Control:** Ducks are restricted to a fenced pond-access area with a duck-exclusion barrier keeping them out of the floating raft zone and screened intake. Shelter, feeding, and egg collection sit on the bank, while most litter and manure are diverted to composting rather than using the pond as a waste sink.
* **Filtered Water Loop:** Pond water enters through a **screened intake**, passes an **intake pump and valve**, moves through a **settling chamber** (where settleable solids separate as sludge), flows through an **aerated biofilter** (converting ammonia $\rightarrow$ nitrite $\rightarrow$ nitrate), passes an **optional UV barrier** (only if validated for the intended duty), circulates through **enclosed root channels** beneath floating vegetable rafts for nutrient uptake, and returns to the pond.
* **Flood-Adaptive Behavior:** A toggleable **Flood mode** simulates rising water levels lifting the rafts and boat while highlighting why fixed equipment (pipes, pumps, biofilters) requires a protective plan rather than assuming floodproofing.

---

## Interactive Features

### 1. Guided Storyboard & Camera Navigation
* **100-Second Timeline (`SCENES`):** Automatically transitions across 9 narrated stages (`0s` to `88s`) with smooth CSS transform zooming and panning between camera zones (`full`, `pond`, `duck`, `filter`, `beds`, `monitor`).
* **Transport & Scrubbing:** Play/Pause, Previous/Next step, Restart, timeline range scrubber with `MM:SS` clock, and Fullscreen toggle.
* **Quick Jump & Mode Buttons (`NAV`):** Jump directly to *Full farm*, *Duck + fish pond*, *Filtration*, *Floating beds*, *Flood mode*, *Water warning*, or *Replay*.

### 2. Clickable Zone & Equipment Inspector
Clicking (or pressing `Enter`/`Space` on) interactive SVG elements opens a slide-over inspector card detailing **Purpose**, **How it works**, **Maintenance**, and **Safety** for:
* Shared duck–fish pond (`pond`)
* Screened intake (`intake`) & Intake pump and valve (`pump`)
* Settling chamber (`settling`), Sludge handling (`sludge`), and Aerated biofilter (`bio`)
* Optional UV barrier (`uv`) and Water-quality monitoring (`monitor`)
* Floating vegetable rafts (`beds`) and Enclosed root channels (`roots`)
* Duck shelter and access (`duck`) and Manure and litter compost (`manure`)

### 3. Display Layer Toggles & Simulations
* **Layer Toggles:** Toggle visibility/animation for *Water flow*, *Solids routes*, *Labels*, *Equipment detail*, and *Monitoring info*.
* **Water Warning Mode:** Simulates an elevated ammonia / pH alert banner and highlights ammonia/nitrite indicators on the monitoring panel with a harvest-hold reminder.
* **Flood Mode:** Elevates rafts and the boat (`#raftRise`, `#boatRise`) and reveals the flood water overlay (`#floodSheet`).

### 4. Educational Modals & Equilibrium Calculator
* **N Cycle (`#nModal`):** Summarizes biological nitrification ($\text{NH}_3 / \text{NH}_4^+ \rightarrow \text{NO}_2^- \rightarrow \text{NO}_3^-$) in the aerated biofilter and warns against introducing disinfectants or quicklime.
* **$\text{NH}_3$ & pH (`#chemModal`):** Interactive sliders for **pH** (`6.0–10.0`), **Water temperature** (`5–40°C`), and **Total ammonia nitrogen (TAN)** (`0–10 mg/L`), computing unionized $\text{NH}_3$ percentage and estimated concentration using the freshwater equilibrium formula:
  $$\text{p}K_a = 0.09018 + \frac{2729.92}{273.2 + T}, \quad f_{\text{NH}_3} = \frac{1}{1 + 10^{(\text{p}K_a - \text{pH})}}$$
  *(Based on US EPA freshwater ammonia equilibrium data for educational illustration only.)*
* **CaO Safety (`#caoModal`):** Explains why calcium oxide (quicklime) is excluded from active ponds, filters, biofilters, and root channels, showing a separate drained-pond pre-stocking illustration instead.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause timeline |
| `ArrowRight` / `ArrowLeft` | Jump to next / previous scene step |
| `R` | Reset timeline to `0:00` |
| `F` | Toggle fullscreen mode |
| `Escape` | Close open modal or zone inspector |

---

## Running Locally

Because the entire project is self-contained in `index.html` with inline CSS, inline SVG symbols/animations, and vanilla JavaScript (no external build step or npm dependencies required):

1. Clone or download the repository.
2. Open `index.html` directly in any modern web browser (or serve the folder with any static HTTP server).

Respects `prefers-reduced-motion: reduce` by disabling continuous CSS animations and transitions on load.

---

## Pilot-Testing & Engineering Notes

Before moving from conceptual model to physical pilot construction, the embedded engineering notes outline key items to validate with local specialists:
* **Site & Hydrology:** Pond dimensions, depth, freeboard, seasonal water balance, and flood heights.
* **Biological & Hydraulic Sizing:** Duck/fish stocking and feed inputs, organic loading limits, pump duty/head, pipe sizing, filter media volume, and aeration capacity.
* **Water Treatment & Safety:** Whether UV is needed (and validated dose/contact time), biofilter start-up and nitrification response, sludge removal cadence, duck health/barrier effectiveness, and a food-safety plan for crops grown over pond water.
