---
title: "Using an AI Coding Agent to Build a 3D Solar Shadow Modeler"
description: "Turning phone photos, OpenStreetMap footprints and Home Assistant power logs into a 3D solar simulator, to find out if two £80 solar panels are worth it on a shaded garage roof."
date:
  created: 2026-12-23T08:00:00Z
categories: ["ai","technology","finance"]
authors:
  - rnwolf
tags: ["AI", "solar", "energy", "three.js", "home assistant"]
draft: false
slug: solar_panels_simulator
image: "/images/posts/2026-12-23_solar_01-wireframe-overview.png"
---

## (and Find Out If Two £80 Solar Panels Are Actually Worth It)

I already had an **EcoFlow STREAM 5000** with an expansion battery (`~10 kWh` storage) running on a UK time-of-use electricity tariff (**100Green Tide Lifestyle**). The battery was already shifting almost all of my household usage into cheap off-peak windows (`15.99p/kWh` three times a day, plus free electricity on Sundays from `12:00–14:00`).

Then I spotted a deal on brand-new **460W N-type TOPCon solar panels (`1762 × 1134 × 30 mm`) for £80 each**.

That raised a classic, surprisingly tricky engineering and financial question:

1. **Where** on my flat-roofed garage—squeezed in a narrow canyon between my two-storey house and two neighbouring houses—would two panels get the most sun?
2. **At what angle**, without turning `4 m²` of glass into a wind sail on a converted flat garage roof or breaking UK planning rules?
3. **Does solar even pay back** when you already have a `10 kWh` battery charging off-peak three times a day—or would it be better to spend effort on battery throughput or stick with battery-only?

Instead of guessing or paying for a commercial solar survey, I spent an afternoon collaborating with an AI coding agent to turn **a handful of smartphone photos, OpenStreetMap footprints, and Home Assistant power logs** into a calibrated 3D wireframe solar simulator, wind-load calculator, and financial model.

What surprised me most wasn't how fast the 3D web app came together—it was how **the data overturned our intuition three separate times**, ultimately cutting our estimated payback almost in half (from `~6 years` down to `~3.3 years`).

<!-- more -->

> **Watch the 3D Simulator in Action:** [Desktop Walkthrough Recording on YouTube (`youtu.be/qOxdAVJ46sI`)](https://youtu.be/qOxdAVJ46sI)

[![3D Wireframe Solar Panel Modeler Overview](/images/posts/2026-12-23_solar_01-wireframe-overview.png)](https://youtu.be/qOxdAVJ46sI)
*Interactive 3D wireframe scene with surrounding houses, geodesic trees, seasonal sun arcs, live shadows, and monthly yield breakdown — click the image to watch the YouTube demo.*

---

## Step 1: Turning Phone Photos & OpenStreetMap Into a Calibrated 3D Wireframe Model

I started by dropping six raw reference files into an empty workspace:

- 4 smartphone photos of the garage roof, front drive, rear garden, and neighbouring houses (taken on a sunny November day)
- 1 Google Maps 3D aerial screenshot and 1 Street View screenshot
- `panels.md` with the 460W panel datasheet

From those files alone, the agent reconstructed the local geometry without me even climbing up with a tape measure first:

1. **Exact coordinates & compass bearing:** The EXIF metadata inside the `.jpg` photos provided latitude, longitude (`~52.0°N` in Bedfordshire, UK), altitude (`~100 m`), and exact UTC timestamps (`10:38:20` and `15:08:46`).
2. **Building footprints:** Querying the OpenStreetMap API around the GPS coordinates pulled the exact building outlines, gaps, and street orientation (`60.2° ENE`, meaning the garage long axis runs `150.2° SSE`).
3. **Brick-course photogrammetry:** Standard UK metric bricks are `225 mm` long × `75 mm` high (including mortar). Counting bricks on the rear garage wall and cross-checking against a standard `7 ft` (`2.13 m`) garage door nailed the garage external dimensions to **`2.70 m` wide × `5.50 m` long × `2.65 m` high**, with a `~0.53 m` side-alley gap to the West neighbour and a `~1.30 m` protrusion past the rear wall of my house.
4. **3D Three.js Wireframe + Analytical Raytracer:** Rather than relying on rough shadow-map approximations, we built a Vite + Three.js interactive wireframe viewer backed by a fast analytical ray-triangle/ellipsoid raytracer (`src/solar/geometryRaytracer.js`). It models:
   - NOAA solar altitude & azimuth across the year
   - Bedfordshire PVGIS-calibrated UK monthly direct + diffuse irradiance
   - Sky View Factor (crucial in a narrow alley between two houses where walls block diffuse sky light even on cloudy UK days)
   - Half-cut TOPCon bypass-diode substring shading (6 independent substrings per panel)
   - Panel-on-panel self-shading and seasonal evergreen vs. deciduous tree transmittance

### The "Trust, But Verify" Shadow Check

Before trusting a single kilowatt-hour prediction, we added **Photo-Match camera presets** synced to the exact timestamps of my November site photos:

- **10:38 UTC (Sun Alt `16.4°`, Az `163.1°`):** The 3D model predicted direct sun hitting my upstairs window (matching the lens flare in the photo!) while the flat garage roof below was shaded by the house directly to the south.
- **15:08 UTC (Sun Alt `5.7°`, Az `226.6°`):** The model predicted direct sun on the upper half of the rear garage brick wall and a sharp shadow across the lower half cast by the West neighbour's single-storey rear extension—matching the real photo down to the brick course.

Once real-world shadows matched the 3D wireframe, we could trust the optimizer.

![Upstairs window shadow verification view at Nov 21 10:38 UTC](/images/posts/2026-12-23_solar_04-shadow-verification.png)
*Shadow-check camera matched to the upstairs side window at `10:38 UTC` on Nov 21 (`Sun Alt 16.5°, Az 163.1°`): the South rear neighbour casts low winter shade across both garage panels (`0% / 0%` direct sun), matching the real site photo.*

---

## Step 2: Surprise #1 — The Roof Heatmap & "Urban Canyon" Effect

Intuitively, on a narrow `2.70 m × 5.50 m` garage roof, most people place two landscape panels one behind the other along the length of the roof.

Running the 3D roof irradiance heatmap immediately showed why that was a mistake:

- The front half of the garage—sandwiched tightly between two 7.5 m tall two-storey houses—only receives **`~351 kWh/m²/yr`**.
- The rear `~1.3 m` of the garage that pokes out behind the main house wall receives **`~872 kWh/m²/yr`**—nearly **2.5× more sunlight**!

When the multi-strategy optimizer swept **1,011 candidate layouts** (tandem landscape, staggered landscape, tandem portrait, side-by-side portrait, and East–West A-frames):

- **Front-and-back Tandem Landscape (`35°`):** `~662–671 kWh/yr` (`-27%` shading loss)
- **Side-by-Side Portrait at the Rear (`35°`):** **`~769 kWh/yr`** (`-15.5%` shading loss, **0 kWh self-shading**)

Simply rotating the two panels into **side-by-side portrait at the sunny rear end of the roof** delivered **+15% (+100 kWh/yr) more electricity** for free.

![Garage roof annual irradiance heatmap and 2-panel placement optimizer](/images/posts/2026-12-23_solar_02-roof-heatmap-optimizer.png)
*Annual garage roof insolation heatmap (`351 kWh/m²` in the dark front canyon vs. `873 kWh/m²` at the sunny rear overhang) alongside the ranked optimizer results. Notice the translucent red `0.60 m` UK Permitted Development ceiling being breached at `35°` tilt (`1.09 m` high).*

---

## Step 3: Surprise #2 — Wind Sails, the UK `0.60 m` Planning Rule, and Tilted Frame Costs

At `35°` tilt, two `1.762 m` portrait panels rise **`1.09 m`** above the flat roof—creating a `4.0 m²` wind sail right at the highest wind-suction perimeter edge.

That surfaced two immediate UK constraints:

1. **UK Permitted Development (`0.60 m` Rule):** Under England's GPDO Schedule 2, Part 14, Class A, flat-roof domestic solar equipment cannot exceed **`0.60 m`** above the highest part of the flat roof without planning permission. For a `1.762 m` portrait panel on an `8 cm` base rail, the hard ceiling is **`~17°`** (`15°` sits cleanly at `0.54 m`).
2. **Timber Flat Roof Structural Limits:** Although the house was built in the **1960s**, the garage was **converted into an office about 10 years ago**—meaning the flat roof was upgraded under modern Building Regulations and is likely noticeably stronger than an original 1960s unheated garage roof. Even so, UK timber-joist flat roofs still have finite snow-plus-dead-load capacity (typically `~75 kg/m²` imposed snow/maintenance allowance). At `35°` with an open back, Eurocode EN 1991-1-4 wind uplift can easily demand **400–900+ kg of concrete ballast**—far too heavy to pile mid-span on any timber roof deck.

Running a tilt sweep (`0°` to `35°`) showed how flat the UK yield curve actually is here:

| Tilt (Side-by-Side Portrait at Rear) | Height Above Roof | Annual Yield | % of 35° Peak | UK `0.60 m` PD? |
|---:|---:|---:|---:|:---:|
| `0°` (Flat) | `0.08 m` | `619 kWh` | `80.5%` | Pass |
| `5°` | `0.23 m` | `650 kWh` | `84.5%` | Pass |
| **`15°`** | **`0.54 m`** | **`702 kWh`** | **`91.4%`** | **Pass** |
| `35°` | `1.09 m` | `769 kWh` | `100.0%` | Fail |

Because Bedfordshire gets ~55% diffuse light and the south neighbour blocks low winter sun anyway, dropping from `35°` to `15°` **cut the sail height in half** while keeping **`91.4%`** of the annual energy.

We even built a **Wind Load & 3D 48.3 mm Scaffold-Tube Frame Designer** into the app (using reclaimed galvanized scaffold tubes spanning wall-to-wall across the side brick walls, brick-wall tie-back flanges above the roof flashing, and `3 mm` black UV HDPE wind deflectors mounted tube-to-tube). It was rock-solid and engineering-grade—coming in at **`£295–£495`** for the frame alone.

![3D 48.3mm galvanized scaffold-tube frame in Ghost Panels X-ray mode](/images/posts/2026-12-23_solar_03-scaffold-frame-ghost.png)
*Close-up of the `15°` 48.3 mm galvanized scaffold-tube truss with **Ghost Panels (X-Ray)** enabled: shows the upper/lower cross-tubes, diagonal wind braces with amber swivel couplers, steel base plates on rubber pads, house brick-wall flanges, tube-to-tube HDPE wind deflectors, and the green `0.60 m` UK PD compliance pass (`0.54 m` peak height, only `39 kg` / 2 paving slabs of extra ballast).*

Then we checked the real electricity bill data, and the economics got even more interesting.

---

## Step 4: Surprise #3 — What Real Smart-Meter & Shelly CT Data Revealed

I exported my half-hourly smart-meter spreadsheet and 36+ hours of second-by-second **Home Assistant Shelly EM Gen4** CT clamp data (both Grid and EcoFlow Battery channels) and asked the agent to run the real numbers.

Four insights jumped straight out of the data:

1. **The battery was already doing ~75% of the work:** Once tuned, my EcoFlow shifted **97.6%** of daily import into off-peak slots (dropping average import rate from `26.95p/kWh` down to `16.32p/kWh`—already saving `~£350–£400/yr`).
2. **Don't spend money chasing `2.5 kW → 3.0 kW` discharge throughput:** I wondered if upgrading battery discharge power from `2.5 kW` to `3.0 kW` to catch appliance spikes would beat adding solar. Integrating the 5-second Shelly power trace proved the STREAM 5000 was already discharging up to **`2.46 kW`** and covering **`95.4%`** of all peak energy. Pushing to `3.0 kW` would only save **`~£7–£20/year`**!
3. **Solar is NOT worth `30.05p/kWh` when you have a time-of-use battery:** Because the battery already covers peak hours, daytime solar mostly displaces **future off-peak battery recharging**—*not* peak grid import. However, my Shelly logs measured an EcoFlow AC→DC→AC round-trip efficiency of **`~77–84%` (`~80%` midpoint)**, meaning off-peak battery power actually costs **`15.99p ÷ 0.80 ≈ 20.0p/kWh`**. Subtracting Sunday's `12:00–14:00` **FREE** window (which makes Sunday morning & midday solar worth `0p`!), the true blended value of solar on my tariff is **`~17.4p/kWh`**.
4. **Zero curtailment:** Even on an average June day, two 460W panels generate `~3.7 kWh` across the day—well inside my daytime load + `10 kWh` battery headroom.

---

## Step 5: The Flat-Mount Pivot (Cutting Payback From ~6 Years to ~3.3 Years)

Putting the real tariff math alongside the frame BOM revealed the final punchline:

- A **`15°` scaffold-tube + HDPE frame** (`£355–£495`) + panels (`£160`) + wiring (`£150`) = **`£665–£805` total**, saving **`~£120–£129/yr`** → **`5.2 – 6.2 year` payback**.
- Laying the panels **flat on the garage roof's existing `~2°` drainage slope** on two UC4 pressure-treated timber or recycled plastic rails (`£30–£50`), spaced rubber drainage pads, galvanized restraint straps to my house wall (above the flashing), `2–3` paving slabs over the alley brick wall, and `£5` solar frame drainage clips = **`£335–£400` total**, generating **`~623 kWh/yr`** and saving **`~£108/yr`** → **`3.1 – 3.7 year` payback (~28–32% tax-free annual return!)**.

Giving up just **`~£14/year`** in tilt yield saved **`~£350` upfront**—it would have taken **25 years** for the tilted frame to earn back its extra cost.

### Bonus Electrical Catch From Checking the Inverter Manual

I originally planned to wire the two panels in **parallel using Y-connectors** into a single PV input. Checking the **EcoFlow STREAM 5000** PV specs (`4` independent MPPT ports, each rated `15–60 V DC`, `32 A` max operating / `40 A` Isc, `1,250 W` max) highlighted a nice practical improvement:

- **Parallel via Y-connectors into 1 MPPT** (`~30.6 V, ~30 A` Imp) *does* stay within the `32 A / 60 V` port rating (unlike series, which at `73.5 V Voc` would exceed `60 V`), **but** pushing `30 A` down a single cable run needs heavy `6 mm²` cable + high-current Y-connectors and forces both panels to share one MPPT.
- **Using 2 of the STREAM 5000's 4 MPPT ports instead** (**Panel 1 → MPPT 1**, **Panel 2 → MPPT 2**) with two pairs of `4 mm²` UV solar cable through a single **4-pole (2-string) 32A rotary DC isolator** (routed through the brick wall below the fascia—never through the flat roof felt!) eliminates the Y-connectors, halves current per cable (`15 A` vs `30 A`, cutting cable heat/loss by **4×**), and gives each panel independent MPPT tracking when neighbouring walls shade one side of the roof.

---

## Step 6: Bonus Thought Experiment — What About a Professional MCS Main-Roof Install?

Seeing how small the `£108/yr` garage-roof return is in absolute cash naturally raised one more question: **what if I hired an MCS-certified installer to put solar panels professionally on my main house roof instead? Could a multi-thousand-pound install pay back in ~6 years?**

Running our actual unshaded main roof (`6.63 m × 5.08 m` sloped rafter length, `28°` pitch, completely above the garage canyon) through the exact same Bedfordshire solar model and UK 2026 market pricing produced a fascinating contrast:

### 1. Main Roof Generation Potential

- **Rear SSE Roof (`28°` pitch, `150°` SSE):** **`994 kWh/kWp/yr`** (nearly ideal UK orientation, zero canyon shading)
  - **10 panels** (2 rows × 5 portrait = `4.60 kWp`): **`~4,570 kWh/yr`**
  - **12 panels** (4 rows × 3 landscape = `5.52 kWp`): **`~5,490 kWh/yr`**
- **Front NNW Roof (`28°` pitch, `330°` NNW):** Still yields **`734 kWh/kWp/yr`** (`74%` of South at a shallow `28°` pitch!)
  - **20 panels dual-aspect (12 SSE + 8 NNW = `9.20 kWp`):** **`~8,180 kWh/yr`**

### 2. The MCS Superpower vs. the Existing-Battery Paradox

- **The catch:** Standard UK solar sales quotes claim 6–7 year paybacks by assuming self-consumed solar saves **`26p–28p/kWh`**. Because my EcoFlow battery already shifts `~95%` of peak usage to off-peak, self-consumed solar still only saves **`~17.4p/kWh`**.
- **The superpower:** Unlike DIY panels, an **MCS installation certificate** unlocks a **paid UK Smart Export Guarantee (SEG) export MPAN** (e.g., Good Energy Open SEG at **`15p/kWh`** without even switching my `100Green` import tariff, or `12–13p/kWh` standard flat export tariffs)—plus **0% UK VAT** on domestic solar installations (until March 2027), and zero need to buy another battery.

### 3. The 6-Year Payback Test (Solar-Only MCS Quotes, 0% VAT)

Assuming `~2,000–2,400 kWh/yr` self-consumed (`@ 17.4p/kWh`) and the rest exported (`@ 15p/kWh` SEG):

| Main Roof MCS Option (Panels + String Inverter Only) | Annual Output | Annual Value | National Quote | Sharp Local MCS Quote | Payback (National / Local) |
|---|---:|---:|---:|---:|---:|
| **10 panels SSE (`4.6 kWp`)** *(G98 3.68 kW inverter)* | `4,570 kWh` | **£734 / yr** | `£6,000–£7,200` | `£4,500–£5,000` | `8.2–9.8 yrs` / **`6.1–6.8 yrs`** |
| **12 panels SSE (`5.5 kWp`)** *(G99 5 kW inverter)* | `5,490 kWh` | **£873 / yr** | `£7,000–£8,200` | `£5,000–£5,500` | `8.0–9.4 yrs` / **`5.7–6.3 yrs`** |
| **20 panels SSE + NNW (`9.2 kWp`)** *(G99 6–8 kW inverter)* | `8,180 kWh` | **£1,285 / yr** | `£8,500–£10,000` | `£6,500–£7,400` | `6.6–7.8 yrs` / **`5.1–5.8 yrs`** |
| *DIY 2×460W Flat Garage (`0.92 kWp`)* | *`623 kWh`* | ***£108 / yr*** | — | ***£360 DIY*** | ***`3.3 yrs`*** |

**Verdict:** A typical national-installer quote (`£6,500–£8,500`) will **not** pay back in 6 years (`8–10 yrs` instead). However, shopping for a **sharp local independent MCS solar-only quote** and **filling the roof while scaffolding is already up** (`12` SSE panels at `~£5,000` or `20` dual-aspect panels at `~£6,800`) **does beat 6 years (`~5.3–5.8 yrs`)** and delivers **`£11,000–£18,000+` net return over 20 years** (even after budgeting for one inverter replacement around year 12).

### 4. Can the STREAM 5000 Inverter Handle a Main-Roof Array Directly?

At first glance, the STREAM 5000's `5,000 W` PV rating makes it tempting to wire a main-roof array straight into it and skip buying a string inverter. Checking the specs reveals **four bottlenecks**:

1. **`8-panel` (`3.68 kWp`) hard limit with 460W panels:** Because each of the 4 MPPT ports is capped at **`60 V DC`** (`32 A` operating / `40 A` Isc), you cannot wire even 2 panels in series (`73.5 V > 60 V`), and parallel maxes out at **2 panels per MPPT** (`30.1 A` Imp). That caps you at `4 × 2 = 8` panels, leaving roof space unused.
2. **Heavy low-voltage roof cabling:** Instead of one thin pair of `4 mm²` high-voltage cables (`~370 V @ 15 A`), `4 × 2P` low-voltage wiring forces **8 thick `6–10 mm²` cables** (`30 A` each!) down from a two-storey roof, plus 4× combiners/isolators and higher cable losses.
3. **`2.5 kW` continuous AC export ceiling:** Once the `10 kWh` battery hits 100% on sunny summer mornings, generation above `2.5 kW` gets clipped instead of exported at `15p/kWh`.
4. **MCS sign-off friction:** Most MCS installers will only certify a full roof array connected to a standard inverter they supply and warrant.

**The clean solution:** Let the MCS installer fit a standard **`~£600–£850` high-voltage `3.68–5.0 kW` string inverter** for the main roof and leave the **EcoFlow STREAM 5000 AC-coupled** on the house side. Your Shelly EM Gen4 CT clamp on the grid tail lets the STREAM 5000 automatically soak up surplus AC solar whenever the battery has space, while exporting full excess power at `15p/kWh` without clipping (the installer simply files a **G99** application since combined AC inverter capacity exceeds `3.68 kW`).

---

## How to Fork This 3D Solar Modeler & Adapt It to Your Own House Using an AI Agent

The entire 3D wireframe viewer, raytracer, roof heatmap, placement optimizer, and wind/frame calculator is open-source at **[github.com/rnwolf/solar-panels](https://github.com/rnwolf/solar-panels)** and cleanly data-driven: **every building, garage dimension, tree, GPS coordinate, and solar panel spec lives in a single file: [`src/data/siteConfig.js`](https://github.com/rnwolf/solar-panels/blob/main/src/data/siteConfig.js).**

You don't need to know Three.js or write 3D math from scratch—you can fork the repo and have your AI coding agent rebuild the 3D scene around your own house in ~15 minutes.

### 1. Fork & Run Locally

Fork [github.com/rnwolf/solar-panels](https://github.com/rnwolf/solar-panels) (or clone it directly):

```bash
git clone https://github.com/rnwolf/solar-panels.git
cd solar-panels
npm install
npm run dev
```

Open `http://localhost:5173` in your browser to see the default model working.

### 2. Gather Your Own Site Reference Pack (~10 Minutes)

Drop these files into the workspace root (they are gitignored by default via `*.jpg` / `*.png` so you won't accidentally commit personal photos or EXIF GPS data):

1. **4–6 Smartphone Photos** taken on a sunny day (keep EXIF GPS & timestamps intact!):
   - Front of your house + neighbouring houses
   - Rear of your house + target roof (garage, extension, or shed)
   - Looking across the target roof from an upstairs window (great for shadow verification!)
2. **1 Aerial / 3D Map Screenshot** (Google Maps 3D or Apple Maps) showing your house and immediate neighbours.
3. **`panels.md`:** Copy-paste the electrical & mechanical specs (`length`, `width`, `thickness`, `Wp`, `Voc`, `Imp`) of the solar panels you plan to buy.
4. *(Optional, for ROI & tariff payback)* **`electricity-tariff.md`** + a few days of half-hourly smart-meter CSV/XLSX data or Home Assistant power logs.

### 3. Copy-Paste Prompt for Your AI Coding Agent

Once your photos and notes are in the repo folder, open your AI coding agent (Antigravity, Claude Code, Cursor, Codex, etc.) in the project directory and run a prompt like this:

> **Prompt Template:**
>
> I forked this 3D wireframe solar modeler and want to replace the default house and neighbours with my own property.
>
> 1. Read `src/data/siteConfig.js` to understand the garage-local `(u, v)` coordinate system, building schema (`gable-u`, `gable-v`, `flat`, `shed-v`), tree schema, and `panelSpec`.
> 2. Inspect the site photos (`*.jpg`), aerial screenshots (`*.png`), and `panels.md` I added to the workspace root. Extract the GPS coordinates and timestamps from the photo EXIF data.
> 3. Fetch the OpenStreetMap building footprints around my GPS coordinates (via the OSM v0.6 map bbox API) to get exact building widths, depths, gaps, and street compass bearing (`streetBearingDeg`). Cross-check building heights, roof ridges, and target roof dimensions against the photos (e.g., counting UK brick courses at `225 × 75 mm` or known door/window heights).
> 4. Replace the default site, target roof, surrounding buildings, trees, and `panelSpec` in `src/data/siteConfig.js` with my property. Also update the two `photo-*` camera presets in `src/scene/sceneManager.js` to match the viewpoints and timestamps of my sunny-day photos so I can visually verify simulated shadows against my real photos.
> 5. Run a Node.js verification script to:
>    - Check simulated shadows at my exact photo timestamps against what is visible in my photos.
>    - Run `computeRoofHeatmap` and `optimizePanelPlacement` to find the top 5 layouts for my roof.
>    - Sweep tilt angles (`0°` to `35°`) comparing annual kWh, height vs. local planning limits, and wind uplift.
> 6. *(Optional)* Using `electricity-tariff.md` and my smart-meter / Home Assistant data, calculate the exact window-by-window annual savings and simple payback for tilted vs. flat mounting.

### 4. Fine-Tune With a Tape Measure in the Browser

You don't need to edit code once your agent updates `src/data/siteConfig.js`:

- Open the **Site** tab in the web app to tweak exact tape-measure roof width, length, height, neighbour ridge heights, or tree radii live—every change updates the 3D wireframe, roof heatmap, and optimizer immediately, and you can export your calibrated `site-config.json`.
- Use the **Photo-Match** camera buttons to confirm the simulated shadow edges match your real photos.
- Use the **Optimize** and **Wind & Frame** tabs to compare flat vs. tilted layouts before spending a penny on hardware.

---

## Key Takeaway

The biggest win from using an AI coding agent on a physical DIY project isn't just building a cool 3D visualization—it's being able to **chain photogrammetry, physics simulation, building regulations, wind engineering, and real smart-meter data together in one afternoon**. Without that loop, it would have been easy to either over-spend £450 on a heavy tilted frame that takes 6+ years to pay back, waste effort chasing a 500 W inverter throughput upgrade worth £10/year, or wire panels in a suboptimal orientation deep inside a shaded urban canyon.
