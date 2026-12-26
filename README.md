# FMX StemDrive

<img src="docs/icon.png" width="96" align="right" alt="">

**FMX Host merged into StemDrive Console.** A Windows stem console (VST3 and a
standalone app with ASIO) that splits a stereo mix into up to 16 stems, gives
every stem its own **+65 dB Gain** and drive channel, and runs **Flow `.fmx`
Spaces** in its inserts: effect Spaces on a stem, instrument Spaces played by
the MIDI you send to the console.

![FMX StemDrive](docs/console.png)

## Download

Get **FmxStemDrive-0.3.0-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/fmx-stemdrive/releases/latest).
It installs FMX StemDrive, FMX StemDrive MO and StemDrive Return (VST3), the standalone app and
the manual. A portable zip and the full source are on the same page.

Requirements: Windows 10/11 x64 and the Microsoft Edge WebView2 Runtime
(built into Windows 11).

## New in 0.3.0: a real console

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

## New in 0.2.3: published by NutsoSix

The plugins and the installer now name NutsoSix as the publisher (was
Noizefield). Plugin IDs, the sound and saved sessions are unchanged. A DAW that
sorts plugins by maker lists them under NutsoSix after a rescan. StemDrive
Return is 0.8.1 for the same reason and works with every 0.8.0 console.

## New in 0.2.2

- **Browse no longer freezes the plugin.** One click on **+ insert** opens the
  menu, and file windows always open in front of the DAW.
- **Ref System on every channel in one click** (from 0.2.1): **Ref System: all
  Ch outs** in FMX StemDrive MO, **Ref System: all channels** in FMX StemDrive,
  with one set of controls for all of them.

## New in 0.2.0: StemDrive Reference System

A new built-in insert plays the mix (on the master) or one stem (on a channel
insert) on an **ultra-high-end hi-fi rig in a listening room**: full-range
towers near the front wall, linear monoblocks, low-loss cabling. It is the
same house model as Aether NAM 0.15.0's Cab stage; no product is measured or
named.

- **Room**: early reflections from the side and back walls (7 to 27 ms).
- **Stage**: width with a locked centre, so the speakers "disappear".
- **Wall Bass**: boundary bass from the front wall, 0 to +5 dB at 90 Hz.
- **Level** and **Mix**.

Zero latency, no compression, no added distortion. Load it with the
**Ref System** button on the master slot or from any channel's **+ insert**
menu. Both FMX StemDrive and FMX StemDrive MO have it.

## New in 0.1.2: FMX StemDrive MO (multi-out instrument)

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

Setup for Ableton Live and Cubase: [docs/USER_MANUAL.md](docs/USER_MANUAL.md), section *FMX StemDrive MO*.

## New in 0.1.1: StemDrive Return 0.8.0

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

## What it does

- **Flow Spaces as inserts.** Any channel insert or the master insert can hold
  a `.fmx` Space. Effect Spaces process the stem. Instrument Spaces play the
  console's MIDI input, and the insert's Mix layers them with the stem. Each
  Space opens in its own window with its own Flow UI, as in FMX Host.
- **Gain, 0 to +65 dB, per channel.** A mic-pre style gain in front of the
  drive curves, not level compensated. It defaults to 0 dB (unity, the line
  level a NAM capture expects). Turn it up for the hot, saturated console sound.
- **Everything from StemDrive Console 0.7.1**: the zero-latency StemDrive Split
  (14 stems) and StemDrive Drums (6), LALAL.AI / Acon Remix hosting, Clean /
  Classic / Asymmetric / Hard drive with Blend and HPF, stem-to-stem sidechain
  (Push / Duck), an insert engine with oversampling, trims, band and M/S split
  and mix, a master insert, and **StemDrive Return** to put any stem on its own
  DAW track.

FMX StemDrive has no NAM of its own. For the NAM engine of
[Aether NAM](https://github.com/NutsoSix/aether-nam), see
[s3060-AN-Synergy](https://github.com/NutsoSix/s3060-an-synergy): SECTOR 3060
with this console and a four-slot Aether NAM morph built in.

The manual is in [docs/USER_MANUAL.md](docs/USER_MANUAL.md).

## License

GNU AGPLv3 (see [LICENSE](LICENSE)); third-party parts in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). Flow and Flow Music are
names of their owners; FMX StemDrive is not affiliated with them.
