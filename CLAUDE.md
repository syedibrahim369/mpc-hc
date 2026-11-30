# CLAUDE.md

## Project

MPC-HC (Media Player Classic - Home Cinema): a Windows DirectShow media player written in
C++/MFC. This is the original `mpc-hc/mpc-hc` codebase, which upstream abandoned in 2017
(last release 1.7.13). It is maintained here for personal use only. Default branch is `develop`.

Layout:

- `src/mpc-hc/` – the player itself (MFC app, `MainFrm.cpp` is the core, `AppSettings.cpp` for settings,
  `WebServer*.cpp` for the built-in web UI, `mpcresources/` for translations).
- `src/filters/` – internal DirectShow filters (parsers/splitters, source filters, renderers, switcher,
  transforms). Built into the player and, with the `* Filter` configurations, as standalone `.ax` files.
- `src/DSUtil/`, `src/SubPic/`, `src/Subtitles/`, `src/CmdUI/`, `src/DeCSS/` – shared libraries
  (subtitle renderer, DirectShow helpers, CSS descrambling).
- `src/thirdparty/` – vendored libraries and git submodules (LAV Filters + FFmpeg, MediaInfoLib, ZenLib,
  UnRAR, RARFileSource, zlib, lcms2, soxr, SoundTouch, sanear, tinyxml2, rapidjson, nanosvg, minhook, …).
  `src/thirdparty/versions.txt` lists versions (not always in sync with the submodule pins).
- `distrib/` – Inno Setup installer script. `docs/` – upstream docs (`Compilation.md`, `Submodules.md`).
- Solutions: `mpc-hc.sln` (player + filters), `mpciconlib.sln` (icon DLL), `mpcresources.sln` (translations).
- Build output goes to `bin\` (`bin\mpc-hc_x86`, `bin\mpc-hc_x64`, `bin\Filters_*`, logs in `bin\logs`).

## Toolchain (this machine)

- Visual Studio 2026 (Community, `C:\Program Files\Microsoft Visual Studio\18\Community`,
  `VisualStudioVersion` = 18.0) with the **v141** (VS 2017, MSVC 14.16) toolset and v141 MFC/ATL.
  The project targets v141; do not switch to v145 without a deliberate porting effort.
- Windows 8.1 SDK (`MPCHC_WINSDK_VER=8.1`).
- DirectX SDK June 2010 (`DXSDK_DIR`), needed for d3dx9 headers/libs.
- MSYS2 at `C:\MSYS` (provides `sh`, `make`, `pkg-config`), YASM at `C:\MSYS\usr\bin\yasm.exe`.
- MinGW GCC 7.1.0 at `C:\MSYS\mingw` – builds FFmpeg for LAV Filters only.
- `build.user.bat` (not committed upstream; machine-specific) sets `MPCHC_MSYS`, `MPCHC_MINGW32/64`,
  `MPCHC_GIT`, `MPCHC_WINSDK_VER`. `MPCHC_VS_PATH` may be set there to skip vswhere detection.
- Inno Setup 5 and 7-Zip are not installed, so installer/zip packaging is skipped.

## Building

From a plain `cmd` prompt (not a VS developer prompt; `build.bat` calls `vsdevcmd` itself):

```bat
build.bat                         :: Build, Both platforms, MPC-HC (player + icon lib + translations), Release
build.bat Build x64 Main Release  :: just the player, x64
build.bat Build x86 Filters       :: standalone filters
build.bat Clean                   :: clean
build.bat help                    :: all switches
```

Add `Silent Nocolors` when running non-interactively (otherwise errors wait for a key press).

What happens: `build.bat` → `common.bat :SubPreBuild` (reads `build.user.bat`, checks MSYS/MinGW paths)
→ locates VS via `vswhere` → `vsdevcmd -arch=… -winsdk=8.1` → `MSBuild mpc-hc.sln`. The LAV Filters
project inside the solution runs `src\thirdparty\LAVFilters\build_lavfilters.bat`, which runs
`build_ffmpeg.sh` under MSYS with MinGW GCC (slow on first build), then builds `LAVFilters.sln`
with MSBuild and copies the result into `bin\mpc-hc_<arch>\LAVFilters[64]`.
Errors/warnings are logged to `bin\logs\mpc-hc_{errors,warnings}_<cfg>_<platform>.log`.

Toolset selection lives in `src/platform.props`; common compiler/linker flags in `src/common.props`.

Submodules must be checked out: `git submodule update --init --recursive`
(including the nested `src/thirdparty/LAVFilters/src/ffmpeg`, whose `configure` the FFmpeg build needs).

Build gotchas on this machine:

- `src/platform.props` maps any VS other than 2015 to v141, and points the Universal CRT at the installed
  Windows 10 SDK when the 10.0.10240.0 UCRT that v141 expects for 8.1 targets is missing.
- `version.sh` falls back to revision 0 if the repo has no tags. Tag the 1.7.13 release commit
  (`d3afcfdad`) to get upstream-style `1.7.13.N` version numbers.
- LAV Filters has its own toolset logic, so `build_lavfilters.bat` passes `PlatformToolset=v141` (and the
  installed `TargetUniversalCRTVersion` if needed) to `LAVFilters.sln` as global MSBuild properties.
- LAV Filters comes from the fork `github.com/syedibrahim369/LAVFilters`, branch `mpc-hc-vs2026`
  (based on the original MPC-HC pin `19e8ac72`). That branch uses HTTPS URLs for its nested libbluray and
  qsdecoder submodules (`gitea.1f0.de/LAV`), and bumps qsdecoder to upstream `72e6b6a`, which fixes the
  newer-UCRT `PTCHAR` clash and links libmfx on any VS version. Change LAV Filters there, then update the pointer here.
- libbluray's own nested `contrib/libudfread` submodule still uses `git://git.videolan.org/`, so the global
  `url."https://code.videolan.org/videolan/".insteadOf git://git.videolan.org/` rewrite is still needed.
- Translations need **Python 2.7** (`MPCHC_PYTHON` in `build.user.bat`): `sync.py` generates the translated
  `.rc` files from `PO/*.po`. Without it the default `build.bat` skips them with a warning and builds an
  English-only player; `build.bat Translations` still fails, since it was asked for explicitly.
- The build scripts `CALL` batch files from the current directory, so they fail if the environment
  sets `NoDefaultCurrentDirectoryInExePath` (some sandboxed shells do).

## Security

- **The bundled FFmpeg and LAV Filters are badly outdated** (LAV Filters 0.70.2 custom build, FFmpeg
  from August 2017). Years of published FFmpeg/libavcodec/libavformat CVEs are unpatched here.
  The same applies to other vendored parsers: MediaInfoLib 0.7.98, UnRAR 5.5.6, zlib 1.2.11,
  libbluray (inside LAV), the internal splitters in `src/filters/parser`, and the subtitle parsers
  in `src/Subtitles`.
- **Treat every media file, subtitle file, playlist, disc image, archive and stream as untrusted,
  attacker-controlled input.** Opening a file runs it through demuxers, decoders, subtitle parsers
  and MediaInfo in-process with the user's privileges. Don't assume headers, sizes, offsets or counts
  are sane; check bounds before indexing or allocating, and watch for integer overflow.
- Prefer not to rely on internal filters for files from untrusted sources; consider using an
  up-to-date external LAV Filters build registered system-wide instead of the bundled one.
- Do not commit secrets or `signinfo.txt`.

### Hardening done (branch `security-hardening`)

- **Update checker removed.** It fetched `https://mpc-hc.org/version.txt` (a domain the original project
  no longer controls), sending the OS and player version in the User-Agent. `UpdateChecker*`,
  `UPDATE_URL`, the startup check and first-run prompt, Help → "Check for updates", and the
  "Update check" group on Options → Miscellaneous are gone. Don't reintroduce an updater that
  points at `mpc-hc.org`.
- **Web server** (`WebServer*.cpp`, port 13579) is off by default and now defaults to localhost-only.
  In that mode the listening socket binds to `127.0.0.1` instead of all interfaces (previously
  "localhost only" just dropped non-local clients after accepting them). Registry values that
  already exist are honoured, so an older install that saved `WebServerLocalhostOnly=0` keeps it until
  changed in Options → Web Interface. Toggling the option restarts a running server so the bind follows it.
  `/webport N` on the command line starts the server regardless of the "enabled" setting.

### Remaining outbound network features (not changed yet)

- **Subtitle search/download/upload** (`SubtitlesProvider*.cpp`): manual by default
  (auto-download and auto-upload are off). Default providers string enables OpenSubtitles only.
  Searching sends the file hash, size and name. **The OpenSubtitles XML-RPC client disables TLS
  certificate validation** (`setIgnoreCertificateAuthority()`), so its login and searches are MITM-able.
  SubDB, titlovi and yifysubtitles use plain `http://`; SubDB's User-Agent contains `https://mpc-hc.org/`.
- **Opening URLs / playlist entries**: `CAsyncUrlReader` and `CWebTextFile` (WinINet), and LAV
  Splitter/FFmpeg network protocols, fetch whatever a URL, `.m3u`/`.pls` entry or subtitle path points at.
- **WinLIRC / uICE remote-control clients**: off by default; connect to `127.0.0.1:8765` / `127.0.0.1:1234`
  (configurable).
- **Crash reporter** (DoctorDump, uploads dumps to drdump.com): enabled at startup unless
  `/nocrashreporter`, but it needs `CrashReporter\crashrpt.dll`, which isn't built or bundled here, so
  local builds fall back to the local exception handler.
- **ActiveX players** for Flash (`.swf`), QuickTime and RealMedia can make their own network requests
  if those components are installed.
- **Clickable links to `mpc-hc.org`** (open in the browser only when clicked): About dialog and
  Help → Home Page (`WEBSITE_URL`), Help → Download Toolbar Images (`TOOLBARS_URL`), Help → Donate,
  and three Yes/No error prompts: outdated language pack (`DOWNLOAD_URL`), API hooking failure
  (`HOOKS_BUGS_URL`) and main-window creation failure (`TRAC_URL`). Also in `Readme.md`, `docs/`,
  `CONTRIBUTING.md` and the VSFilter installer script.

## Conventions

- Code style: 4-space indent; formatting is defined by `contrib/astyle.ini` (`contrib/run_astyle.bat`)
  and `.editorconfig`. See `CONTRIBUTING.md`.
- Changes to vendored third-party code should be minimal and noted in the commit message.
