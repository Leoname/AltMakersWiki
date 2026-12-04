# 3D Printers

<figure markdown="span">
  ![3D printer setup](img/3d-printers/IMG_7960.jpg)
  <figcaption markdown="span">Left: [Prusa Core One](#prusa-core-one-plapetg), right: [Prusa XL](#prusa-xl-5t)</figcaption>
</figure>

---

We run Original Prusa FFF (filament) printers, each currently dedicated to a specific material family. We have ordered the INDX tool changer for 2 of the printers which will enable you to do multi material, multi color prints on 3 of the 4 printers that we have. Pick your printer by material first (PLA/PETG vs. flexible TPU vs. abrasive carbon-fiber/nylon composites need different machines), then by size (the XL's larger, multi-tool bed vs. the Core One's single-tool bed). All FFF machines currently run **0.4mm nozzles** and **Prusament-brand filament only** — see the [Prusa Slicer](#prusa-slicer) section below for why that matters and how to pick the right settings.

## Control Software

### Prusa Slicer

**Used for:** Slicing models for every printer at Alt-Makers, selecting the correct printer/nozzle/filament profile, and sending finished jobs to the shop's printers over Prusa Connect.
**Access:** Free — [download for Windows/macOS/Linux](https://www.prusa3d.com/page/prusaslicer_424/). 

**Getting your file in**

Import your **STL** or **STEP** file (File → Import). STEP files are tessellated into a mesh on import — if curved surfaces look faceted, increase the import resolution and re-import. If you're picking up a project you or someone else already sliced, `.3mf` project files preserve object placement, per-object settings, and multi-part/multi-material assignments, which STL/STEP alone don't.

**Choosing the right printer profile**

Each physical printer in the shop is a separate profile/preset in Prusa Slicer (e.g. _Prusa CORE One HF0.4 nozzle_, _Original Prusa XL - 5T Input Shaper 0.4 nozzle_ ) — pick the one that matches the machine and nozzle you're actually going to print on. All of them are currently configured for a **0.4mm nozzle**; if that ever changes on a given machine, the profile needs to be updated to match (extrusion width and layer height are both derived from nozzle size, so a mismatched profile will give bad results even if the file looks fine in the preview).

**Choosing the right filament profile**

We only stock **Prusament** filament so you can use PrusaSlicer's verified system profiles. See [Filaments](#filaments) for what's available, how to pick the matching profile, and how to change filament on the XL.

**Connecting to a printer over Prusa Connect**

Prusa Connect is the online Team platform that allows you to send files from Prusa Slicer directly to the printer.  In order to use Prusa Connect you need to [create an account](https://account.prusa3d.com/registration/?next=/o/authorize/%3Fresponse_type%3Dcode%26client_id%3DMRHTlZhZqkNrrQ6FUPtjyusAz8nc59ErHXP8XkS4%26code_challenge_method%3DS256%26code_challenge%3DA2O9kp_OBTmjtB5edzgJWueeOOzwY2DP6zk8dtBWQOw%26redirect_uri%3Dhttps%253A%252F%252Fconnect.prusa3d.com%252Flogin%252Fauth-callback%26scope%3Dbasic_info%2Buser_operations%2Bemail_lists%2Bopenid%2Bconnect%2Bemployee) with the same email as your Alt-Makers portal account.  After training we will send you an invite to join the Alt-Makers team.  Once you are a member of the team you can find our printers in Prusa Connect.  Do not start your print from home.  Even though you can see through the camera that the bed is clear, you are required to come in and go through the proper start proceedure to make sure that there is enough material loaded in the printer to complete your print and that everything is properly setup.  Starting your print completely remotely has too many risks that can cost you and/or the space money.

1. In Prusa Slicer, go to **File → Printer Settings**, and make sure the base printer profile matches the machine you're using. You can keep the standard System presets. You can make changes but please make sure you understand the changes you make before you assume that the printer will just run smoothly with whatever setting.
2. Under **Printers → Add/Remove printer**, go through the configuration wizard and choose _Prusa CORE One & One+ & One+ (Gen2) HF0.4 mm nozzle_ and _Original Prusa XL - 5T Input Shaper 0.4 mm nozzle_
3. This provides you with the correct settings for our printers so you can slice your design.  When you go to **Prusa Connect** You will see our actual printers: _Alt-MakersXL5_ and _PLA/PETG - CoreOne+_
4. Slice your model, then instead of exporting G-code to a file, choose **Send to Connect** and choose the correct printer. Confirm the send — the job uploads to Prusa Connect and appears in the printer's queue.
5. Walk to the printer and start the print from its touchscreen (or confirm it starts automatically, depending on the printer's settings).

!!! warning "Troubleshooting"
    - **"Could not connect" / test fails:** the printer is powered off or has failed to connect to the network, turn it off and on again
    - **Print sent but printer shows nothing:** it may still be loading — wait ~30 seconds. If nothing comes check the network connection in the touchscreen

**Resources**

- [PrusaSlicer download](https://www.prusa3d.com/page/prusaslicer_424/)
- [Prusa Connect and PrusaLink explained](https://help.prusa3d.com/article/prusa-connect-and-prusalink-explained_1)
- [Adding the printer to Prusa Connect](https://help.prusa3d.com/article/adding-the-printer-to-prusa-connect-core-one-mk4-s-mk3-9-s-mk3-5-s-xl-mini_1)

!!! note "Getting Started with Prusa Connect"
    Once you complete your training, ask the shop staff to add your email address to the Prusa user pool. You will receive an invitation email prompting you to sign in or create a Prusa account. After setting up your account, you will have access to the printers and can use them as described above. Once authenticated in your software you are ready to print.

## Safety

!!! danger "Required before first use"

- **PPE:** Burn awareness around hot nozzles/beds on all FFF machines (Core Ones, XL). 
- **Ventilation:** Materials like nylon and ABS/ASA off-gas more than PLA — we do not print ABS or ASA because of this, the nylon printer will have dedicated ventilation. 
- **Printing overnight is allowed, but make sure the light in the machine is shut off in the Control Menu in Prusa Connect**
- **Nozzle handling:** Don't touch the nozzle or bed shortly after a print finishes — both stay hot well after printing stops.

## Machines

### Prusa Core One (PLA/PETG)

**Location:** _Entrance, Left-hand side_
**Training required:** _yes_

**Overview**
A Prusa Core One — Prusa's enclosed, CoreXY FFF printer — dedicated to PLA and PETG. It uses the Nextruder hotend with an integrated loadcell sensor, which taps the bed to automatically set the first-layer height and mesh-level the bed before every print, so manual first-layer calibration generally isn't needed. This machine is the default choice for most general-purpose parts, prototypes, jigs, and anything that doesn't specifically need a flexible or engineering-grade material.

**Key Specifications**

| Spec | Value |
|---|---|
| Build volume | _250 x 220 x 270 mm_ |
| Materials supported | PLA, PETG (material provided, Prusament only) |
| Nozzle size | 0.4mm (standard brass/CHT nozzle) |
| Slicer | Prusa Slicer |

**Basic Operating Steps**

1. Turn the printer on from the back right side — look for the recessed red rocker switch above the power cable (flip to **I**).

    <figure markdown="span">
      ![Core One rear power switch and cable](img/3d-printers/IMG_7964-power-switch.jpg){ width="280" }
      <figcaption markdown="span">Core One power switch (back right)</figcaption>
    </figure>

2. Check the build plate — see [Build plates](#build-plates) for which sheet to use (**never PETG on smooth**).
 - Is the correct plate inserted?
 - Is the build plate clean? No left over material in the corner, no fingerprints.
 - Is the build plate properly inserted? Resting against the screws in the back, centered, name of the plate right-side up when you read it?
3. From the printer's touchscreen, change filament through the built-in wizard if needed (or skip if the loaded material is already what you want). Details and material choice: [Filaments](#filaments).
4. Slice your model in Prusa Slicer using the _Prusa CORE One HF0.4 nozzle_ printer profile and the correct Prusament filament profile, then send the job via Prusa Connect. (You will have be added to the Prusa Connect Team after training so you can access the printers).
5. Start the print from Prusa Connect or the touchscreen; the printer will home and run its automatic bed-leveling/first-layer calibration before printing starts — watch the first layer go down before walking away.
5. When the print finishes, let the bed cool before removing the part (PETG in particular can warp/stick if forced off while still warm), clear any brim/skirt debris.

**Manuals & Resources**

- [Prusa CORE One+ Knowledge Base](https://help.prusa3d.com/product/core-one-plus)


---

### Prusa Core One (TPU)

**Location:** _under the table, still needs to be setup_
**Training required:** _yes_

**Overview**
A second Core One, dedicated entirely to flexible filament (TPU). Flexible filament is kept on its own machine rather than shared with the PLA/PETG unit because TPU needs a very different, much slower/gentler extrusion setup (flexible filament will buckle or jam in a feed path tuned for rigid filament), and because leftover TPU residue in a hotend/extruder can cause problems when switching back to a rigid material. Once we have the INDX setup, instead of having a separate printer for TPU, we will simply have dedicated nozzles for only TPU.

**Key Specifications**

| Spec | Value |
|---|---|
| Build volume | _250 x 220 x 270 mm_ |
| Materials supported | TPU (material provided, Prusament only) |
| Nozzle size | 0.4mm |
| Slicer | Prusa Slicer |

**Basic Operating Steps**

Same as the PLA/PETG printer, just make sure that you choose TPU in Prusa Slicer when you are slicing your model.

**Manuals & Resources**

- [Prusa CORE One+ Knowledge Base](https://help.prusa3d.com/product/core-one-plus)

---

### Prusa Core One (Carbon Fiber/Nylon)

**Location:** _under the table, still needs to be setup_
**Training required:** _yes_

**Overview**
A third Core One, dedicated to carbon-fiber-filled and nylon filaments. Carbon-fiber-filled filament is highly abrasive and wears down a standard brass nozzle quickly, so this machine has a **hardened ruby nozzle** rather than the standard brass one — that's the main reason it's kept as its own dedicated machine rather than a swap-in profile on the PLA/PETG unit. Nylon is also hygroscopic (absorbs moisture from the air) and needs to be kept dry and printed promptly once opened. Nylon is kept in a dedicated dry box.  Please do not open the box, the material will be feed directly from the box and a member of staff will replace it when needed.

**Key Specifications**

| Spec | Value |
|---|---|
| Build volume | _250 x 220 x 270 mm_ |
| Materials supported | Carbon-fiber-filled composites, Nylon (material provided) |
| Nozzle | 0.4mm, hardened/wear-resistant |
| Slicer | Prusa Slicer |

**Basic Operating Steps**

1. will be completed once the printer is set up

**Manuals & Resources**

- [Prusa CORE One+ Knowledge Base](https://help.prusa3d.com/product/core-one-plus)

---

### Prusa XL - 5T 

**Location:** _Entrance Right-side_
**Training required:** _yes_

**Overview**
The Prusa XL is a larger, CoreXY printer that supports **5 independent tool heads** on the same gantry, each with its own Nextruder (loadcell-based auto bed leveling/first-layer calibration) and its own 0.4mm nozzle. Because each tool has its own dedicated hot end, you can assign different materials to different tools without cross-contamination and, for jobs where the parts/zones don't touch, without needing a purge tower — this makes it well suited to larger single parts, batches of multiple parts in one job (optionally in different materials/colors per part), or anything too big for a Core One's bed. Use the XL over a Core One primarily for size, or for jobs that benefit from multiple tools in one run.

**Key Specifications**

| Spec | Value |
|---|---|
| Build volume | 360 x 360 x 360 mm |
| Tool heads | Up to 5 independent tool heads, automatic tool-change on the CoreXY gantry |
| Materials supported | _PLA and PETG (material provided, Prusament only)_ |
| Nozzle size | 0.4mm per tool head |
| Slicer | Prusa Slicer |

**Basic Operating Steps**

1. Turn the printer on from the back right side — look for the red rocker switch under the power cable at the rear base (flip to **I**).

    <figure markdown="span">
      ![Prusa XL rear power switch and cable](img/3d-printers/IMG_7963-power-switch.jpg){ width="280" }
      <figcaption markdown="span">Prusa XL power switch (back right, under the power cable)</figcaption>
    </figure>

2. Check the build plate — see [Build plates](#build-plates) for which sheet to use (**never PETG on smooth**).
 - Is the correct plate inserted?
 - Is the build plate clean? No left over material in the corner, no fingerprints.
 - Is the build plate properly inserted? Resting against the screws in the back, centered, name of the plate right-side up when you read it?
3. Change filament if needed via the touchscreen wizard — see [Changing filament (Prusa XL)](#changing-filament-prusa-xl) for the numbered ports (tools 1–3 left, 4–5 right) and menu photos. Skip this if the loaded material is already what you want.
4. Slice your model in Prusa Slicer using the _Original Prusa XL - 5T Input Shaper 0.4 nozzle_ printer profile and the correct Prusament filament profile, then send the job via Prusa Connect. (You will have be added to the Prusa Connect Team after training so you can access the printers).
5. Start the print from Prusa Connect or the touchscreen; the printer will home and run its automatic bed-leveling/first-layer calibration before printing starts — watch the first layer go down before walking away.
5. When the print finishes, let the bed cool before removing the part (PETG in particular can warp/stick if forced off while still warm), clear any brim/skirt debris.

**Manuals & Resources**

- [Using the printer — Original Prusa XL (Knowledge Base)](https://help.prusa3d.com/product/xl/using-the-printer_202)
- [Tools Mapping and Filament Mapping (XL, MMU3)](https://help.prusa3d.com/article/tools-mapping-and-filament-mapping-xl-mmu3_732461)

---

## Filaments

We stock **Prusament** filament only — PrusaSlicer ships with verified, pre-tuned profiles for it (temperatures, cooling, flow, retraction), which is how we get consistent prints without hand-tuning. Do not bring third-party filament for the shop printers.

### What's available

The everyday stock is **PLA**, **PETG**, and **TPU**. Spools live in sealed waterproof tubs near the printers so they stay dry. Need a different color, or not sure which material fits your part? Ask in **`#machine-3d-printing`** on Discord or come to office hours.

<figure markdown="span">
  ![PLA filament stored in waterproof tubs](img/3d-printers/IMG_7965-filament-storage.jpg){ width="360" }
  <figcaption markdown="span">Filament storage — keep tubs closed when you're done</figcaption>
</figure>

| Material | What it is | Good for | Prusa guide |
|---|---|---|---|
| **PLA** | Plant-based polyester; easiest to print, low warp, good detail | Prototypes, detailed models, most general parts | [PLA](https://help.prusa3d.com/article/pla_2062) |
| **PETG** | Tough glycol-modified PET; stronger and more heat/water resistant than PLA | Mechanical parts, holders, outdoor-ish use below ~80 °C | [PETG](https://help.prusa3d.com/article/petg_2059) |
| **TPU** | Flexible elastomer (we stock Prusament TPU 95A); slower/trickier to print | Soft, bendable parts — use the dedicated TPU Core One | [TPU 95A](https://help.prusa3d.com/article/prusament-tpu-95a-material-guide_899653) · [Flexible materials](https://help.prusa3d.com/article/flexible-materials_2057) |

Compare materials side-by-side in Prusa's [Filament Material Guide](https://help.prusa3d.com/filament-material-guide). Nylon / carbon-fiber blends are reserved for the dedicated CF/Nylon Core One once that machine is set up — not part of the everyday open stock.

### Build plates

Match the spring-steel sheet to your filament before you start. The tab on each sheet says which kind it is (**smooth**, **textured**, or **satin**).

Different surfaces grip filament differently: **smooth PEI** holds very hard (great for PLA, too aggressive for PETG), **textured** releases more easily (safer for PETG; PLA may need a clean sheet or a switch to smooth if the first layer won't stick), and **satin** sits in between so either material usually works.

<figure markdown="span">
  ![Prusa smooth, textured, and satin build plates stacked](img/3d-printers/IMG_7962-build-plates.jpg){ width="420" }
  <figcaption markdown="span">Smooth (top), textured (middle), satin (bottom)</figcaption>
</figure>

| Plate | Use for | Don't |
|---|---|---|
| **Smooth** | **PLA** | **Never put PETG on the smooth plate** — it can bond so hard it damages the PEI when you remove the part |
| **Textured** | **PETG** (best); PLA can work | Prefer smooth for PLA if adhesion is weak |
| **Satin** | **PLA or PETG** (happy medium) | — |

!!! warning "PETG on smooth = ruined plate"
    **PETG must not go on the smooth PEI sheet.** It sticks harder than PLA and can tear the coating when you flex the sheet. Use textured or satin for PETG. PLA is fine on smooth (preferred) or satin. Prusa says the same: PETG on smooth PEI can damage the sheet ([PETG](https://help.prusa3d.com/article/petg_2059), [Smooth steel sheet](https://help.prusa3d.com/article/smooth-steel-sheet_196550)).

**Prusa references**

- [Flexible steel sheets (overview)](https://help.prusa3d.com/article/flexible-steel-sheets-guidepost_2195)
- [Smooth steel sheet](https://help.prusa3d.com/article/smooth-steel-sheet_196550) — strong adhesion; PETG/TPU can damage it
- [Textured steel sheet](https://help.prusa3d.com/article/textured-steel-sheet_196534) — preferred for PETG and flex
- [Satin steel sheet](https://help.prusa3d.com/article/satin-steel-sheet_196526) — middle ground for PLA and PETG
- [PLA](https://help.prusa3d.com/article/pla_2062) · [PETG](https://help.prusa3d.com/article/petg_2059) · [Filament Material Guide](https://help.prusa3d.com/filament-material-guide) (sheet compatibility table)

### Use the official Prusament profiles

In PrusaSlicer, open the **Filament** dropdown and pick the matching **Prusament** system preset for the material (and printer/tool) you're actually using — e.g. _Prusament PLA_, _Prusament PETG_, _Prusament TPU_. Prefer the locked system presets over generic or custom ones.

<figure markdown="span">
  ![PrusaSlicer filament dropdown showing Prusament system presets](img/3d-printers/prusa-slicer-filament-profile.jpg)
  <figcaption markdown="span">Select the official Prusament system profile that matches the loaded filament</figcaption>
</figure>

!!! warning "Wrong profile = bad prints"
    If you accidentally choose the wrong printing/filament profile for the filament that's loaded, you'll run into issues (poor adhesion, stringing, under/over-extrusion, or worse). Always double-check the filament preset matches what's on the machine before you slice.

### Changing filament (Prusa XL)

The XL is the fiddly one: **five tools**, each with its own spool. Tools **1–3** feed from the left, tools **4–5** from the right. The numbered insert points on the filament guide blocks match the tool numbers in the slicer and on the touchscreen — load the wrong port and the wrong material/color will print.

<figure markdown="span">
  ![XL filament guide for tools 1 and 2 with spools](img/3d-printers/IMG_7971-xl-tools-1-2.jpg){ width="320" }
  <figcaption markdown="span">Tools **1–2** (left side) — numbered ports on the guide block</figcaption>
</figure>

<figure markdown="span">
  ![XL filament guide for tools 4 and 5](img/3d-printers/IMG_7972-xl-tools-4-5.jpg){ width="320" }
  <figcaption markdown="span">Tools **4–5** (right side)</figcaption>
</figure>

!!! tip "Follow these steps in order"
    On the XL touchscreen, work through the filament change in this order — don't skip ahead.

1. Open **Filament** from the main menu.

    <figure markdown="span">
      ![XL touchscreen main menu with Filament selected](img/3d-printers/IMG_7967-xl-filament-menu.jpg){ width="360" }
      <figcaption markdown="span">Main menu → **Filament**</figcaption>
    </figure>

2. Check **Loaded Filaments** (which material/nozzle each tool thinks it has).

    <figure markdown="span">
      ![XL Loaded Filaments list for tools 1–5](img/3d-printers/IMG_7970-xl-loaded-filaments.jpg){ width="360" }
      <figcaption markdown="span">Confirm each tool's loaded material before you change anything</figcaption>
    </figure>

3. Use **Load / Unload / Change** for the tool you need — the wizard preheats and purges for you.

Core Ones are simpler: use the built-in filament wizard on the touchscreen (same idea, one tool). Skip the change if the material already on the machine is what you want.

### Recycling scrap

Failed prints, brims, skirts, and support material go in the labeled recycling bins by material — **PLA** and **PETG** are separate. Mix them and the batch is harder/impossible to recycle.

<figure markdown="span">
  ![PLA and PETG recycling bins under the printers](img/3d-printers/IMG_7966-recycling-bins.jpg){ width="360" }
  <figcaption markdown="span">Segregate scrap by material — don't mix PLA and PETG</figcaption>
</figure>

## Design Software

### Fusion (Design/CAD)

**Used for:** 3D modeling prior to slicing.
**Access:** _fusion for personal use is free and allows you to use the full functionality of CAD as long as only 10 models are active at one time_

**Basic Workflow**
Model your part, then export it using the Utilites menu: MAKE -> 3D Print
In the 3D Print Dialogue, choose the following:
- Preparation Type: Print Utility
- Application: Prusa Slicer
- Object: _chose the object from your design that you want to print_
- Format: STL (Binary)
- Unit Type: _same as whatever you modeled, most likely millimeter_

**Resources**

- Youtube tutorials: Learn Autodesk Fusion in 30 Days https://www.youtube.com/watch?v=4G2E_DqQteM (great tutorials, you will understand everything that you need 99% of the time in the first 5 tutorials, but the other 25 are also great as you get more advanced)

#### Connect Fusion to an AI assistant with MCP

!!! Using an AI agent to create your 3D model is not an all knowing replacement for design knowledge and understanding of how our tools at the makerspace work!  Alt-Makers accepts no responsibility for failed 3D prints as a result of impossible designs created by AI.  Be especially careful when using the CNC!  You as the trained member are responsible for any toolpath that is run on our machine.  If an AI generated toolpath damages the machine the member running that toolpath is considered responsible and will be required to pay for any resultant damages.

MCP (Model Context Protocol) lets an AI assistant use tools in another application. With Fusion's local MCP server, any assistant that supports MCP can inspect a design, help modify geometry, and export parts.

This is an optional design workflow. It does not replace measuring your components, checking the model, or following the makerspace's printing procedures.

!!! warning "Your design leaves your computer"
    The Fusion MCP server runs locally, but anything it returns to a cloud-based AI assistant is processed by that provider. Only use designs you're allowed to share.

**1. Enable the server in Fusion**

1. Open Fusion and leave it running. The server only works while Fusion is open.
2. Go to **Preferences → General → API**.
3. Enable **Fusion MCP Server (runs locally on this device)**.
4. Note the server address. The default is:

```text
http://127.0.0.1:27182/mcp
```

If you change the port in Fusion, use the same port in your AI application. This guide uses the **local Fusion MCP server**, not the separate cloud-based Fusion Data MCP service. See [Autodesk's setup instructions](https://help.autodesk.com/cloudhelp/ENU/ADSKMCP-FusionDesktopMcp/files/ADSKMCP_FusionDesktopMcp_connecting_to_the_fusion_mcp_server_html.html).

**2. Add the server to your AI assistant**

Any assistant or editor that supports MCP over **HTTP** (sometimes called "Streamable HTTP") can connect. In its MCP or connector settings, add a new server with:

- **Name:** anything you like, for example `autodesk-fusion`
- **Type / transport:** HTTP
- **URL:** `http://127.0.0.1:27182/mcp`

Examples for common tools:

| Tool | How to add it |
|---|---|
| **Claude Desktop** | Settings → Connectors → Add → Browse connectors, search for **Autodesk Fusion** and install it |
| **Claude Code** | `claude mcp add --transport http autodesk-fusion http://127.0.0.1:27182/mcp` |
| **Codex CLI** | `codex mcp add autodesk-fusion --url http://127.0.0.1:27182/mcp` |
| **Cursor** | Settings → Tools & MCP → Add Custom MCP, or edit `~/.cursor/mcp.json` (see below) |
| **VS Code** | Command Palette → **MCP: Add Server** → HTTP, then enter the URL |

Most tools that use a JSON config file (Cursor and many others) expect this format:

```json
{
  "mcpServers": {
    "autodesk-fusion": {
      "url": "http://127.0.0.1:27182/mcp"
    }
  }
}
```

VS Code uses a different format in `.vscode/mcp.json`. It ignores the block above without showing an error:

```json
{
  "servers": {
    "autodesk-fusion": {
      "type": "http",
      "url": "http://127.0.0.1:27182/mcp"
    }
  }
}
```

If you add the server to a config file that already has other entries, merge it into the existing list instead of replacing the file.

**3. Check the connection**

Restart or reload your AI assistant, then look for the Fusion tools in its MCP or connector list. Ask it something simple, such as "What components are in my open Fusion design?"

**Troubleshooting**

If the tools can't connect, check that Fusion is running, the MCP server is enabled, and both applications use the same port. Then reload the AI assistant. See [Autodesk's troubleshooting guide](https://help.autodesk.com/cloudhelp/ENU/ADSKMCP-FusionDesktopMcp/files/ADSKMCP_FusionDesktopMcp_troubleshooting_html.html).

---

### SolidWorks

**Used for:** 3D modeling prior to slicing, especially for more mechanical/engineering parts.
**Access:** _We have a makerspace license.  Ask us if you are interested and we can provide you access.  Solidworks works either online or natively on Windows devices._

**Basic Workflow**
Model your part, then export **STL** (mesh, universal) or **STEP** (precise solid, natively importable in Prusa Slicer since 2.5) depending on whether you need to keep editing dimensions later.
Solidworks is used and has been used for decades in Engineering CAD.  For this reason it is very powerful, but can be less intuitive when you are starting out

**Resources**

- Portal: https://eu1-makers.iam.3dexperience.3ds.com/login?serverId=FRONT_0_8089&service=https%3A//eu1-makers-ifwe.3dexperience.3ds.com/

---

## FAQ

**Q: Which printer should I use for my part?**
A: Start from the material you need: PLA or PETG → Core One (PLA/PETG); flexible parts → Core One (TPU); carbon-fiber-reinforced or nylon parts → Core One (CF/Nylon); a part too large for a Core One's bed, or a job with multiple parts/materials in one run → Prusa XL.

**Q: Do I need to bring my own filament/material?**
A: No — see [Filaments](#filaments). Shop printers run Prusament only; request other colors in `#machine-3d-printing` or at office hours. 

**Q: How do I reserve print time?**
A: There is no "reservation". Instead there is a print queue.  If someone is using the printer, upload your print to the queue and once the printer is set to ready the next print in the queue can be started.

**Q: What should I do if the nozzle gets clogged?**
A: Prusa printers have a filament sensor that automatically pauses the print if a clog or extrusion issue occurs. Please do not attempt to fix the nozzle yourself—instead, report the issue in the #report-a-problem channel on our Discord server so a staff member can assist.

**Q: My print will not stick to the bed. How do I fix it?**
A: Bed adhesion issues are usually caused by print settings or sheet selection. Please try the following:

1. Verify Filament Settings: Double-check that your slicer settings match your loaded filament.
2. Choose the Right Sheet: If printing PLA on a textured sheet, switch to a smooth sheet for better adhesion.
3. Enable a Brim: For models with small contact areas or large flat footprints, add a brim in your slicer settings.
4. Check Community Reports: Check the Discord server to see if a specific printer has been flagged for issues.

Printer calibration (including bed leveling) is performed regularly by shop staff, so please do not re-calibrate on your own and raise the issue in #report-a-problem.
