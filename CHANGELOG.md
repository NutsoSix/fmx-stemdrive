# FMX StemDrive changelog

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
