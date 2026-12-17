# Physics Laboratory

**An offline Android app for learning physics by experimenting: interactive simulations, a natural-language Calculus Lab, and a differential-equation workbench (ODE, PDE, FDE) with live control over every parameter.**

No internet needed. No account. No ads. The app does not request the INTERNET permission, so everything runs on your phone.

> Built for education and exploration. Change a number, see the physics change.

---

## Download

Go to **[Releases](../../releases/latest)** and download `PhysicsLab_v39_release.apk`.

**Requirements**
- Android 7.0 (API 24) or newer
- A 64-bit ARM (arm64-v8a) phone, which covers almost all phones made in the last several years
- About 60 MB of free space

**Install**
1. Download the APK on your phone.
2. Open it. If asked, allow "Install unknown apps" for your browser or file manager.
3. Tap **Install**, then open **Physics Laboratory**.

4. ### If Android blocks the install

This is normal for any app that is not from the Play Store. It is a one-time step, and Android asks for it for every app installed from a file.

1. If you see **"your phone isn't allowed to install unknown apps from this source"**, tap **Settings**.
2. Turn on **Allow from this source**.
3. Go back and tap the APK again, then tap **Install**.
   
5. If Play Protect or your phone's security scan warns about an unknown developer, tap **More details**, then **Install anyway**.

If nothing appears and the install just cancels, open **Settings**, then **Apps**, then **Special app access**, then **Install unknown apps**, and allow the app you opened the file from (Chrome, Files or WhatsApp).

You can confirm the file is genuine by comparing its signing fingerprint with the one in the Notes section below.

---

## What it does

### 1. Calculus Lab: type the problem in plain words

Write what you want, as you would say it. The app solves it and shows how it was checked.

- **Derivatives**: first, second and n-th order, with respect to any variable. Example: `derivative of x^2*sin(x)`
- **Derivative at a point**: `... at x = 2` with high-precision numeric output
- **Indefinite integrals**: powers, exp, trig, log, inverse trig, partial fractions, substitution and integration by parts. Every answer is differentiated back and compared with the original before it is shown.
- **Definite integrals**: one to three variables, infinite limits, endpoint singularities, up to 200 digits of precision
- **Limits**: two-sided, one-sided (`x->0+`) and at infinity, using exact L'Hôpital where possible and a clearly labelled numeric estimate otherwise
- **Real roots** of an equation in a chosen window

**Honest by design:** the app never guesses. If information is missing it says so, and if a result does not converge it shows no number instead of a wrong one.

### 2. Differential-equation workbench

Define or pick a system, set the parameters, and watch it evolve.

| Type | What you can do |
|---|---|
| **ODE** | Ready presets (coupled springs, Foucault pendulum, restricted three-body problem, Lorentz force in E and B fields, Van der Pol, Brusselator, laser rate equations, Michaelis–Menten and more), or write your own equations |
| **PDE** | 1D, 2D and 3D: wave, heat, membrane, Schrödinger (with phase colouring), Maxwell/electromagnetic fields with E and B vector arrows |
| **FDE** | Delay and neutral functional differential equations, including radiative-damping and electrodynamic two-body models, with an editor |
| **N-body / orbits** | Kepler two-body, Sun–Earth–Jupiter, Lagrange triangle, figure-eight, binary star with planet, and a **custom orbit editor** where you set masses, positions and velocities |

**Explore the result**
- Interactive 3D viewer: rotate, zoom, top view, orthographic or perspective, trails, grid, spin, fullscreen
- Playback bar with play, pause, speed and a scrub slider
- Conservation panel for energy, angular momentum, drift and virial ratio, computed from the solver's own values
- **Download the full-resolution CSV** of any result (full double precision) to Downloads/PhysicsLab

### 3. Physics simulation library

Dozens of interactive simulations across the physics curriculum, where you can tweak parameters to feel how a phenomenon behaves:

- **Mechanics**: Newton's laws, collisions, momentum, gravitation, physics sandbox
- **Rotational mechanics**: torque, precession
- **Waves, oscillations and fluids**: wave equation, string tension, airflow, mean free path
- **Optics**: diffraction, Fourier optics
- **Electromagnetism**: Biot–Savart law, Maxwell's equations, Hall effect, galvanometer, magnetic fields, electrodynamics
- **Math for physics**: vectors, tensors, calculus
- **JEE Advanced** previous-year question material and a reading mode
- **English and Hindi** (हिं) content with a language toggle

---

## Who is it for?

Students, teachers and curious people who want to see equations come alive instead of only reading them.

## Privacy

- Works fully offline; no data leaves your phone
- No account, no tracking, no ads

## Notes

- Only 64-bit ARM phones are supported.
- Installing an update works only over a version signed with the same key, which all official releases from this page are.
- To verify the download, the signing certificate SHA-256 fingerprint is:
  `11:EF:51:18:98:F1:E6:E2:59:AB:39:EC:D1:EC:7C:3B:56:98:4C:71:8E:F2:60:3A:F8:71:CC:E6:36:3F:E5:33`

## License

© 2026 Abhishek Kumar. All rights reserved. This app is provided free for personal and educational use. Redistribution, modification and reverse engineering are not permitted without written permission.

---

## Release notes template (paste into the Release description)

```
## Physics Laboratory v39

Offline physics app: Calculus Lab (natural-language derivatives, integrals,
limits, roots), ODE / PDE / FDE / N-body workbench with 3D viewer and CSV
export, and an interactive simulation library across mechanics, waves,
optics, electromagnetism and math for physics. English and Hindi.

Requires Android 7.0+, 64-bit ARM. Free for personal and educational use.
SHA-256 of signing certificate:
11:EF:51:18:98:F1:E6:E2:59:AB:39:EC:D1:EC:7C:3B:56:98:4C:71:8E:F2:60:3A:F8:71:CC:E6:36:3F:E5:33
```
