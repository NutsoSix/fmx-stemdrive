# FMX StemDrive 0.3.0: User Manual

FMX StemDrive is **FMX Host 0.5.5 merged into StemDrive Console 0.7.1**: the
stem console (separators, a drive channel per stem, sidechain key, inserts,
master insert, StemDrive Returns) can now run **Flow `.fmx` Spaces** in its
insert slots, and every channel has DriveQuad's **+65 dB Gain** back in front of
its drive.

FMX Host and StemDrive Console are separate plugins and stay installed and
unchanged, so old sessions keep working.

**What is new compared with StemDrive Console 0.7.1**

- **FMX Spaces as inserts.** Any channel insert or the master insert can hold
  a Flow Space: an **effect Space** processes the stem, an **instrument Space**
  plays the MIDI you send to the console. See *FMX Spaces* below.
- **Gain, 0 to +65 dB, per channel** (DriveQuad's mic-pre). It defaults to
  **0 dB**, the right level for a NAM capture later on, and you turn it up for
  the hot, saturated console sound. See *Channel strip*.
- **No NAM inside.** StemDrive NAM and FMX Host's NAM stage are left out:
  Aether NAM's engine comes with **s3060-AN-Synergy** (FMX StemDrive + SECTOR
  3060 + Aether NAM). A `.nam` file in a Space's sample slot plays dry here.
- **Same send bus as StemDrive Console**, so StemDrive Return (included) works
  with FMX StemDrive. If you run StemDrive Console and FMX StemDrive in the same
  project, give them different **SEND** buses.

## Signal flow

```
                 ┌─ stem 1 ─ Gain ─ Drive ─ Insert 1 ─ Duck/Level ─┐
input ─ Slot A ──┼─ stem 2 ─ Gain ─ Drive ─ Insert 2 ─ Duck/Level ─┼─ sum ─ Master insert ─ Master level ─ out
 (separator)     └─ Drum ── Slot B (drum splitter) ─ Kick / Snare / Hi-Hat / ... ─ (each its own channel)
DAW sidechain ───────── key source for any channel
```

## Slots

| Slot | What goes there | Buttons |
|---|---|---|
| **A, Stem separator** | **StemDrive Split** (built in, 14 stems, zero latency), LALAL.AI Stem Separator (7 stems) or Acon Remix (5 stems), or any VST3 with stem output buses | StemDrive Split · LALAL.AI · Acon Remix · Browse… · Open · ✕ |
| **B, Drum splitter** | **StemDrive Drums** (built in, 6 stems, zero latency) or Acon Remix Drums (6 stems). It is fed by slot A's **Drum** stem, which is then replaced by Kick, Snare, Hi-Hat, Cymbals, Toms and Drum Other. With slot A empty, it splits the full input. | Acon Remix Drums · Browse… · Open · ✕ |
| **M, Master insert** | **StemDrive Reference System** (built in, see below), an **FMX Space** or any VST3 effect (limiter, mastering EQ, tape...). **Affects: master mix only** runs it on the summed master. **Affects: all channels + Returns** runs it on every channel, including the ones on StemDrive Returns (see below) | Ref System · Ref System: all channels · FMX Space… · Browse… · Open · ✕ · Bypass · Affects |
| **Insert (per channel)** | An **FMX Space** (effect or instrument), the **StemDrive Reference System** or any VST3 effect on that one stem, after the drive | + insert · ◱ open · ✕ · B bypass · ⚙ engine |

**Open** shows the hosted plugin's own window. It floats above the DAW, and
closing it only hides it. Channels are rebuilt automatically whenever slot A or
B changes. Typical channel counts:

| Slot A | Slot B | Channels |
|---|---|---|
| empty | empty | 1 (Full Mix) |
| **StemDrive Split** | empty | **14**, zero latency (see below) |
| empty | **StemDrive Drums** | 6: Kick, Snare, Toms, Hi-Hat, Cymbals, Room (input = a drum bus) |
| Acon Remix | **StemDrive Drums** | 10: Vocals, Piano, Bass, Kick, Snare, Toms, Hi-Hat, Cymbals, Room, Other |
| LALAL.AI | empty | 7: Vocal, Drum, Bass, Electric Gtr, Acoustic Gtr, Piano, Residual |
| LALAL.AI | Remix Drums | 12: the Drum channel becomes 6 drum channels |
| Acon Remix | Remix Drums | 10: Vocals, Piano, Bass, Kick, Snare, Hi-Hat, Cymbals, Toms, Drum Other, Other |

When a separator is loaded fresh (not from a saved session), every stem it
offers is switched on. LALAL.AI starts with only "Vocal" enabled on its own.
You can switch stems off again in its window.

## StemDrive Split and StemDrive Drums (built in, zero latency)

**What they are.** LALAL.AI and Acon Remix are machine-learning separators.
They "recognise" a voice or a guitar and need lookahead, which is where their
latency comes from. StemDrive Split works differently. It is filter DSP that
needs no lookahead, so it adds **zero latency**. Each stem is a *region* of
the mix:

- 5 frequency bands, split by Linkwitz-Riley crossovers,
- each band split into its **attacks** (transients) and its **sustain**,
- each sustain part split into **centre** and **sides**.

| # | Stem | Region |
|---|---|---|
| 1 | Sub Kick | attacks below ~70 Hz |
| 2 | Sub Bass | sustain below ~70 Hz |
| 3 | Kick | attacks 70–250 Hz |
| 4 | Bass | sustain 70–250 Hz, centre |
| 5 | Low Wide | sustain 70–250 Hz, sides |
| 6 | Snare Body | attacks 250 Hz–2.5 kHz |
| 7 | Vocal | sustain 250 Hz–2.5 kHz, centre |
| 8 | Keys Gtr Wide | sustain 250 Hz–2.5 kHz, sides |
| 9 | Snare Crack | attacks 2.5–7.5 kHz |
| 10 | Vocal Presence | sustain 2.5–7.5 kHz, centre |
| 11 | Synth Gtr Wide | sustain 2.5–7.5 kHz, sides |
| 12 | Hi-Hats | attacks above 7.5 kHz |
| 13 | Air | sustain above 7.5 kHz, centre |
| 14 | Ambience | sustain above 7.5 kHz, sides (reverb, width) |

The names say what usually lives in each region. They are **not** isolated
instruments: "Vocal" also carries whatever else sustains in the centre mids. To
hear one instrument on its own, use LALAL.AI or Acon. StemDrive Split is for
shaping a mix by its parts, with no delay: drive the kick attacks, duck the
sides, compress only the vocal region, widen the ambience. You can do this
live too.

**It adds up.** With every channel at 0 dB and Clean, the 14 stems sum back to
the original mix (flat within 0.1 dB, measured 35 Hz–10 kHz). Nothing is lost
or doubled.

**Settings** (slot A → **Open**): the four crossover frequencies, **Transient
Sensitivity** (how much of each hit counts as attack) and **Transient Length**
(how long an attack lasts).

**StemDrive Drums** (slot B) uses the same method on a drum signal. With Acon
Remix in slot A it splits Remix's Drums stem. With slot A empty it splits the
whole input, so put it on a drum bus. Stems: **Kick** (below ~120 Hz),
**Snare** (attacks 120 Hz–6 kHz), **Toms** (sustain 120–500 Hz), **Hi-Hat**
(attacks above 6 kHz), **Cymbals** (sustain above 6 kHz), **Room** (sustain
500 Hz–6 kHz). Its crossovers are adjustable too.

StemDrive Split + StemDrive Drums together makes no sense: Split has no drum
stem to hand over, so the drum splitter would get the full mix.

## StemDrive Reference System (0.2.0, built in, zero latency)

Plays the mix, or one channel, on an **ultra-high-end hi-fi rig in a listening
room**: tall full-range towers near the front wall, high-power monoblocks
behind a very linear preamp, low-loss cabling. It is the same house model as
Aether NAM 0.15.0's Cab stage (Speakers = Reference system). No product is
measured or named.

Load it with **Ref System** on the master slot, or from any channel's
**+ insert** menu (*StemDrive Reference System*). **Open** shows its controls.

**On every channel at once (0.2.1):** click **Ref System: all channels** on the
master slot (**Ref System: all Ch outs** in FMX StemDrive MO). Every channel
then runs through its own copy, including channels that leave on their own Ch
output or a StemDrive Return, and **Open** on the master slot shows one set of
controls for all of them. The button is lit while this is on; click it again to
go back to the master mix only. It is a shortcut for loading the Reference
System on the master slot and choosing **Affects: all channels**, so it
replaces whatever plugin is in the master slot. A channel that also has the
Reference System in its own insert plays through it twice.

| Control | What it does |
|---|---|
| **Room** (30 %) | Early reflections from the side and back walls: 8 taps, 7 to 27 ms, crossed between the channels, each darker than the last. Depth without a reverb tail. |
| **Stage** (50 %) | Width: the centre stays locked (Mid untouched, the sides' lows under 120 Hz stay narrow), the sides go from 0.85x to 1.35x. The speakers "disappear". |
| **Wall Bass** (50 %) | Boundary bass from the front wall: a low shelf at 90 Hz, 0 to +5 dB. |
| **Level** (0 dB) | Output trim, -12 to +12 dB. |
| **Mix** (100 %) | Dry / reference system. |

The voicing stays fixed: deep extension (18 Hz, 4th order), +0.6 dB of
lower-mid weight at 180 Hz, a relaxed presence region (-1 dB at 2.8 kHz) so a
loud midrange never shouts, and +1.5 dB of ribbon-tweeter air above 11 kHz.
The chain has no compression and adds no distortion: dynamics are left alone.
It is DSP (filters and short delays), so it adds no latency.

## Channel strip

| Control | Range | What it does |
|---|---|---|
| **Gain** | 0 to +65 dB (default 0 dB) | DriveQuad's mic-pre gain, in front of everything. **Not** level compensated: +20 dB of Gain is 20 dB louder and hits the drive curve 20 dB harder. 0 dB = unity, the line level a NAM capture (Aether NAM True Input 0 dB) expects. |
| **Drive** | 0 to +36 dB | Pushes the stem into the drive curve. Output is level compensated, so it adds saturation, not loudness. |
| **Mode** | Clean / Classic / Asymmetric / Hard | Clean = no saturation. Classic = DriveQuad's symmetric tanh (odd harmonics). Asymmetric = DriveQuad's even-harmonic curve with transient softening. Hard = clipper. |
| **Blend** | 0 to 100 % | Parallel drive: dry / driven mix. |
| **HPF** | Off to 400 Hz | 18 dB/oct high-pass after the drive. |
| **Key** | Off / DAW sidechain / any stem | Which signal drives this channel's sidechain. Stems are keyed **before** their drive, so e.g. *Bass keyed by Kick* follows the raw kick. |
| **Push** | 0 to 100 % | Key adds up to +12 dB of extra drive when the key is loud. |
| **Duck** | Off to 24 dB | Key lowers the channel level (pumping / make room for the kick). |
| **Insert** | | An FMX Space or a VST3 effect after the drive, before ducking. |
| **Fader** | -24 to +12 dB | Channel level. |
| **M / S** | | Mute / solo. |

Knob caps are coloured by job: red Gain, amber Drive, blue Blend, grey HPF,
green Push, brown Duck. The master also has a VU meter (0 VU = a peak of -8 dBFS).
The meter shows the channel level. The thin blue bar shows the key level, and
red from the top shows the duck reduction. **Key Attack / Release** (top right)
set the timing for every key.

## Sidechain in Cubase

1. Insert StemDrive Console on the track or bus.
2. In the plugin's title bar, click **Activate Side-Chain** (the sidechain icon).
3. On the source track, add a send (or route its output) to **StemDrive Console - Sidechain**.
4. On a channel, set **Key: DAW sidechain** and turn up **Push** or **Duck**.

The **DAW SIDECHAIN** LED in the header lights when sidechain audio arrives.
Ableton Live: choose the source in the plugin's sidechain dropdown.

## Every channel on its own DAW track: StemDrive Return

StemDrive Console **sends** every channel. **StemDrive Return** is a small
insert effect: put one on an ordinary audio track per stem, pick the channel,
and that track plays the stem. You mix, EQ, automate, bus and bounce each stem
in the DAW like any other track. This works the same way in Cubase, Ableton
Live and any other VST3 host, with no multi-out or instrument routing.

**Setup (Cubase and Ableton alike)**

1. Put **StemDrive Console** on the song's audio track, as before. Load a separator in slot A (and Remix Drums in slot B if you want).
2. Make one new **audio track** per stem. Leave it empty: no input, no clip needed.
3. Insert **StemDrive Return** on each. A fresh Return picks the next free channel by itself. You can also choose the channel in its list, which shows the stem names (1 · Vocal, 2 · Drum …).
4. Press play. Each Return track plays its stem. Name the tracks after the stems.

- **Cubase**: if you record-arm a Return track, set its input to *No Bus* or leave the track unarmed. The Return replaces whatever comes in.
- **Ableton**: set each Return track's *Audio From* to **the console's track** and *Monitor* to **In** (Return 0.8). Live then always processes the console first, which gives **guaranteed zero latency** (see *Return latency* below). The Return replaces whatever arrives at its input, so you don't hear the console's mix twice. *No Input* still works, with Zero left to the DAW's order.

**Out (per channel on the console)**

| Out | Goes to |
|---|---|
| **Auto** (default) | the channel's Return when one is playing it, otherwise the console master. Nothing is lost or doubled. |
| **Master** | console master only (nothing on the Return) |
| **Return n** | Return only. The strip warns in red if no Return plays it. |
| **Return n + Master** | both |

The strip shows where each channel goes (**→ Return 3** in green). The header
**SEND** shows the bus and how many channels are on Returns.

**Send bus**: *Bus 1* by default. With two StemDrive Consoles in one project
(two songs), put the second on *Bus 2* and set its Returns to Bus 2 too. If two
consoles claim the same bus, the header says so in red.

**Return latency** (0.6.0): the **Latency** menu on each Return.

| Mode | Delay | How |
|---|---|---|
| **Zero latency** (default) | none | The Return plays the console's audio from the same buffer. If the DAW runs the Return's track at the same time as the console's track on another CPU core, the Return waits the fraction of a millisecond the console needs. |
| **Low (1 block)** | one buffer | Works in any processing order. |
| **Safe (2 blocks)** | 2 buffers, at least 1024 samples | The 0.5 behaviour. |

Zero latency needs the DAW to process the console before, or alongside, the
Return tracks.

**Console first (Return 0.8): guaranteed zero.** Route the console's track into
each Return track's input (Ableton: *Audio From* = the console's track,
*Monitor* = In). A track that feeds another must be processed first, so the
console's audio for this buffer is always ready when the Return starts. Nothing
waits and nothing can fall back. The Return checks this on every buffer and
shows it in green: **"Console runs first: zero latency on every block"**.

**Without that routing**, the DAW chooses the order:

- It runs the console at the same time on another core: Zero still works, and
  the Return waits the fraction of a millisecond the console needs ("zero
  latency (other core)", with a routing tip in amber).
- It runs a Return first, on the same thread as the console: Zero cannot work
  there. The Return sees that the console is queued behind it, so it doesn't
  wait (no stalled DAW thread). After 2 such buffers it switches to
  **Low (1 block)** and says so in amber. With a console older than 0.8 (one
  that doesn't publish its thread), it waits instead and switches after 4 late
  buffers, as before.
- Fix the routing later and Zero **comes back by itself** once the console has
  run first for 64 buffers in a row (each further return asks for twice as
  many, up to 4096, so a DAW that keeps changing order settles on Low).
  Choosing Zero in the menu again resets this.

So for a truly zero-latency chain:

- slot A: **StemDrive Split**, or Acon Remix, or empty (not LALAL.AI, which needs about 0.6 s),
- inserts without lookahead, and oversampling off or **Min phase** (a few samples),
- Returns on **Zero latency**, fed by the console's track (green line in the Return).

The header then shows **LATENCY 0 · ZERO**.

**Timing in Low / Safe**: each Return reads the console a fixed delay behind
and reports that delay, plus the stem latency, to the DAW. Delay compensation
then lines every Return track up sample-exactly with the rest of the project.
All modes follow locates, loops and transport start within a few buffers.

**Bouncing**: render or export as usual. The Returns follow an offline export
too, because the console and the Returns run in the same DAW processing pass.
Freezing a Return track works only while the console track plays.

**Master insert on the Returns** (0.4.0): set the master slot to **Affects: all
channels + Returns**. Every channel then gets its own copy of the master insert,
after its level fader and before it splits to the Return and the master. Edit
the insert with **Open** as usual: the copies follow its parameters 20 times a
second, and other settings (a loaded model or preset) within about a second.
Bypass applies to all copies. Things to know:

- Each copy works on one stem. EQ, saturation and tape sound the same as on the
  sum. A compressor or limiter reacts to each stem on its own, so you don't get
  the "glue" of one compressor on the whole mix. For that, route the Return
  tracks to a group / bus track in the DAW and put the compressor there.
- CPU: one instance per channel (up to 16 with LALAL + Remix Drums). Since
  0.5.0 the channels run on several CPU cores at once (see Multi-core below),
  and a muted channel skips its copy. With a heavy insert such as Aether NAM,
  putting one instance on each Return track in the DAW is still the lightest
  option, because the DAW spreads its tracks over all cores too.
- A knob move on the master insert no longer reloads the copies (0.5.0). A
  full reload happens only for settings that are not parameters, such as
  loading a new model or IR.
- Delay compensation is automatic: the master insert's latency is added to what
  every Return reports, so the DAW keeps the Return tracks in line with the
  rest of the project.

**Multi-core** (0.5.0): the menu under the master slot reads **CPU: multi-core**
(the default) or **CPU: single core**. In multi-core mode each channel's chain
(drive, its insert, level, and its master insert copy) runs on its own CPU core
inside one audio buffer, and the console then mixes and sends as before. The
sound is identical, sample for sample. It only kicks in when hosted inserts are
loaded. If a hosted plugin misbehaves (crackles, crashes), switch to single core.
The separator (LALAL.AI / Remix) still runs on one core.

## Every channel on its own DAW track: FMX StemDrive MO (multi-out instrument)

**FMX StemDrive MO** is the same console as an **instrument** with one DAW
output per channel (**Ch 1 … Ch 16**) plus **Master**. Each stem leaves the
plugin on its own output, inside the same buffer, so there is no StemDrive
Return, no send bus and no cross-track timing at all. It is a second plugin
next to FMX StemDrive; use whichever routing suits the session.

Why an instrument: Cubase and Ableton only give the extra outputs of an
*instrument* their own mixer tracks. An insert effect always has one stereo
output. So the song comes in through the instrument's **Audio In** sidechain
input instead of its track.

**Ableton Live**

1. Put **FMX StemDrive MO** on a **MIDI track**.
2. Open the device's **Sidechain** section (the triangle in its title bar) and
   set **Audio From** to the song's track (Post FX).
3. On the song's track set **Audio To** to **Sends Only**, so you don't hear it
   twice (the console's Master output carries anything left on Master).
4. Make one audio track per stem: **Audio From** = the MIDI track, then
   **FMX StemDrive MO | Ch 1** (Ch 2, …), **Monitor** = **In**.
5. Load a separator in slot A (StemDrive Split for zero latency).

**Cubase**

1. Add an **Instrument Track** with FMX StemDrive MO.
2. In the VST Instruments rack (F11), click the outputs button and activate
   **Ch 1 … Ch n**. Each becomes its own mixer channel.
3. In the plugin window's title bar, click **Activate Side-Chain**.
4. Route the song's audio track to the side-chain input (Output Routing, or a
   send to **FMX StemDrive MO – Side-Chain**).

**Each channel's Out** chooses: **Direct Out** (default: its own Ch n),
**Both** (Ch n and the console Master) or **Master** (only the console's sum).
If the DAW has Ch n switched off, the channel falls back to Master, and its
strip says so in red ("Ch n off in DAW → master").

**What the header shows** (use it when a step above doesn't work):

- **MULTI-OUT x / n**: how many channels are going out on their own Ch output.
- **AUDIO IN**: what arrives on the sidechain input. **off in DAW** = the DAW has
  not switched the input on (Ableton: no *Audio From* in the Sidechain section;
  Cubase: side-chain not activated). **silent** = it is on but nothing plays
  into it (check the song track's routing and that the song is playing). A dB
  value = the song arrives.

The DAW's output names stay "Ch 1", "Ch 2" …: VST3 cannot rename them. The
console window shows which stem is on which Ch number. MO has no send bus, so
StemDrive Returns stay silent with it.

## Insert engine (0.6.0): Blue Cat style tools for every insert

Hosted plugins often sound more "analog" inside Blue Cat PatchWork or MB-7
Mixer. That is not because those hosts change the plugin's DSP. They feed the
plugin better: at a higher sample rate, at the right level, and only the part
of the signal it should touch. StemDrive now does the same for every channel
insert and for the master insert. Click **⚙** next to an insert (or
**⚙ Engine** on the master slot):

| Control | What it does | Why |
|---|---|---|
| **Oversampling** Off / 2x / 4x / 8x / 16x | The plugin runs at 2–16 times the session rate (at 48 kHz, 4x = 192 kHz). StemDrive filters up and down around it. | Saturation and fast compression create harmonics above Nyquist. At 44.1/48 kHz they fold back down as harsh aliasing ("digital glare"). Oversampled, they are filtered out instead, so the top end saturates more smoothly. Most useful on older analog models without their own oversampling: 1176 / LA-2A / Neve / SSL-style plugins, tape, amps, clippers. |
| **Oversampling filter** | **Min phase**: a few samples of latency (4x ≈ 6 samples, 0.13 ms). **Linear phase**: no phase shift, more latency. | Min phase for tracking and live use, linear phase for mixing or mastering. |
| **In trim / Out trim** | Gain before / after the plugin, ±24 dB. **Link trims** (on by default): the output undoes the input trim, so you change only how hard the plugin is driven, not the level. | Analog models are calibrated to −18 dBFS = 0 VU. Hot digital levels slam their transformers and tubes too hard. |
| **Gain stage to −18 dBFS** | One click: sets the input trim so the plugin sees about −18 dBFS RMS (play the song first). | The analog sweet spot: weight and glue, not choked distortion. |
| **Band** Full / Above crossover / Below crossover + **Crossover** 20 Hz–2 kHz | The plugin gets only the part above (or below) the crossover. The rest bypasses it, delay compensated. | "Above 100 Hz" keeps kick and sub energy from pumping a compressor or smearing a saturator: sub protection, as with MB-7. |
| **Stereo** Stereo / Mid only / Side only / Mid on L, Side on R | Mid only: the plugin processes the centre and the sides pass by. Side only: the reverse. M/S: the plugin gets Mid on its left input and Side on its right. | Drive the centre punch harder while the stereo edges stay wide and clean. |
| **Mix** 0–100 % | Parallel blend with the dry signal, delay compensated. | Dense, driven plugin under untouched transients, for plugins without their own dry/wet. |

The panel shows the level going into the plugin, the rate it runs at, and the
engine's latency. The strip shows a short summary under the insert (e.g.
`4x · in -6.0 dB · > 100 Hz · 70%`). All of these settings are automatable
DAW parameters ("Insert 3 Mix", "Master Oversampling", ...). The console
reports the extra latency of oversampling and of the plugin to the DAW, and
lines every channel up. Changing the oversampling factor re-prepares the plugin
at the new rate, so you hear a short dropout.

The master insert's engine settings also apply to its per-channel copies
(**Affects: all channels + Returns**).

CPU: a plugin at 4x uses roughly 4 times its normal CPU, and at 16x roughly 16
times. Use 2x–4x for most plugins and save 8x–16x for heavy clipping. Multi-core
spreads the channels over your cores.


## Latency

The console lines up all stems (separator, drum splitter, insert engines and
inserts) and reports the total latency to the DAW, which compensates on
playback. The header shows it (**0 · ZERO** when there is none). Measured here:

- **StemDrive Split / StemDrive Drums**: 0 samples.
- **LALAL.AI**: about 0.6 s with all stems on (it reports 5.2 s with only Vocal on).
- **Acon Remix**: the current version reports 10240 samples (0.21 s at 48 kHz).
- **Insert engine**: 0 without oversampling. 4x min phase ≈ 6 samples. Linear phase adds more (the panel shows it).

Live monitoring through LALAL.AI will be heard late. Use it on playback/mix.
For live work use StemDrive Split. To print the stems as audio, record the
Return tracks or export. Offline export also works.

## Offline bounce

The console passes the DAW's offline/real-time render flag to every hosted
plugin, so LALAL.AI's "Auto" processing mode can switch to its offline
quality during an export.

## Sessions

Each hosted plugin's file path and full state are saved in the DAW session.
If a plugin is missing when the session opens, the header says which one.

## FMX Spaces

Click **+ insert** on a channel (or **FMX Space…** / **Browse…** on the master)
and pick:

| Menu item | What you get |
|---|---|
| **FMX Space (.fmx file)…** | Choose a `.fmx` file. FMX StemDrive reads its type and loads it as an effect or an instrument Space. |
| **Empty FMX Effect Space** | An empty effect Space. Its window opens; load or drop a `.fmx` there. |
| **Empty FMX Instrument Space** | The same, as an instrument. |
| **Browse VST3…** | Any VST3 effect, as before. |

**◱ / Open** shows the Space's own window: its Flow UI, exactly as in FMX Host
(Load .fmx…, drag and drop of samples, SoundFonts and S-50 disks, SoundFont
shaping, web mode). Its 64 parameters belong to the Space, not to the console.

**Effect Spaces** get the stem after Gain and Drive, and give back their
output.

**Instrument Spaces** have no audio input. They play the **MIDI that reaches
the console**: in Cubase, set a MIDI track's output to *FMX StemDrive*; in
Ableton, set a MIDI track's *MIDI To* to the track with FMX StemDrive. Every
instrument Space in the console hears the same notes. The insert engine's
**Mix** (⚙) layers it with the channel's own audio: Mix 100 % = only the Space,
50 % = stem and Space together. Notes stay on time with the insert oversampled.

Limits of 0.1.0:

- A Space's **sidechain modes** (FMX Host Effect's Off / Key / Replace / Mix)
  are off inside the console. Use the console's own Key / Push / Duck instead.
- *Master insert: all channels* runs one copy of the Space per channel. Heavy
  sampler Spaces cost that much more CPU.
- A Space that models vintage hardware may have its own hiss with no notes
  playing, exactly as in FMX Host.

## Tests (developers)

Configure with `-DFMXSTEMDRIVE_BUILD_TESTS=ON` (and `-DFMXSTEMDRIVE_FIXTURES_DIR=<folder>`
with an effect and an instrument test Space) and run `FmxStemDriveTests.exe`.
It checks Gain (range, unity default, +20 dB uncompensated, +65 dB held by the
curve), that no NAM insert is left, an effect and an instrument Space on inserts, their windows, MIDI to instrument Spaces at 1x and 2x
oversampling, Mix layering, and session restore of Spaces and Gain.
