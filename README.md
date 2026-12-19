# Parametric H-desorption for Si:H - STM validation

Prepared for: Dr. Jeremiah Croshaw (University of Alberta) - automated hydrogen lithography

Specific question: Is the parametric pump threshold reachable with realistic mid-IR tip fields on Si(100)-2x1:H, and is H/D contrast good enough for the isotope-tongue test?

## Read in this order
1. STM_VIBRATIONAL_LITHOGRAPHY_VALIDATION_PLAN.md - Gates 0 and 1
2. ppb_fig1_tongue.png - tongue and isotope shift
3. ppb_fig2_traces.png - on/off tongue and saturation traces
4. PPB_CONCEPT_NOTE.md - predictions list

## Headline results
- Isotope tongue: pump amplifies H (+0.0275 w0) while D stays stable (-0.0025 w0); band shifts as 1/sqrt(mu).
- Pair conversion: growth 0.0422 (theory 0.045), correlation 0.992, E2/E1 = 1.254 vs Manley-Rowe 1.250.
- Quantum from vacuum: entanglement entropy approx. 0.87 nats on-tongue vs 0.18 off-tongue; squeezing to 0.45 (vacuum = 1.0); n2/n1 = 1.002.

## Run
    pip install numpy scipy matplotlib
    python parametric_pair_bonding_demo.py
    python parametric_pair_bonding_quantum.py

## Full project
Master repository (proposal, validation plan, contacts, outreach drafts): https://github.com/danielosinor123-gif/parametric-pair-bonding

## Honest framing
Gravity does not act in molecules at chemical scales. What transfers from arXiv:2612.28316 is the dynamical architecture: driven pump, mass-dependent band, pair creation, vanishing back-reaction. Parametric vibrational excitation and polariton chemistry are prior art; this is their integration as a bonding mechanism. See the prior-art audit in the master repo proposal.

Seed: Lin, arXiv:2612.28316 (2026). Witness toolbox: Dorlis, Mavromatos & Sarkar, arXiv:2612.28593 (2026).
