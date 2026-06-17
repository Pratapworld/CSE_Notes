# 🔬 Engineering Physics (100110)

⬅️ [Back to Semester-1](README.md) | [🏠 Home](../README.md)

> 💡 **Why this subject?** Physics explains *why* electronics, semiconductors, lasers, and signals work the way they do — the foundation under every CSE hardware topic you'll meet later.

---

## 📌 Unit 1: Frame of Reference & Oscillations

### 🌀 Non-Inertial Frames
- An **inertial frame** moves at constant velocity (Newton's laws work normally).
- A **non-inertial frame** is accelerating/rotating (e.g., a merry-go-round) — Newton's laws need "fictitious forces" to still work.
- **Centripetal acceleration**: pulls objects *toward* the center of rotation. Formula: `a = v²/r`
- **Coriolis acceleration**: an apparent sideways push felt by objects moving in a rotating frame (e.g., Earth). It's why cyclones spin (clockwise in southern hemisphere, anti-clockwise in northern).

📝 **Example:** Sitting in a spinning merry-go-round and rolling a ball straight — to you, the ball curves away. That curve = Coriolis effect.

### 🎵 Oscillations
- **Harmonic Oscillator**: anything that swings back & forth around equilibrium, like a spring-mass system: `F = -kx`
- **Damped Harmonic Motion** — friction/resistance reduces amplitude over time:
  - **Overdamped** 🐢 — returns to rest slowly, no oscillation (e.g., heavy door closer)
  - **Critically damped** ⚡ — fastest return without oscillating (e.g., car suspension at its best)
  - **Underdamped** 🌊 — oscillates while shrinking (e.g., a guitar string)
- **Forced Oscillation & Resonance**: pushing a system at its *natural frequency* makes amplitude blow up.
  - 📝 **Example:** Pushing a swing at the right rhythm makes it go higher with little effort — that's resonance.

🧠 **Quick Recall:** Resonance = max energy transfer when driving frequency = natural frequency.

---

## 📌 Unit 2: Optics & LASER

### 💡 Optics
- **Huygens' Principle**: every point on a wavefront acts as a new source of secondary wavelets.
- **Interference**: two coherent light waves combine → bright (constructive) & dark (destructive) fringes.
  - **Young's Double Slit Experiment**: light through 2 slits creates alternating bright/dark bands — proves light behaves as a wave.
- **Diffraction**: bending of light around obstacles/slits (e.g., why you see a light pattern through a fine fabric).
- **Diffraction Grating**: many slits — used to split light into spectrum (like a prism, but sharper). **Resolving power** = ability to separate close wavelengths.

### 🔴 LASER (Light Amplification by Stimulated Emission of Radiation)
- **Stimulated emission**: an incoming photon forces an excited atom to release an identical photon → light gets *amplified*.
- **Population Inversion**: more atoms in excited state than ground state (needed for lasing) — achieved via "pumping."
- **Einstein Coefficients (A & B)**: A = spontaneous emission rate, B = stimulated emission/absorption rate.
- **Types**: 
  - Gas Laser (He-Ne) — red laser pointers 🔴
  - Solid State Laser (Ruby, Nd) — pulsed, high power
  - Semiconductor Laser — used in laser printers & fiber optics 📡

🧠 **Quick Recall:** No population inversion = no laser. That's the #1 exam line.

---

## 📌 Unit 3: Quantum Mechanics

- **Photoelectric Effect**: light (above a threshold frequency) knocks electrons out of metal. Proved light = particles (photons). `E = hf`
- **Compton Effect**: X-ray photon collides with electron, loses energy, wavelength increases — proves photons carry momentum.
- **de Broglie Hypothesis**: every particle has a wavelength: `λ = h/p`. Even you have a wavelength — too tiny to notice!
- **Heisenberg's Uncertainty Principle**: you can't precisely know both position & momentum of a particle at once: `Δx·Δp ≥ h/4π`
- **Schrödinger's Wave Equation**: the master equation describing how a quantum particle's wavefunction evolves.
- **Particle in a 1D Box**: a simplified model showing energy is **quantized** (only certain energy levels allowed) — base for understanding semiconductors & energy bands later.

📝 **Example:** An electron confined in a box can only have specific energy levels — like a guitar string that can only vibrate at certain frequencies (harmonics), not anything in between.

---

## 📌 Unit 4: Vector Calculus & Electrostatics

### 📐 Vector Calculus tools
- **Gradient (∇f)**: direction of steepest increase of a scalar field.
- **Divergence (∇·F)**: measures "outflow" from a point (is it a source or sink?).
- **Curl (∇×F)**: measures rotation/swirl of a vector field.
- **Gauss Divergence Theorem** & **Stokes' Theorem**: connect volume/surface integrals to flux & circulation — heavily used to derive Maxwell's equations.

### ⚡ Electrostatics
- **Gauss's Law**: total electric flux out of a closed surface = charge enclosed / ε₀. Used to easily find E-field of symmetric charge distributions.
- **Electrostatic Potential**: work done per unit charge to bring a charge from infinity.
- **Dielectrics & Polarization**: insulators that store energy when an electric field is applied (basis of capacitors).

🧠 **Quick Recall:** Gauss's Law = "shortcut" for finding E-field when there's symmetry (sphere, cylinder, sheet).

---

## 📌 Unit 5: Magnetostatics & Electromagnetic Waves

- **Lorentz Force**: force on a moving charge in E & B fields: `F = q(E + v×B)`
- **Biot-Savart Law**: gives magnetic field produced by a small current element.
- **Ampere's Circuital Law**: relates magnetic field circulation to enclosed current — like Gauss's law but for magnetism.
- **Faraday's Law**: a changing magnetic field induces an EMF (basis of generators, transformers ⚡).
- **Lenz's Law**: induced current always opposes the change that produced it (energy conservation in action).
- **Maxwell's Equations**: 4 equations that unify electricity & magnetism, and predict that light itself is an electromagnetic wave!

📝 **Example:** A bicycle dynamo lighting a bulb when you pedal = Faraday's Law in action.

---

## 📌 Unit 6: Solids & Semiconductors

- **Free Electron Theory**: treats electrons in a metal like a gas of free particles.
- **Fermi Level**: the highest energy level occupied by electrons at absolute zero — a key reference point in semiconductor physics.
- **Energy Bands**: due to quantum effects in solids, allowed electron energies form *bands* separated by *gaps*.
  - **Conductors**: bands overlap → electrons flow freely 🔋
  - **Insulators**: huge energy gap → electrons can't jump ⛔
  - **Semiconductors**: small gap → electrons can jump with a little energy (heat/voltage) 🌗
- **Intrinsic vs Extrinsic Semiconductors**:
  - Intrinsic = pure (Silicon, Germanium)
  - Extrinsic = doped with impurities → **N-type** (extra electrons) or **P-type** (extra "holes")
- **P-N Junction**: where P-type meets N-type — the heart of every diode, transistor, and chip 💻

🧠 **Quick Recall:** This unit is the *physics reason* your Digital Electronics subject (Sem 3) works — transistors are just controlled P-N junctions!

---

## ✅ Quick Revision Table

| Topic | One-line memory hook |
|---|---|
| Coriolis effect | Rotating frame → curved path |
| Resonance | Driving freq = natural freq → max amplitude |
| Young's DSE | Light = wave, proven by interference fringes |
| Laser | Needs population inversion |
| Photoelectric effect | Light = particle (photon) |
| Uncertainty Principle | Can't know position & momentum exactly together |
| Gauss's Law | Flux = charge enclosed / ε₀ |
| Faraday's Law | Changing B-field → induced EMF |
| Energy bands | Gap size decides conductor/semiconductor/insulator |
