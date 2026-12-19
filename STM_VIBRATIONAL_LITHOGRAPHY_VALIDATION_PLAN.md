# STM VIBRATIONAL LITHOGRAPHY — EXPERIMENTAL VALIDATION PLAN
### Closing Gates 0–3 of Parametric Pair Bonding (PPB) at single-molecule precision
*Companion to `PPB_CONCEPT_NOTE.md` and `PARAMETRIC_PAIR_BONDING_PROPOSAL.md` — December 2026*

---

## 0. The design constraint that shapes everything

Parametric amplification of a bond stretch requires stiffness modulation at 2ω₀ ≈ 100+ THz for X–H/Si–H modes. **Electronic bias modulation cannot reach that** (GHz electronics cover 2ω only for ≲50 cm⁻¹ collective modes). The pump is therefore **optical**: an intense, pulsed mid-IR beam at ω_L ≈ ω₀ delivered through the STM tip, whose near field acts as a nano-antenna (established nano-FTIR / tip-enhanced spectroscopy geometry). The field's intensity envelope oscillates at 2ω_L ≈ 2ω₀ and modulates the bond's curvature via the anharmonic dipole/polarizability (the 1986 electro-optic-anharmonism mechanism) — a true parametric pump, not a resonant drive. The *same tip* performs IETS/STS probing. One instrument, pump + probe + readout.

**Flagship platform: H/Si(111) and D/Si(111) — "parametric hydrogen resist".**
Si–H stretch ω₀ ≈ 2100–2150 cm⁻¹ (Si–D ≈ 1560 cm⁻¹; ratio ≈ 1.35–1.4 ≈ √2). Hydrogen-resist STM lithography on Si(111) is an established technique (atomically precise depassivation patterning); PPB's contribution is (i) bond/isotope selectivity by tongue engineering, (ii) a non-thermal, thresholded mechanism, and (iii) a path to isotope-targeted (D-resist vs H-resist) patterning with one pump. Desorbed H leaves dangling bonds with known STM contrast → readout is direct.
**Junction sibling (for Gate 3):** thiolated molecule with two coupled stretch modes (e.g., pendant C–H/C–D or symmetric/antisymmetric pair) on Au, for stoichiometry and inelastic-noise witnesses.
**Low-frequency electrical sibling (optional):** THz-modulated junction for collective modes <50 cm⁻¹ — not the scission channel, kept as a control branch.

## 1. Parameters to extract before any experiment (Aim 1, months 0–6)

| Quantity | How | Target value (Si–H) |
|---|---|---|
| ω₀, overtone/anharmonism | IETS + TERS + literature | 2150 cm⁻¹, 2x_e ≈ 5–15 cm⁻¹ |
| γ (T₁, T₂) | linewidths; time-resolved anti-Stokes | surface H modes are long-lived (≫1 ps) — favorable |
| α-anharmonism (∂²μ/∂x², ∂²α/∂x²) | DFT (μ(x), α(x) vs bond coordinate) | sets pump depth h per field intensity |
| IVR channel density | isotope dilution / temperature series | confirm H mode is isolated |
| Tongue simulation with real params | re-run `parametric_pair_bonding_demo.py` scaled | threshold h_th, tongue width |

Deliverable: dimensionless tongue map in real units (pulse energy vs detuning), plus the predicted dose-to-scission curve. **No hardware until the simulation reproduces the literature Si–H IETS lineshapes with one parameter set.**

## 2. Gate-closing measurement sequence

**Gate 0 — the tongue is real (months 6–12).**
1. Scan pump carrier ω_L over ±10% around ω_H; record scission yield (post-pulse STM dangling-bond count) and excited-mode population (anti-Stokes/TERS).
2. **FoM:** yield peaks at ω_L = ω₀ with tongue width ≈ h/4; collapses off-resonance.
3. Threshold in pulse energy: h_th ≈ few×γ/ω₀; growth above threshold follows √(h²−h_th²) (pump-probe delay scan: growth during/after pulse, exponential, not linear).
4. **Artifact controls (the killers):** (a) same average power, long/CW pulse → no yield (rules out photothermal); (b) direct resonant drive at ω₀ without the 2ω envelope → no yield (rules out plain pumping); (c) substrate-heating baseline at clamped temperature.

**Gate 1 — isotope selectivity (months 9–15).**
1. Identical pump on H/Si and D/Si (tongue shifts by √2 → H-pump sits outside the D tongue).
2. **FoM:** selectivity ≥ 10:1; tongue scan on D shows the peak at ω_L(D) = ω_L(H)/1.35–1.4.
3. Mixed H/D layer (if growth/substrate allows) for single-sample contrast; readout = dangling-bond density per isotope domain (TERS line-cuts).

**Gate 2 — lithography metrics (months 12–18).**
1. Dose series → scission count vs pump depth: threshold + saturation at the anharmonic cap n* (controlled loosening before scission).
2. **Addressability:** write a bitmap (e.g., 5×5 array of H desorption events, ≤5 nm pitch) with site yield >90% and cross-talk <1%.
3. **Cold bath:** verify non-targeted observables (substrate phonon sidebands, other modes' IETS) unchanged → activation is not thermal.
4. Repeat-write/erase statistics → resist-like stability.

**Gate 3 — stoichiometry & witnesses (junction sibling, months 15–24).**
1. Two-mode molecule: pump at ω₁+ω₂ → simultaneous excitation/scission of both bonds with fixed ratio; **FoM:** product ratio tunable by pump frequency, matching ω₂/ω₁ (Manley–Rowe), on/off ≥10× vs off-tongue.
2. Quantum witness (ambitious): current shot-noise **cross-correlation** between the two inelastic transport channels → pair-correlated quanta (Manley–Rowe in the current). Fallback: time-resolved IETS phase-locked oscillations (classical correlation).
3. Claim "entanglement" only if noise cross-correlation exceeds the classical bound; otherwise report correlations only.

## 3. Timeline & partners

- **Months 0–6:** DFT parameters + tongue simulation + decoherence budget (theory; this folder's code is the seed).
- **Months 6–15:** Gate 0–1 at a partner facility with STM + fs/ps mid-IR (nano-FTIR-capable) — H/Si platform.
- **Months 15–24:** Gate 2 patterning demo + junction Gate 3 with a transport group (noise cross-correlations).
- Partners to approach: groups doing STM hydrogen-resist lithography; tip-enhanced mid-IR spectroscopy groups; single-molecule junction transport groups with full-counting-statistics capability.

## 4. Kill criteria (recap, with numbers)

- On/off tongue ratio < 3, or yield reproduced by any heating control → collapse to known mode-selective chemistry; adapt the simpler method.
- Isotope contrast < 3:1 → the √2 band mechanism is not operating as designed.
- Gate 3 stoichiometry not tunable → useful scission tool, but PPB framing unjustified.
- Parameters fail to transfer junction → cavity → it is a device, not a design language.

## 5. Falsifiable headline claim

*"A single mid-IR pulse, tuned onto the Si–H parametric tongue, desorbs hydrogen with ≥10:1 selectivity over deuterium at thresholded, sub-thermal doses, patterns atomically precise bitmaps, and — in the two-mode junction sibling — sets the product stoichiometry of a concerted bond event at the Manley–Rowe ratio."*

If that sentence survives contact with hardware, PPB is worth adapting. If any clause fails, we learn which leg of the stool broke — and the fallback (plain mode-selective chemistry or VSC) remains publishable and useful.