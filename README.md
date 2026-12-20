# FMX StemDrive

<img src="docs/icon.png" width="96" align="right" alt="">

**FMX Host merged into StemDrive Console.** A Windows stem console (VST3 and a
standalone app with ASIO) that splits a stereo mix into up to 16 stems, gives
every stem its own **+65 dB Gain** and drive channel, and runs **Flow `.fmx`
Spaces** in its inserts: effect Spaces on a stem, instrument Spaces played by
the MIDI you send to the console.

![FMX StemDrive](docs/console.png)

## Download

Get **FmxStemDrive-0.1.0-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/fmx-stemdrive/releases/latest).
It installs FMX StemDrive and StemDrive Return (VST3), the standalone app and
the manual. A portable zip and the full source are on the same page.

Requirements: Windows 10/11 x64 and the Microsoft Edge WebView2 Runtime
(built into Windows 11).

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
