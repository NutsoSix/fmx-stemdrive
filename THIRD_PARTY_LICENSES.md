# Third-party software

FMX StemDrive includes the following third-party components.

## FMX Host and StemDrive Console

FMX StemDrive is built from the sources of FMX Host 0.5.5 and StemDrive
Console 0.7.1 (Noizefield / NutsoSix, AGPLv3).

## Wasmtime

https://github.com/bytecodealliance/wasmtime - Apache License 2.0 with LLVM
exception. Runs the Flow Spaces' DSP (WebAssembly) natively. Statically linked.

## Microsoft Edge WebView2

The Spaces' UI and the console window use the WebView2 runtime installed on
Windows (static loader from the WebView2 SDK, BSD-style license, Copyright
Microsoft Corporation).

## JUCE 9.0.1

https://github.com/juce-framework/JUCE

Used under the GNU Affero General Public License v3 (JUCE's open-source
option). FMX StemDrive as a whole is therefore licensed under the AGPLv3
(see LICENSE.txt).

## VST3 SDK (bundled with JUCE)

https://github.com/steinbergmedia/vst3sdk - MIT License, Copyright (c) 2025
Steinberg Media Technologies GmbH.

## ASIO interface headers (bundled with JUCE, standalone app only)

Steinberg ASIO SDK headers, used under the GNU General Public License v3,
which combines with the AGPLv3. ASIO is a trademark of Steinberg Media
Technologies GmbH.

Flow and Flow Music are names of their owners; FMX StemDrive is not affiliated
with them. It loads `.fmx` files that you made or have the right to use.
