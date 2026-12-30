# Schuko (Type F) Pass-Through Grounding Tap — KiCad Schematic

## The Idea

This repository contains a simple **KiCad schematic** illustrating a conceptual pass-through Schuko (Euro-3 / Type F) adapter with an external **Protective Earth (PE / GND)** tap.

The original idea came from a practical networking need: grounding a metal-chassis device (such as a **network switch** experiencing static buildup or lacking a grounded power cord) by connecting its chassis ground screw directly to a **real, already-grounded wall outlet**—without losing the socket on the power strip.

> **Status:** Concept / Educational drawing only. This is **not** a commercial product, **not** CE-certified, and **not** recommended to build unless you understand 230V AC mains safety and local electrical codes.

---

## Understanding the Schematic

The schematic shows a male Schuko plug (`Euro-3 plug M`) passing through to a female Schuko socket (`Euro-3 plug F`), with a branch tapped off the ground pin (`Ground pin`).

### Pin Naming & Standard Labels
In the current KiCad drawing, generic placeholder labels are used. If you adapt or recreate this schematic, use standard European mains terminology:

| Current Label in Drawing | Standard EU Label | Description | Standard Wire Color |
| :--- | :--- | :--- | :--- |
| **`1`** | **`L`** | Live / Line (230V AC) | Brown |
| **`2`** | **`N`** | Neutral | Blue |
| **`GND`** | **`PE`** | Protective Earth (Safety Ground) | Green / Yellow |

*(Note: `GND` is normally used for low-voltage DC circuits. For 230V AC mains power, `PE` is the correct standard term.)*

### Resistor vs. Direct Connection
* **No Resistor (Direct PE Tap):** Required **only** when bonding a metal equipment chassis (like a network switch's ground screw) to a true, verified Protective Earth (`PE`). Never put a resistor in a safety earth path for 230V fault protection—if a fault occurs, current must flow freely so the breaker/RCD trips immediately.
* **1 MΩ Resistor (ESD Only):** Only used for **human contact** / anti-static (ESD) wrist straps or mats to limit fault current. An ESD resistor **will not** safely ground mains-powered equipment or a power strip.

---

## ⚠️ Critical Safety Warnings & Disclaimers

### 1. Not CE Certified / Not a Safe Commercial Design
* **No CE Marking:** This design has **no CE certification**, has not been tested under the EU Low Voltage Directive (LVD) or General Product Safety Regulation (GPSR), and must **never** be sold, distributed, or used in commercial/workplace environments.
* **Mechanical & Strain Relief Hazard:** Routing a separate thin external wire out of a standard 230V plug/inline socket housing compromises the enclosure seal and strain relief. If the external wire is tugged, it can pull loose inside the housing and expose live 230V conductors (`L` / `N`).

### 2. Intended Use Only — Not for Human Contact
* This concept is **strictly** for bonding an equipment chassis (e.g., a network switch ground screw) that is **designed to be grounded** to dissipate static electricity.
* It is **NOT** designed for human contact, ESD wrist straps, anti-static mats, or body-grounding ("earthing") products.

### 3. NEVER Use to "Ground" an Ungrounded Outlet
* **Do NOT** plug this into an ungrounded wall outlet expecting it to create a ground.
* **Do NOT** connect the external ground wire to a **central heating radiator (CV-radiator)**, water pipe, or gas pipe.
  * In many buildings (including under Dutch **NEN 1010** regulations), this is **illegal and potentially lethal**. Modern plumbing and heating systems often contain plastic pipes or insulated joints. If a fault occurs, connecting an appliance or power strip to a radiator can put **230V AC across the entire heating system**, creating a fatal shock hazard for anyone touching a radiator.

### 4. Ground Loops & Existing Grounding
* If your network switch already uses a grounded 3-pin power cable (Schuko / C13), it is already grounded. Adding a second external ground wire can create a **ground loop**, which may cause hum or interference on connected equipment.

---

## Safer Alternatives

Instead of building a custom 230V pass-through adapter, consider these much safer options:

1. **Earth-Only Plug (Plastic Dummy Pins):** If you have a spare socket on a grounded power strip, use a plug where the `L` and `N` pins are **non-conductive plastic** (or left completely disconnected inside a rewireable plug) and only the `PE` clip is wired. This removes the risk of modifying a live 230V pass-through line.
2. **Commercial ESD Earthing Plug:** For anti-static wrist straps or mats, buy a ready-made, certified **Schuko ESD earthing plug** with a built-in **1 MΩ safety resistor** and no pass-through socket.
3. **Properly Wired Outlet:** If you have an ungrounded wall outlet, hire a qualified electrician to pull a proper `2.5 mm²` green/yellow `PE` wire from the main distribution box (*meterkast*) and install a grounded outlet.

---

## Legal Disclaimer

This project is provided **"as is"** for **educational and documentation purposes only**. Working with 230V AC mains electricity carries a serious risk of **electric shock, fire, property damage, and death**. The author assumes no responsibility or liability for any injury, damage, or loss resulting from the use, modification, or reproduction of this schematic. Always follow your local electrical codes (such as NEN 1010 in the Netherlands) and consult a certified electrician when working with mains power.
