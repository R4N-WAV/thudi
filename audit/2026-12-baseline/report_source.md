---
title: Thudi — Baseline engineering brief
subtitle: R4N · 16-pad drum synthesizer (per-pad synthesis) · audited commit f05e26f (claude/clever-knuth-7syfzn) · source version 1.0.0 · PDF r1 · 2026-12-11
status: PARTIAL — no DAW capture, no Windows run, no listening verdict
footer: Thudi_Baseline_1.0.0_f05e26f · R4N plugin baseline audit
---

## Producer summary (one page)

**What it is.** Thudi (துடி) is a Windows VST3 drum instrument with 16 pads. Each pad is a full synth voice with four layers:
- tone (pitch sweep);
- noise / burst;
- metal (6 partials);
- body (two modal resonators).

Each pad has its own character chain and output bus, and there is a master *gærro* (vinyl/grit) mode. 1088 automatable parameters.

**Trace of one pad, trigger to output (verified).**
- **Path:** MIDI note → `Engine::trigger`. Choke groups and mono (`Poly`) are handled first. The engine picks a free voice of the pad (4 per pad) or steals the oldest, and calls `Voice::start` with a per-hit seed (`seedCounter++`, reset to 1234 on prepare). The voice renders its four layers with their envelopes; `PadChain` follows; then the output bus; gærro FX; then master × bus drive (tanh).
- Renders are bit-identical when repeated. The 808 CLASSIC kick decays −20 / −60 dB in 546 / 808 ms.

**Pad independence and overlapping hits (measured with `thudi_render`, 808 CLASSIC kit).**
- **Pads are not sample-independent.** Rendering pads 1 + 3 together differs from the sum of separate renders by −12.7 dB (−12.9 dB with Bus Drive at 0). Cause: the per-hit random seed comes from **one shared counter**, so a pad's noise, burst and drift variation depends on which other pads were hit before it. The audio processing itself is per-pad.
- **Overlapping hits on pad 1** are not additive (residual −4.6 dB). This is by design: the 808 kick pad is set to `poly = 0` (mono), so a retrigger kills the previous voice. Poly pads have 4 voices; solo mode has 8.
- **Samples.** The product claims "no samples", and none ship. There is a *Sample* model and a chopper in gærro mode for **user-loaded** audio files.

**Verified on this build.**
- `thudi_dsp_tests` 13/13 (thin coverage); `thudi_snapshot` ALL CHECKS PASSED; pluginval SUCCESS.
- Single-hit peaks reach **1.19 (snare, pad 3) and 1.90 with Bus Drive off**. That is above 0 dBFS at the kit's default master level.

**Main findings.**

| Area | Finding | Severity | Recommendation |
|---|---|---|---|
| Engine | The shared seed counter couples pads' random variation (not true pad independence). | Low | **Tune**: seed per pad (pad index + per-pad counter) if independence matters (e.g. stems vs full mix renders). |
| Gain staging | Single hits exceed 0 dBFS in the factory 808 CLASSIC kit. | Medium | Check the kit levels and master headroom in FL. |
| Tests | Only 13 DSP checks; no stress suite like the sibling plugins. | Medium | Add a stress/robustness suite. |

<div class="pagebreak"></div>

**Also noted.** Manufacturer code **`R4Nw`** differs from the family's `R4Nx`. The RHYNO kit is fitted to measurements of a 17.6 s reference excerpt; the audio is not included.

## 1. Identity and version ledger

| Item | Value | Source |
|---|---|---|
| Public name | Thudi (துடி) — drum synthesizer by R4N | README, manifest |
| Internal | CMake `Thudi`; JUCE-free engine `src/dsp`; tools thudi_render / thudi_dsp_tests / thudi_snapshot / thudi_logo; web version (`web/`, gh-pages) | `CMakeLists.txt`, README |
| Repo / branch / commit | R4N-WAV/thudi · `claude/clever-knuth-7syfzn` · **f05e26f** (2026-12-06). 20 commits from 2026-10-26. | git |
| Release commit | v1.0.0 manifest → b80ff41 (= main). f05e26f differs only in release tooling (3 files). | `git diff --stat b80ff41 f05e26f` |
| Version | 1.0.0 source / built / published (moduleinfo, CID `ABCDEF019182FAEB52344E7754686469`, Instrument\|Drum\|Synth) | CMakeLists, release zip |
| Framework | JUCE **8.0.4** (older than the siblings' 8.0.8 / 8.0.9) | `CMakeLists.txt:45-47` |
| Installed / FL | **Unknown** | – |
| Engine / UI revision | **Untracked.** The panel is a procedural Blender model rendered in CI (`art/blender`, branch `ui-renders`). | README |
| Screenshot ID | THUDI-B1-* (audit reference) | – |
| PDF revision | r1 | – |

## 2. What the musician does

**Example.**
1. Load Thudi as an FL instrument (16 stereo outputs are available).
2. Load the RHYNO kit.
3. Play pads from the FL piano roll (pad notes per kit) or by clicking pads.
4. Edit a pad: pages BODY / ATTACK / CHAR / STEREO / PLAY on the LCD, 8 knobs, data entry wheel.
5. Set choke groups, Link (e.g. kick triggers 808), Gate mode for the 808 length.
6. Optionally set SOLO (one pad played chromatically) or GÆRRO (vinyl/grit, chop a sample).
7. Save the kit. Render.

**Controls.**
- Global: Master, Bus Drive, Oversample 1× / 2× / 4×, Solo, Gærro, Vinyl, Dirt.
- Per pad (×16, 68 parameters each = 1088 in total): model, pitch / sweep / decay / punch, noise, metal, body, drive, crush, width, tape, cuts, level, pan, output, choke, link, poly, gate …

**Presets.**
- 11 factory kits: 808 CLASSIC, ATLANTA, BOOM BAP, DRILL, ELECTRO, GRIT LAB, HOUSE, LOFI DUST, MEMPHIS, RAGE, RHYNO.
- 48 pad presets.
- User files in `Documents/R4N/Thudi/Kits` and `/Pads/<category>`.

## 3. What it was built on

| Layer | What | Evidence |
|---|---|---|
| Language / framework | C++17, JUCE 8.0.4 (AGPLv3 / commercial) | `CMakeLists.txt` |
| Engine | `src/dsp` (Voice, PadChain, Engine, Models, KitJson, SampleData), no JUCE | – |
| UI | JUCE + Blender-rendered panel assets; LCD drawn live; fonts Kavivanar, VT323, Barlow Condensed (OFL) | README |
| Web | `web/` build of the engine for browsers (gh-pages branch) | repo |

```
cmake -S src/thudi -B build/thudi -G Ninja -DCMAKE_BUILD_TYPE=Release -DTHUDI_JUCE_DIR=deps/JUCE-8.0.4
cmake --build build/thudi --target Thudi_VST3 thudi_dsp_tests thudi_render thudi_snapshot   # ok (305 steps)
thudi_dsp_tests                     # 13 [ok], ALL DSP TESTS PASSED
thudi_snapshot out/                 # ALL CHECKS PASSED, 11 PNGs
thudi_render "<kit>" pattern.txt out.wav 48000   # audit trace (single hit, pads 1+3, overlap, repeat)
pluginval --strictness-level 5 … Thudi.vst3      # SUCCESS
```

## 4. Signal path and ownership

```dot
digraph G { rankdir=TB; nodesep=0.3; ranksep=0.25; node [shape=box, style="rounded,filled", fillcolor="#e7e9f5", fontname="DejaVu Sans", fontsize=11]; edge [fontname="DejaVu Sans", fontsize=9];
midi [label="MIDI note / pad click (lock-free FIFO from UI)", fillcolor="#e8e8e8"];
trig [label="Engine::trigger: choke group · Link (e.g. kick → 808) · mono (Poly = 0) kills active voices"];
alloc [label="Voice pick: free voice of the pad (4/pad; 8 in Solo), else oldest"];
seed [label="seed = seedCounter++ (shared by all pads; 1234 after prepare)", fillcolor="#f7dcdc"];
voice [label="Voice: tone (pitch sweep, punch) + noise/burst + metal (6 partials) + body (2 modal resonators) [+ Sample model]; per-layer envelopes; drift"];
chain [label="PadChain: drive (oversampled) → crush above crossover → width/chorus (mono bass) → tape → cuts → level/pan"];
bus [label="Output bus (1 of 16 stereo pairs)"];
g [label="GaerroFx per bus (gærro mode): vinyl, band limit, crackle, hiss, 12-bit grit"];
m [label="Master × Bus Drive (tanh)"];
out [label="Host outputs", fillcolor="#e8e8e8"];
midi -> trig -> alloc -> voice -> chain -> bus -> g -> m -> out; seed -> voice [style=dashed];
}
```
<p class="foot">Figure 1 — Traced from <code>src/dsp/Engine.cpp</code> (trigger L155-170, choke L133-142, voice pick L145-152, seed L87/L167/L219, Gærro L17-60, master L334-347), <code>Voice.h/.cpp</code> (layers, start L37-90) and <code>PadChain.h</code>.</p>

| Stage | File | Implementation | Provenance | Confidence |
|---|---|---|---|---|
| Plugin wrapper | `src/plugin/PluginProcessor.cpp` | JUCE, APVTS root `PARAMS`, 1088 params, 16 outs | Framework primitive | High |
| Trigger / allocation | `Engine.cpp` | choke, link, mono, 4 voices per pad | Project-specific | High; verified (mono retrigger) |
| Voice synthesis | `Voice.cpp` | additive/subtractive layers, modal body | Custom composition | High |
| Character chain | `PadChain.cpp`, `DspUtil.h` | waveshaping drive, bit/rate crush, chorus, tape, filters | Custom | High |
| Gærro / master | `Engine.cpp` | vinyl FX, tanh bus drive | Custom | High |
| RHYNO kit | `tools/fit_rhyno.py`, `tests/rhyno_targets.json` | parameter fit to measured targets of a reference excerpt | Project process; reference audio not included | High |

## 5. Actual UI

<figure><img src="../out/Thudi/shots/thudi_gui_kick.png" style="max-width:72%"><figcaption>Figure 2 — Pad 1 KICK (BODY page) in the RHYNO kit. Capture: <b>thudi_snapshot</b> (project harness: processor plus editor, headless), Linux build of f05e26f, JUCE 8.0.4, xvfb, 940×1210 (enlarged size; the default size is 677×871). Audit ID THUDI-B1-kick.</figcaption></figure>

<figure><img src="../out/Thudi/shots/thudi_gui_gaerro.png" style="max-width:40%"> <img src="../out/Thudi/shots/thudi_gui_808_env.png" style="max-width:40%"><figcaption>Figure 3 — Gærro mode, and the 808 pad's envelope page (same harness and build). Browser, kits, glow, hat, solo and init views are in <code>out/Thudi/shots/</code>.</figcaption></figure>

**Missing.** FL Studio capture while playing (pad glow), at 100 % and 150 %, plus the multi-output routing in the FL mixer.

## 6. Engineering status

| Topic | Status | Evidence |
|---|---|---|
| Identity | **`R4Nw`** / `Thdi`, bundle `com.r4n.thudi` | `CMakeLists.txt:95-97`; moduleinfo |
| State | APVTS `PARAMS` (1088 params) + kit JSON (`thudi-kit` v1) | code, kit files |
| Determinism | Repeat renders are bit-identical; the seed resets on prepare | audit trace |
| Pad independence | Processing per pad; random variation coupled through the shared seed | audit trace + `Engine.cpp:167,219` |
| Headroom | Single hits up to 1.19 (1.90 with drive off) with the default master | audit trace |
| Tests | 13 DSP checks + snapshot checks; pluginval strictness 5 SUCCESS (Linux). No stress suite. | `out/Thudi/*.log` |

**Rename must preserve.**
- `R4Nw`/`Thdi`.
- All 1088 parameter IDs and the root `PARAMS`.
- The `.thudikit` format and `Documents/R4N/Thudi`.
- The 16-output bus layout.
- Launcher ID `r4n.thudi` and Inno key `{5B1E7C3A-9D24-4F6E-A8C1-2E7F4B9D0C63}_is1`.

## 7. Decision page

| Track | Finding | Severity | Next action |
|---|---|---|---|
| **Naming** | Consistent at 1.0.0; manufacturer code differs from the family. | Low | Display rename only. |
| **UI** | Rendered pad-controller panel; harness captures OK. | Info | Keep; FL capture. |
| **Engine** | Synthesis per pad is sound and deterministic. Seed coupling. Hot output levels. Thin tests. | Medium | **Keep**, **tune** the seeding and gain staging, and add tests. No rebuild indicated. |

**FL Studio listening test (≈15 min).**
1. RHYNO kit, pattern at 88 BPM: kick + 808 link and the Gate length.
2. Hit the snare repeatedly: is the per-hit variation pleasant or random-sounding?
3. Render the full pattern vs each pad soloed on its own output. Do the stems sum to the mix? Expect small differences from the shared seed.
4. Check the master meter for overs.
5. Oversample 1× vs 4× on the hats.
6. Gærro mode on and off.

**Pending owner decisions.**
1. Is per-hit randomness that couples pads acceptable?
2. Default kit levels and master headroom.
3. Upgrade JUCE 8.0.4 to the family version?
4. New name?

## 8. Evidence index

| Claim | Evidence (f05e26f) | Kind |
|---|---|---|
| Trigger → voice → chain → bus path | `src/dsp/Engine.cpp`, `Voice.cpp`, `PadChain.h` | Verified (code) |
| Shared seed counter | `Engine.cpp:87,167,219` | Verified (code) |
| Non-additivity, determinism, mono retrigger, decay times, peaks | `work/out/Thudi/trace/` renders | Verified (this build) |
| No bundled samples | `find` for audio files returns nothing | Verified |
| Tests | `work/out/Thudi/{dsp_tests,snapshot}.log` | Verified |
| RHYNO targets | `tests/rhyno_targets.json` "source" | Verified (document) |
| FL behaviour | – | Unknown |
