# FMX StemDrive changelog

## 0.3.0: a real console

The window looks like a large-format desk: painted steel channel modules
between walnut cheeks, knurled knobs with coloured caps (red Gain, amber Drive,
blue Blend, grey HPF, green Push, brown Duck), stem names on scribble tape, lit
buttons, LED ladders, long-throw faders with a printed dB scale, the slots as
rack units and a leather arm rest.

- **New:** a VU meter on the master (0 VU = a peak of -8 dBFS).
- **Changed:** all channel strips have the same width, an insert's name has a
  line of its own, and a new window opens a little taller so the faders fit.
- **New:** on a high-density screen (150 % scaling and more) the desk scales to the
  window, so a whole strip fits, from Gain to Mute.
- The sound, the parameters, the shortcuts and saved sessions are unchanged.

## 0.2.3 (2026-12-23): published by NutsoSix

The plugins and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists them under NutsoSix after a rescan. StemDrive
Return is 0.8.1 for the same reason and works with every 0.8.0 console.

## 0.2.2 (2026-12-22): Browse no longer freezes

- **Fixed:** clicking **+ insert** or **Browse…** could freeze the plugin until
  you clicked outside the DAW, and then needed a second click. The insert menu
  is now part of the plugin's page, so it cannot block it, and the first click
  opens it. A click elsewhere or Esc closes it.
- **Fixed:** file windows (VST3, .fmx, audio files) now belong to the DAW window
  and come to the front, so they can no longer open behind it. A second click
  on Browse shows the open window instead of starting another.
- The menus in the FMX Space window close on a click on the Space's page.
- The channels scroll vertically when the window is too low to show them whole
  (the insert row was out of reach at the smallest size).

## 0.2.1 (2026-12-22): Reference System on all channels in one click

- New button on the master slot: **Ref System: all Ch outs** in FMX StemDrive
  MO, **Ref System: all channels** in FMX StemDrive. It loads the StemDrive
  Reference System on the master insert and sets it to run on every channel,
  so every direct Ch output (or StemDrive Return) gets it. **Open** shows one
  set of controls for all channels. Click again for the master mix only.
- FMX StemDrive MO: the **Affects** menu and the master hint now name the Ch
  outputs instead of Returns, which MO does not have.
- The sound and saved sessions are unchanged.

## 0.2.0 (2026-12-21): StemDrive Reference System

- **StemDrive Reference System**, a new built-in insert: the mix (on the
  master) or one stem (on a channel insert) plays on an ultra-high-end hi-fi
  rig in a listening room. Full-range towers near the front wall, linear
  monoblocks, low-loss cabling; the same house model as Aether NAM 0.15.0's
  Cab stage. Controls **Room** (early reflections, 7 to 27 ms), **Stage**
  (width with a locked centre), **Wall Bass** (0 to +5 dB at 90 Hz),
  **Level** and **Mix**. Zero latency, no compression, no added distortion.
- Load it with the new **Ref System** button on the master slot, or from any
  channel's **+ insert** menu. It is saved with the session. Both FMX
  StemDrive and FMX StemDrive MO have it.

## 0.1.2 (2026-12-21): FMX StemDrive MO

- **FMX StemDrive MO: the console as a multi-out instrument.** A second
  plugin (VST3 instrument, code FSdM) with one DAW output per channel
  (**Ch 1 … Ch 16**) plus **Master**. Every stem leaves on its own output in
  the same buffer: no StemDrive Return, no send bus, no cross-track timing.
  The song comes in on its **Audio In** sidechain input (Ableton: the device's
  Sidechain section; Cubase: Activate Side-Chain). Each channel's **Out** is
  Direct Out (default), Both or Master; a Ch output switched off in the DAW
  falls back to Master and the strip says so.
- **AUDIO IN** in MO's header shows whether the DAW has switched the sidechain
  input on and whether audio arrives (off in DAW / silent / level), so a
  routing problem is visible in the plugin window.
- The installer has an **FMX StemDrive MO** component (on by default).

## 0.1.1 (2026-12-21): StemDrive Return 0.8.0

- **StemDrive Return 0.8.0: console first = guaranteed zero latency.** Route
  the console's track into the Return track's input (Ableton: *Audio From* =
  the console's track, *Monitor* = In). The DAW then has to process the console
  first, so the stem for this buffer is always ready: no waiting, no fallback.
  The Return checks the order on every buffer and shows it in green ("Console
  runs first"); it ignores whatever arrives at its input.
- **Same-thread fallback.** When the console is queued behind a Return on the
  same thread, waiting cannot help: the Return no longer waits (it used to
  spend up to 70 % of a buffer, 4 times, before giving up) and switches to
  Low (1 block) after 2 buffers.
- **Zero comes back by itself** once the console runs first for 64 buffers in
  a row (backing off up to 4096 if the DAW keeps changing the order).
- The Return window shows the order (console first / other core / Return
  first) and a routing tip.
- Send bus: the console now publishes its audio thread in what was padding, so
  the bus layout and size are unchanged and older consoles and Returns still
  work with the new ones (older consoles just don't get the same-thread
  fallback).
- LICENSE.txt now links FMX StemDrive's own source download (it pointed at
  StemDrive Console 0.7.1's).

## 0.1.0 (2026-12-20)

First release: FMX Host 0.5.5 merged into StemDrive Console 0.7.1 as a new
plugin (code FSdC). FMX Host and StemDrive Console stay separate and unchanged.

- **FMX Spaces in the insert slots** (every channel and the master): effect
  Spaces process the stem; instrument Spaces play the MIDI sent to the console
  and the insert engine's Mix layers them with the stem. Each Space opens in
  its own window with its Flow UI, as in FMX Host. MIDI positions are scaled
  when the insert is oversampled. Spaces and their state are saved with the
  session.
- **Gain per channel, 0 to +65 dB, default 0 dB**: DriveQuad's mic-pre in front
  of StemDrive's drive curves, not level compensated (0 dB = unity, the line
  level NAM expects).
- **No NAM**: StemDrive NAM and FMX Host's NAM stage are removed (Aether NAM
  comes with s3060-AN-Synergy). A `.nam` in a Space's sample slot plays dry.
- The console now takes MIDI (for the instrument Spaces).
- Same send bus as StemDrive Console: StemDrive Return 0.7.1 is included.

Everything else is StemDrive Console 0.7.1: StemDrive Split / Drums, LALAL.AI
and Acon hosting, key / push / duck, insert engine, master insert scopes,
StemDrive Returns, standalone with ASIO.
