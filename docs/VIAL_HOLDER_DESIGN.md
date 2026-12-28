# Insulated Vial Holder Design (Part B)

While the clinic fridge and standard vaccine carriers protect vials during storage and bulk transport, frontline health workers often hold an open vial directly in hand between houses. **Part B** of Cold_Trust closes that **last-meter unprotected gap** without modifying the vaccine vial or its dropper.

![Part B Insulated Vial Holder](../assets/vial_holder_diagram.png)

## 1. Layered Thermal Architecture

| Layer | Component | Engineering Function |
| :---: | :--- | :--- |
| **1** | **White reflective outer shell** | Reflects direct sunlight to reduce radiative heat gain (e.g., PETG, ~80 g for 3D-printed prototype) |
| **2** | **Foam insulation (10–15 mm)** | Lowers overall heat-transfer coefficient `U` in `Q = U × A × ΔT` |
| **3** | **Cooling ring (water ice or PCM)** | Absorbs incoming heat at a steady phase-change temperature (water ice absorbs ~334 kJ/kg while melting) |
| **4** | **Foil liner** | Spreads cold uniformly around the vial cavity |
| **5** | **Snug vial seat with side viewing window** | Holds one vial securely while keeping the Vaccine Vial Monitor (VVM) label continuously readable |
| **6** | **Insulated cap with gasket** | Seals the neck against warm ambient air convection |

> **Design Note:** Insulation alone only *slows* warming. Combining insulation with a melting cooling ring (ice or phase-change material) actively absorbs heat so the vial remains buffered inside the safe temperature window longer.

## 2. Heat-Transfer Principle

$$Q = U \times A \times \Delta T$$

- Lowering **`U`** (10–15 mm foam + white reflective shell) slows conductive and radiative heat ingress.
- Minimizing **`A`** (sized snugly to a single vial rather than a bulk carrier) reduces surface area exposed to ambient air.
- Adding a **phase-change cooling ring** introduces latent heat capacity at a steady temperature plateau.

## 3. Estimated Prototype Cost

| Metric | Estimate | Notes |
| :--- | :---: | :--- |
| Prototype unit cost | **₹110 – ₹285** | ~80 g PETG (₹0.9–₹2.3/g) + foam + cooling pouch + window sheet + gasket |
| Effective cost per use | **~₹3 / use** | Assuming a ₹300 holder reused 100 times |
| Injection-molded target | **₹50 – ₹100** | Order-of-magnitude estimate; requires manufacturer quote |

*Comparison benchmarks (UNICEF Supply Catalogue indicative prices converted at ~₹93/USD):*
- 1.7 L vaccine carrier: **~₹1,160**
- 2.6 L vaccine carrier: **~₹1,490**
- Standard fridge temperature logger: **~₹8,400**
- Cold_Trust monitor retail parts: **~₹9,010–₹9,240**

## 4. Planned Bench Validation Protocol

![Validation Plan](../assets/validation_plan.png)

To align with WHO PQS E004-style hot-zone testing (which evaluates cold life at up to **+43 °C** ambient):

1. Pre-chill test vials to **5 °C**.
2. Compare a **bare vial** against a vial inside the **insulated holder** at ambient temperatures up to **43 °C**.
3. Log vial temperature **every 1 minute** using the Cold_Trust DS18B20 probe and tamper-evident SD log.
4. Record elapsed **minutes to 8 °C** and **minutes to 10 °C**.
5. Repeat **3+ independent trials** and report mean ± spread with temperature-vs-time graphs.
6. Run a secondary accuracy test comparing **predicted minutes to 8 °C** against **actual observed minutes to 8 °C**.

> *Status note: No physical bench-test hold times are claimed yet. Part A has been verified end-to-end in Velxio simulation; physical fabrication and bench testing are the next phase.*
