# Third-party notices – Castaway Pixels

Castaway Pixels includes the following third-party software. Each component is distributed under its own license. The full license texts are installed with Castaway Pixels in the `licenses` folder (e.g. `C:\Program Files\CastawayPixels\licenses`).

| Component | Version | License | Used for | File(s) |
|---|---|---|---|---|
| [MonoGame](https://www.monogame.net/) (MonoGame.Framework.DesktopGL) | 3.8.2.1105 | Microsoft Public License (MS-PL) | Graphics, window, game loop | inside `CastawayPixels.scr` |
| [SDL2](https://www.libsdl.org/) (via MonoGame.Library.SDL) | 2.26.5 | zlib | Window and input (used by MonoGame) | `SDL2.dll` |
| [NVorbis](https://github.com/NVorbis/NVorbis) | 0.10.4 | MIT | Ogg Vorbis decoding (dependency of MonoGame; not used for sound) | inside `CastawayPixels.scr` |
| [.NET runtime and Windows Desktop runtime](https://github.com/dotnet) | 10.0 | MIT (with Microsoft's third-party notices) | Runs the program; included so .NET doesn't have to be installed | inside `CastawayPixels.scr` |
| [OpenAL Soft](https://openal-soft.org/) (shipped with MonoGame) | 1.18.1 | GNU Library General Public License v2 (LGPL) | Audio (dependency of MonoGame; the screensaver plays no sound) | `soft_oal.dll` |

## OpenAL Soft – GNU Library General Public License v2

`soft_oal.dll` is OpenAL Soft 1.18.1, licensed under the GNU Library General Public License, version 2. It is
shipped unmodified, exactly as distributed with MonoGame 3.8.2.1105, as a separate dynamic library. You may replace
it with another compatible build of OpenAL Soft. The source code for this version is available at
<https://github.com/kcat/openal-soft/tree/openal-soft-1.18.1>.

Full license text: `licenses/OpenAL-Soft-COPYING.txt`.

## .NET – MIT License

The .NET runtime and Windows Desktop runtime – Copyright © .NET Foundation and Contributors. They also include
third-party components listed in Microsoft's own notices.

Full license texts: `licenses/dotnet-runtime-*-LICENSE.txt`, `licenses/dotnet-runtime-*-THIRD-PARTY-NOTICES.txt` and
`licenses/dotnet-windowsdesktop-*-LICENSE.txt`.

## MonoGame – Microsoft Public License (MS-PL)

MonoGame – Copyright © 2009-2026 MonoGame Foundation, Inc. <https://github.com/MonoGame/MonoGame>

Full license text: `licenses/MonoGame-LICENSE.txt`.

## SDL2 – zlib license

Simple DirectMedia Layer
Copyright (C) 1997-2023 Sam Lantinga <slouken@libsdl.org>

This software is provided 'as-is', without any express or implied
warranty. In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
   claim that you wrote the original software. If you use this software
   in a product, an acknowledgment in the product documentation would be
   appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.

## NVorbis – MIT License

MIT License

Copyright (c) 2020 Andrew Ward

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
