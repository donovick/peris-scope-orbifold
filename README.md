# Peri's Scope — Tymoczko 3D/4D Orbifold Explorer

An interactive Web Audio jazz trio player, harmonic geometry visualizer, and transcription study tool modeled on **Bill Evans' live performance of *"Peri's Scope"*** from ***Montreux II*** (1970) and **Dmitri Tymoczko's** 3D/4D chord-space orbifold geometry.

## Features

- **Exact 72-Measure *Montreux II* Transcription:**
  - **2-Bar Intro (mm. 1–2):** Unaccompanied unison quarter-note triplets (`D5–E5–F5 | G5–E5–C5`) resolving into m. 3 (`Dm7 G7`).
  - **Head (mm. 3–26):** Full 24-bar form including cross-rhythm planing (`Fmaj7 → B+7 → Bb+7 → A+7`, mm. 15–18) and the 2-bar solo break (`mm. 25–26`).
  - **Solo Choruses 1 & 2 (mm. 27–72):** Features `Abm6` upper-structure arpeggios over `G7alt` (`m. 48`) and ascending whole-tone augmented triads (`C+ → D+ → E+ → F#+`, `mm. 57–58`).
- **Tymoczko 3D/4D Orbifold Geometry:**
  - Real-time 3D/4D simplex and prism projection with **L1 Taxicab**, **L2 Euclidean**, **Symmetry Pole Evenness**, **Z12 Pitch-Class Set**, and **LHL Syncopation** metrics.
  - Supports **5-Note Block Drop-2**, **4-Note A/B Rootless**, and **3-Note Shell** voicings.
- **Trio Studio Audio Engine:**
  - **Salamander Grand Piano** multi-velocity studio samples (`A1–C7`) plus **Aspirin Steinway**, **FluidR3 Concert Grand**, and **GeneralUser Jazz Grand** SoundFonts.
  - Walking upright bass (Eddie Gomez style), swung ride/hi-hat/snare kit (Marty Morell style), low-pass warmth filter, and convolution room reverb.
- **Practice & Export Tools:**
  - **Live Bar Editor & Riff Bank:** Edit chord symbols, left-hand voicings, and right-hand solo lines in real time.
  - **MusicXML 3.1 Export (`.musicxml`):** Downloads a 2-staff grand-staff score with jazz chord symbols and tuplet markings for MuseScore, Dorico, Sibelius, or Finale.
  - **Standard MIDI Export (`.mid`):** Downloads a 3-track MIDI file (RH Solo, LH Comping, Upright Bass).
  - **iPhone & Touch Ready:** Responsive single-column mobile layout, pinch-to-zoom & one-finger orbit on the 3D canvas, and touch-glissando audition keyboard.

## Keyboard Shortcuts (Desktop)

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `←` / `→` | Previous / Next Measure |
| `L` | Toggle Loop Current Bar |
| `1` – `5` | Switch Camera Angles (Auto, Oblique, Top, Pole, Side) |
| `R` | Reset Camera Pan & Zoom |
| `M` | Open / Close Study Manual |
| `A` – `K` | Play Audition Piano (`Z` / `X` to shift octave) |

## Quick Start (GitHub Pages)

1. Place `index.html` and `README.md` in the root of your repository.
2. Go to **Settings → Pages**, select the `main` branch (`/root`), and save.
3. Open your live GitHub Pages URL on desktop or iPhone (works in Safari and Chrome; tap **Play** or **Audition** once to unlock iOS Web Audio).
