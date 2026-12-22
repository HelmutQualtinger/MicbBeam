**🇬🇧 English** · [🇩🇪 Deutsch](README.de.md) · [🇮🇹 Italiano](README.it.md)

# MicbBeam – 4-microphone array: time differences, localisation and focusing

**Live demo:** https://helmutqualtinger.github.io/MicbBeam/

<img src="preview.jpg" align="right" width="50%" alt="Illustration: a microphone array focusing sound waves">

Interactive browser simulation of a planar array of four microphones. It shows

- how the time differences of arrival (TDOA) between microphone pairs form hyperbolas and where they intersect (source localisation),
- how large the possible source area is when the delays have measurement errors,
- how strongly an array focused on one point (delay-and-sum) attenuates signals from other directions,
- what the four channel signals and their sum look like on a multichannel scope.

Everything is in a single file without dependencies: `index.html` (HTML, CSS, JavaScript, Canvas).

## Getting started

Use the live demo, or open it locally:

```bash
open index.html
```

The file runs directly in the browser (tested with Brave and Chrome); no web server is needed.

<br clear="right">

## Sound output (synthetic tones and radio)

Press **▶ play** to hear the signal selected under *signal shape* on the computer's speaker: the synthetic tones (continuous sine, continuous triangle, bell burst, triangular burst; both bursts are 0.5 s wide and repeat every 1.5 s; the scope shows the complete burst (envelope band when the carrier cannot be resolved)) or a **radio station** from the same menu (Ö1, Ö2 Wien, Ö3, SRF 1/2/3, Rai Radio 1/2/3). A stereo stream is summed to mono (L + R). One copy goes to each microphone, delayed by the propagation time from the test point (the mouse position) plus the steering delays if enabled, weighted 1/r; the four copies are summed. This is the same SUM/4 trace as on the scope, so the sound changes as you move the mouse: focus point = full level, other points = attenuated and comb-filtered.

In the scope, a selected radio station shows a snapshot of the stream (refreshed 4 times per second) in the four channels and the sum. The streams are played directly in the browser (they must allow cross-origin access); Rai's stream host is entered directly because its redirect lacks CORS headers.

## Files

| File | Content |
|---|---|
| `index.html` | current version (4 microphones) |
| `index_3mics.html` | first version with 3 microphones in an equilateral triangle (10 cm) |
| `index_backup_before_*.html` | intermediate versions before larger changes |
| `preview.jpg` | thumbnail (1200 × 630 px) for link previews (Open Graph, Twitter card) |
| `README.md`, `README.de.md`, `README.it.md` | this description in English, German and Italian |

The backup files still contain a bug that has since been fixed (see below) and are only meant for comparison.

## Geometry and conventions

- Four microphones M1–M4 at the corners of a square; side length adjustable (2–100 cm, default 10 cm), centre at the origin.
- M1 bottom left, M2 bottom right, M3 top right, M4 top left; coordinates in cm, y pointing up.
- Speed of sound c = 343 m/s = 0.0343 cm/µs.
- Time difference of a pair: τᵢⱼ = tᵢ − tⱼ. A positive τᵢⱼ means microphone j hears the signal first.

## Controls

### Rulers (time differences)

- The rulers sit in the collapsible block **Delay differences τ**. When collapsed, its header shows the three free values (τ12, τ23, τ34) and keeps them up to date.
- Six rulers, one per microphone pair: τ12, τ23, τ34, τ13, τ24, τ14, each in µs and as path difference Δs in cm.
- The range of each ruler is limited by the pair's spacing (|Δs| < spacing).
- **keep consistent** (default): only τ12, τ23, τ34 are free; the others are computed as sums (e.g. τ14 = τ12 + τ23 + τ34). All six hyperbolas then meet in one point.
- Unticked, all six rulers are free; the curves then generally no longer meet in one point.

### Plane

- **Click or drag** on the plane to place the source; all delays are computed from it and listed in the info box (distances r1–r4, travel times t1–t4, all τ).
- **Mouse wheel, two-finger scroll, trackpad pinch** zoom around the pointer (0.5–80 px/cm). On touchscreens a two-finger pinch zooms.
- **reset view** centres the microphones again at 16 px/cm.
- **Hover**: a tooltip shows position, distance to the source, attenuation in dB and the distances to all microphones.

### Display options

| Control | Effect |
|---|---|
| Mic spacing | side length of the square (2–100 cm) |
| dB colour range | upper end of the colour scale (1–20 dB, default 6 dB) |
| animate wavefront | animated wavefront from the source; the microphones flash when it arrives |
| show uncertainty area | possible source area for delay errors |
| delay error ± | assumed error per time difference (0–50 µs, default 10 µs) |
| show attenuation (dB) as colour | colour map of the attenuation |
| array focused on the source | colour map shows the array attenuation (delay-and-sum) instead of plain distance loss |
| signal frequency | 200 Hz – 10 kHz, with the wavelength λ shown |
| broadband | averages over 0.5·f to 1.5·f; in the scope the bursts become short |
| Reset τ = 0 | sets all time differences to zero |

### Scope (bottom)

- A test signal is emitted at the point under the mouse pointer (the last position is kept and marked as "test point").
- Four traces M1–M4 (colours as the microphone labels) with travel time and 1/r amplitude, below them **SUM / 4** with peak value and attenuation in dB.
- **signal shape**: continuous sine, continuous triangle wave, bell-shaped burst (Gaussian envelope), triangular burst (triangle envelope).
- **apply steering delays**: each channel is delayed so that a pulse from the focus point lines up in all channels (yellow dashed line). Unticked, the raw arrival times are shown.

## Calculations

**Hyperbolas.** For each pair, the locus of possible sources

  rᵢ − rⱼ = c · τᵢⱼ

is one branch of a hyperbola with the two microphones as foci. The intersections are found numerically (sampling one curve, detecting a sign change of the other, bisection). A common intersection exists when the largest residual against all other curves is below 0.15 cm.

**Uncertainty area.** A point belongs to it if for all six pairs

  |rᵢ − rⱼ − c · τᵢⱼ| ≤ c · Δτ

with the chosen error Δτ. The area is counted on a grid of 3 px cells; if it reaches the edge of the view, the value is a lower bound ("≥").

**Distance loss** (spherical wave): A = 20 · log₁₀(r / 1 cm).

**Array attenuation** (delay-and-sum, focused on point F, signal from point P, wavenumber k = 2πf/c):

  A(P) = −20 · log₁₀( |Σₖ aₖ · e^(j·k·(rₖ(P) − rₖ(F)))| / Σₖ aₖ ),  aₖ = 1 / rₖ(P)

In broadband mode the power is averaged over six frequencies between 0.5·f and 1.5·f.

**Scope.** The dB value is the attenuation of the peak of the sum. For the continuous sine it matches the colour map exactly; for bursts and the triangle wave (harmonics 3f, 5f, …) it differs.

## Physics notes

- The beam width is roughly λ / D (D = aperture). With 10 cm sides, focusing is hardly effective below about 1 kHz.
- If the microphone spacing exceeds λ/2, grating lobes appear (spatial aliasing); with a square they show up as a lattice pattern.
- A larger aperture, higher frequency and broadband signals improve the focus. Adaptive methods (MVDR), non-linear processing (PHAT) and learned speech separation, as used e.g. in the MacBook, go beyond the linear limit shown here.
- On a MacBook, macOS only provides an already processed mono signal of the built-in microphones; real multichannel measurements need an external microphone array (e.g. ReSpeaker, miniDSP UMA-8).

## Fixed bugs

- **Microphone spacing followed other sliders.** The side panel and the spacing slider both had the id `side`; every slider in the side panel therefore set the spacing to its own value (e.g. 3000 cm at 3000 Hz), which produced a square lattice pattern. The slider is now called `sideLen`.
- **Stuck dragging.** Dragging on the plane now uses pointer capture and can no longer get stuck.

## Limitations

- Two-dimensional model: microphones and source lie in one plane; no reflections, no air absorption, ideal omnidirectional sources and receivers.
- The colour map and the uncertainty area are computed on a pixel grid (2–4 px); when zoomed far out, the area value becomes coarser.
- Touch pinch is implemented, but only mouse wheel and trackpad pinch have been tested.
