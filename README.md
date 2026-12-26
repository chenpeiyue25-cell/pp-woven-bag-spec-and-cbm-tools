# Custom Laminated PP Woven Bag Technical Spec, Carton CBM & Lead-Time Reference

Open-source, non-promotional engineering reference and machine-readable specification tables for retail, grocery, distributor, and trade-show procurement teams specifying **BOPP-laminated polypropylene (PP) woven bags**.

Maintained by [Modawoven](https://modawoven.com/) (Longgang, Wenzhou, China) — B2B specialists in custom laminated PP woven shopping bags, foldable pocket totes, and fixed-date event bags.

> **Interactive Web Tools (Free · No Signup · Zero Unit-Price Popups):**
> - **Carton CBM & Bag Weight Estimator:** https://modawoven.com/bag-cbm-landed-cost-calculator/
> - **Fixed-Date Event Bag Lead-Time & Cutoff Planner:** https://modawoven.com/event-bag-lead-time-calculator/

---

## 1. Base Woven GSM vs. Finished BOPP-Laminated GSM

A standard laminated PP woven bag combines raw woven polypropylene cloth, an extruded PP bonding coat, and reverse-printed **standard BOPP lamination** (adding roughly **30 GSM** to the base cloth). Always write both numbers in RFQs (`[Base GSM] base / [Finished GSM] finished`) to ensure apples-to-apples quote comparisons.

| Raw Woven PP Base | Finished Laminated Total | Typical Commercial Application | Bounded Applicability & Limits |
| :--- | :--- | :--- | :--- |
| **70 GSM** | **100 GSM** | Compact pocket-foldable totes (`15 × 15 cm` folded), lightweight handouts | Prioritize foldability & low carton CBM; not rated for `15 kg` heavy box grocery loads |
| **90 GSM** | **120 GSM** | Standard promotional totes, foldable grocery totes (`100–120 GSM`) | Verify base fabric is truly `90 GSM` rather than heavier coating over lighter weave |
| **100 GSM** | **130 GSM** | Upright retail shoppers, everyday multi-trip grocery bags | Pair with Full Box Gusset for upright checkout packing |
| **110 GSM** | **140 GSM** | Heavy-duty supermarket "Bags for Life" & wholesale club totes | Rated up to **`15 kg`** when built as Full Box Gusset with **X-box cross-stitched** webbing handles |

---

## 2. Commercial Bag Structures & Handle Specifications

- **Two Commercial Structures Only:**
  1. **Bottom Gusset Only (Flat Side):** Front and back panels meet at the side seams with depth folded at the bottom; packs flatter per export carton for apparel, catalogs, and slim retail bags.
  2. **Full Box Gusset (Bottom + Side Gussets):** Dedicated side panels allow the bag to stand upright independently at grocery and retail checkouts.
- **Webbing & Reinforcement:**
  - Materials: **PP**, **Jacquard**, or **Nylon** webbing (optional custom logo-printed webbing)
  - Standard lengths (2 straps per bag): **`66 cm`** (hand carry) or **`70 cm`** (over-the-shoulder carry)
  - Reinforcement: Optional **X-box cross-stitching** extending `3–4 cm` below the top hem (keep critical logos and `2.5–3.0 cm` QR codes at least **`5–6 cm`** below the top hem)
- **Print & Tooling:**
  - Full-color reverse-printed **rotogravure** with standard BOPP lamination starting from **`1,000` pieces per design** (small-run print setup itemized on `1,000–3,000` pc runs)
  - Engraved **copper rotogravure cylinders** are reused with no new plate fee on unchanged reorders; unfolded flat-sheet repeat **`> 1.0 m`** triggers oversized cylinder pricing tiers

---

## 3. Export Master-Carton CBM & Volumetric Weight Formulas

Because folded laminated woven bags are cube-sensitive cargo, verify master-carton dimensions (`L × W × H` in cm) and piece count (`12–18 kg` typical gross carton ceiling) before locking air or ocean freight:

```text
Total Cartons            = ceil(Order Quantity / Pieces per Carton)
Total Shipment CBM (m^3) = (Carton_L_cm * Carton_W_cm * Carton_H_cm) / 1,000,000 * Total Cartons

Air Volumetric Weight (kg)     = (Carton_L_cm * Carton_W_cm * Carton_H_cm) / 6,000 * Total Cartons
Express Volumetric Weight (kg) = (Carton_L_cm * Carton_W_cm * Carton_H_cm) / 5,000 * Total Cartons
Chargeable Weight (kg)         = max(Actual Gross Weight kg, Volumetric Weight kg)
```

Typical container volume planning ranges:
- **Sea LCL:** `1–14 CBM` (~`35–50 days` door-to-door, route-dependent)
- **Sea FCL `20' GP`:** `~25–28 CBM` (~`30–45 days`)
- **Sea FCL `40' HQ`:** `~62–68 CBM` (~`30–45 days`)
- **Commercial Air Freight:** `~8–14 days` (billed on chargeable weight)

---

## 4. Fixed-Date Reverse Lead-Time Planning Framework

Work backward from the **warehouse or convention-center advance-receiving cutoff** (typically `7–10 days` before event move-in):

| Milestone | Typical Window | Operational Boundary |
| :--- | :--- | :--- |
| **Digital Pre-Press Proof** | **12 hours** (free) | Requires vector `.AI/.EPS/.PDF` or `300 DPI` CMYK files |
| **Physical Pre-Production Sample** | **7–10 days** + ~5 days courier | Quoted per design (non-refundable & not deductible from bulk) |
| **Bulk Production & Factory AQL** | **25–35 days** after golden-sample approval | Excludes international transit and destination customs clearance |
| **Per-Order Compliance & Inspection** | **+3 days** (`SGS`/`QIMA`) or **+7 days** (per-order lab test) | Zero standing certificates; **EU REACH** & **California Prop 65** arranged per production lot |
| **International Transit & Buffer** | Sea `30–50d` / Air `8–14d` + `7–10d` receiving buffer | `T/T` & `L/C`; `FOB / CIF / DDP` (buyer covers duties/customs unless `DDP` is agreed in writing) |

> **Food-Contact Note:** Polypropylene itself is generally recognized as suitable for food contact, but compliance depends on virgin material, food-grade inks and coatings, and per-order test reports.

---

## 5. Repository Structure

- `README.md` — Engineering specification, carton CBM formulas, and reverse lead-time calendar reference
- `specs/pp-woven-bag-reference-specs.json` — Machine-readable JSON dataset for procurement scripts, ERP templates, and quoting checklists
- `LICENSE` — MIT License

## Reference Links
- Main Website: https://modawoven.com/
- Spec & Carton CBM Calculator: https://modawoven.com/bag-cbm-landed-cost-calculator/
- Event Bag Lead-Time Calculator: https://modawoven.com/event-bag-lead-time-calculator/
- Contact: `sales@modawoven.com`
