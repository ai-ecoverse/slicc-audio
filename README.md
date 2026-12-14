# slicc-audio

Speech, listening and sound for SLICC and for ordinary computers. `say` reads text aloud, `hear` writes down what it hears, `afplay` plays a sound file and `chime` plays a short notification sound. They take the options of macOS `say` and `afplay` and of the [`hear`](https://github.com/sveinbjornt/hear) CLI wherever those make sense, so a script or an agent written for a Mac works in a SLICC tab too.

SLICC's kernel processes have no speakers or microphone; seven's page does. slicc-audio gives a shell script a voice and ears without caring where it runs. On macOS, Linux and Windows the same four commands are called `scsay`, `schear`, `scplay` and `scchime`, so they never shadow the host's own `say` or `afplay`, and they hand off to the platform's own tools, or, when those are missing, to local models through [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama) or [Ollama](https://ollama.com).

## Install

On macOS and Linux:

```sh
curl -fsSL https://get.sliccy.ai/slicc-audio | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/slicc-audio.ps1 | iex
```

If the short URLs are unreachable, the same installers come from the GitHub release:

```sh
curl -fsSL https://github.com/ai-ecoverse/slicc-audio/releases/latest/download/install.sh | sh
```

```powershell
irm https://github.com/ai-ecoverse/slicc-audio/releases/latest/download/install.ps1 | iex
```

Or with npm, on a machine with Node 24 or later, `npm install -g @ai-ecoverse/slicc-audio`, or without installing, `npx -p @ai-ecoverse/slicc-audio scsay hello`.

In SLICC (slicc-kernel 1.153.0 or later), `pnpm add -g @ai-ecoverse/slicc-audio` puts `say`, `hear`, `afplay`, `chime` and the four `sc` names in `/usr/bin`. For natural voices and Whisper transcription there, also install and start [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama#in-slicc-kernel): `pnpm add -g @ai-ecoverse/slicc-ortllama`, then `ortllama serve --detach`.

Every host command updates itself with `--upgrade` and prints its version with `--version`.

## Examples

```sh
say "The build is green"
say -v af_heart -o greeting.wav "Hello there"
hear -T 10
hear -i meeting.m4a --timestamps
afplay -v 0.5 done.mp3
make test; chime
say --status
```

On a host, the same with the `sc` names: `scsay "The build is green"`, `schear -i memo.m4a`, `scchime`.

## How it works

- **In SLICC**, the commands are POSIX `sh` scripts that ask seven's page to do the audio work over the kernel's [`/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder). The page's side ships in this package as `@ai-ecoverse/slicc-audio/page`, which seven ([slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder)) wraps with its own permission checks. `say` uses Kokoro through slicc-ortllama when it is running, else the browser's Web Speech API; `hear` uses Whisper the same way. Sound and the microphone need a click in seven's tab first.
- **On a host**, the commands are small Node scripts that run the platform's tools: `say` and `afplay` on macOS, `spd-say` or `espeak-ng` and `paplay`, `pw-play`, `aplay` or `ffplay` on Linux, and PowerShell on Windows. `schear` uses whisper.cpp with `ffmpeg`, else slicc-ortllama, else an Ollama server.

Every command exits 0 on success, 1 when something fails (a missing tool, engine, file or permission, or no speech heard), and 2 for a bad option or one that can't work where it runs.

What you can rely on:

- The text you speak and the transcript you hear never appear in an error or a log, nor in a process's argv, except on Linux hosts with `spd-say`, which takes the text as an argument.
- In SLICC, seven's page checks every request, and asks for a click, before anything plays or listens; the microphone also needs the browser's permission.
- Apart from the installers and `--upgrade`, the only thing slicc-audio downloads is a whisper.cpp model on a host, checked against the hub's SHA-256. slicc-ortllama reads only the Hugging Face cache, and `--warmup` runs or prints the `hf download` command that fills it.
- The installers verify every download against its checksum.

## Where to go next

- The [reference](#reference) below: every option of [`say`](#say), [`hear`](#hear), [`afplay`](#afplay) and [`chime`](#chime), the [host tools](#on-a-host) and [engines](#engines), and the [installers](#the-installers).
- [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama): the local [speech](https://github.com/ai-ecoverse/slicc-ortllama#speech), [voices](https://github.com/ai-ecoverse/slicc-ortllama#voices) and [transcription](https://github.com/ai-ecoverse/slicc-ortllama#transcription) server behind `say` and `hear`.
- [slicc-media](https://github.com/ai-ecoverse/slicc-media#a-microphone): recording the microphone, the camera or the screen to a file.
- [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel#devembedder) and [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder): how programs ask the page for things.
- [slicc-open](https://github.com/ai-ecoverse/slicc-open#the-installer): the installer convention slicc-audio shares with slicc-open, slicc-capture and slicc-man.

## Reference

This part is the spec: what each command accepts, the exit codes and messages it gives, and which tool, engine and argv it picks on each platform.

### The installers

Each release attaches `install.sh`, `install.ps1`, the package tarball `slicc-audio-<version>.tgz` (what `npm pack` makes, renamed) and `SHA256SUMS`, which covers the tarball, `install.sh` and `install.ps1`. `node scripts/assets.mjs release <version>` makes them: it refuses (exit 1, leaving `release/` as it was, npm's tarball name included) when the tarball's `package.json` has no `bin` or lacks a file a `bin` entry names, and otherwise renames the tarball, copies the two installers next to it and writes `SHA256SUMS`. Both installers work alike:

- **Node:** a Node 24 or later from `PATH`, else one they installed before, else they download the newest official Node 24+ LTS (`.tar.gz` on macOS and Linux, `.zip` on Windows, for x64 or arm64) from nodejs.org into `<data>/node`, checked against that release's `SHASUMS256.txt`. An archive that doesn't unpack exits 1 with `install.sh: could not unpack node-<version>-<os>-<arch>.tar.gz` (or `install.ps1: could not unpack node-<version>-win-<arch>.zip`), leaving neither its temporary directory nor a partial `<data>/node`. On musl Linux, which has no official Node build, `install.sh` says to install Node 24+ with the package manager and exits 1.
- **The package:** they download `SHA256SUMS` and the tarball, refuse a tarball whose SHA-256 doesn't match (exit 1), and unpack it into `<data>/<version>`; a tarball that doesn't unpack exits 1 with `install.sh: could not unpack slicc-audio-<version>.tgz` (or the same from `install.ps1`), and the partial directory is removed. When its `package.json` has `dependencies` or `optionalDependencies`, they install them there with that Node's npm (`npm install --omit=dev --ignore-scripts --no-audit --no-fund`); otherwise npm doesn't run. `@ai-ecoverse/slicc-ortllama` is optional, so failing to get it leaves only it out; npm itself failing exits 1 and removes the partial version directory.
- **Launchers:** `scsay`, `schear`, `scplay` and `scchime` in the launcher directory, each running `<data>/<version>/host/<cmd>.mjs` with that Node and exporting `<CMD>_INSTALL_DIR` (`SCSAY_INSTALL_DIR` and so on) set to its own directory: `sh` scripts on macOS and Linux, and on Windows `<cmd>.ps1` next to a `<cmd>.cmd` for `cmd.exe`. Both only start `node.exe` with the entry script and the arguments; the `.cmd` switches to UTF-8 so non-ASCII paths work. The installers run each launcher with `--version`, print `<cmd> <version> installed to <launcher>` for each, and, when the directory isn't on `PATH`, how to add it (`install.ps1` adds it to the user `PATH` itself).
- **Where:** the data directory is `${XDG_DATA_HOME:-$HOME/.local/share}/slicc-audio` on macOS and Linux and `%LOCALAPPDATA%\slicc-audio` on Windows; the launcher directory defaults to `$HOME/.local/bin` and `%LOCALAPPDATA%\slicc-audio\bin`.

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` | `-Dir DIR` | where the launchers go |
| `--help` | `-Help` | print the usage and exit 0 |

| platform | launchers | what they do |
| --- | --- | --- |
| macOS, Linux | `<cmd>`, a POSIX sh script | sets and exports `<CMD>_INSTALL_DIR='<DIR>'`, then `exec '<node>' '<entry>' "$@"`; every path is single-quoted, so no path is ever evaluated |
| Windows | `<cmd>.ps1` (UTF-8 with a BOM) | sets `$env:<CMD>_INSTALL_DIR` for the call and restores it afterwards (or removes it when it was unset), because a `.ps1` runs inside the caller's session; runs `& '<node.exe>' '<entry>' @<cmd>Args` (`@scsayArgs` and so on) and exits with node's exit code. A `node.exe` that can't start (deleted, or not a program) exits 1, with PowerShell's error on stderr, whatever the caller's previous exit code and even under a caller's `trap { continue }`. `@<cmd>Args` is `@args` with each array argument (`a,b`) flattened into separate arguments and each argument as text, so `node.exe` gets the arguments it was given under either argument-passing mode: under the legacy one (Windows PowerShell 5.1 whatever `$PSNativeCommandArgumentPassing` says, `$PSNativeCommandArgumentPassing = 'Legacy'`, or pwsh before 7.3 without the variable), which drops empty arguments and doesn't escape `"`, each `"` becomes `\"` (doubling the backslashes before it), an empty argument `""`, and on Windows PowerShell an argument with whitespace gets its trailing backslashes doubled. PowerShell reads an unquoted `a,b` as an array, so `scsay a,b` is two arguments: quote any argument with a comma (`scsay 'one, two'`). It sets `$PSNativeCommandUseErrorActionPreference = $false` and `$ErrorActionPreference = 'Continue'` in its own scope, so neither a caller's `$true` (pwsh 7.4 and later) nor, on Windows PowerShell 5.1, a caller's `'Stop'` with stderr redirected turns node's exit code or its stderr into an error |
| Windows | `<cmd>.cmd` (UTF-8, code page 65001 while it runs) | sets `<CMD>_INSTALL_DIR` (local through `setlocal`), then runs `"<node.exe>" "<entry>" %* & call :done %%ERRORLEVEL%% & call exit /b %%ERRORLEVEL%%` as one line, so a `)` in an argument can't end anything early and a launcher that `--upgrade` rewrites mid-run is never read again; `:done` restores the code page, and `call exit /b` makes node's status the exit code of `cmd /c` too, which a bare `exit /b` leaves at 0. A `node.exe` that can't start leaves cmd's own non-zero code (9009 when it is missing). Arguments go through cmd's own parsing: `%`, `^`, `&` and `)` are safe inside `"…"`, and a `\"` inside one counts as a quote to cmd, so the quotes in an argument have to pair up |

The four launchers of each kind come from the same code and differ only in the command's name. No launcher sets `NODE_USE_ENV_PROXY`: with it, Node 24's `fetch` sends requests to `127.0.0.1` through `HTTP_PROXY` and `HTTPS_PROXY` too, and the slicc-ortllama and Ollama engines are on `127.0.0.1`, so the launchers leave it as the caller set it.

Options reach `install.sh` after `sh -s --`, for example `curl -fsSL https://get.sliccy.ai/slicc-audio | sh -s -- --version 0.4.0 --dir ~/bin`, and `install.ps1` through a script block: `& ([scriptblock]::Create((irm https://get.sliccy.ai/slicc-audio.ps1))) -Version 0.4.0`. An unknown option or a missing value prints `install.sh: <what is wrong>` and the usage to stderr and exits 2; there are no environment overrides for the options. A caller's `$PSNativeCommandUseErrorActionPreference = $true` (pwsh 7.4 and later) or `$ErrorActionPreference = 'Stop'` can't stop `install.ps1` on the exit code or stderr of `node`, `tar` or `npm`: it sets the first to `$false` in its own scope and runs them with `'Continue'` in a child scope, so its own `install.ps1:` messages still appear. For tests and mirrors, `SLICC_INSTALL_BASE_URL` is the download directory holding a release's assets (default `https://github.com/ai-ecoverse/slicc-audio/releases/latest/download`, or `…/download/v<version>` with `--version`), and `SLICC_NODE_DIST_BASE` (default `https://nodejs.org/dist`) replaces nodejs.org.

### `--upgrade`

Every host command takes `--upgrade`, and no other arguments with it. It runs the latest release's installer (`install.sh`, or `install.ps1` on Windows) with `--dir` set to the directory the command is installed in, so the new version replaces the old one in place, then prints `<cmd>: <old> → <new>` (for example `scsay: 0.4.0 → 0.5.0`) or `<cmd>: already up to date (<version>)` to stdout and exits 0. If the installer fails, its stderr passes through and the command exits 1. A command installed with npm prints `npm install -g @ai-ecoverse/slicc-audio@latest` to run instead and exits 0. In SLICC (`say`, `hear`, `afplay`, `chime` and the four `sc*` names), it prints `pnpm add -g @ai-ecoverse/slicc-audio@latest` and exits 0; it installs nothing itself.

The launcher's `<CMD>_INSTALL_DIR` (for example `SCSAY_INSTALL_DIR`) is how the command knows the installer put it there; it removes the variable before it starts anything else, and without it the command counts as installed with npm. The installer is downloaded with Node's `fetch` from `https://github.com/ai-ecoverse/slicc-audio/releases/latest/download/` (or `SLICC_INSTALL_BASE_URL`, which also applies to the installer's own downloads) and run as `sh install.sh --dir DIR`, or `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File install.ps1 -Dir DIR` (else `pwsh.exe`) without `PSModulePath` in its environment, because a command run from PowerShell 7 inherits pwsh's `PSModulePath`, and Windows PowerShell started with it loses `Get-FileHash`. The line the installer prints, `<cmd> <version> installed to <launcher>`, names the new version. A failed download counts as the installer failing; an HTTP error status prints `<cmd>: could not download <url>: HTTP <status>`, and its body is cancelled, not left open.

Every host command also takes `--version`, alone, which prints the version (for example `0.4.0`) to stdout and exits 0; so do the SLICC commands. The installers run each launcher with it once it is written, and also accept an older release's `<cmd> <version>`.

### Commands

| command | does | engines, in order |
| --- | --- | --- |
| `say` | speaks text, or writes it to an audio file | Kokoro through slicc-ortllama, then the Web Speech API |
| `hear` | prints a transcript of the microphone or an audio file | Whisper through slicc-ortllama, then the Web Speech API (microphone only) |
| `afplay` | plays an audio file | Web Audio |
| `chime` | plays a short notification chime | Web Audio |
| `scsay`, `schear`, `scplay`, `scchime` | the same as `say`, `hear`, `afplay` and `chime` | |

In SLICC the commands are POSIX `sh` over coreutils in `bin/` and `sh/`, and need slicc-kernel 1.153.0 or later (`engines.slicc-kernel` is `>=1.153.0`, so an older kernel refuses them with exit 126). Each command parses and checks its arguments itself, then asks seven's page over [`/dev/embedder`](#the-page-bridge), and the page plays, speaks, records and transcribes. Kokoro and Whisper run in slicc-ortllama, a kernel program in SLICC (`pnpm add -g @ai-ecoverse/slicc-ortllama`, then `ortllama serve --detach`) that the page reaches on the kernel's loopback, `http://11435.kernel.localhost`, with the models from the Hugging Face cache ([below](#engines)). Seven installs no optional dependencies, so slicc-ortllama is there only once the user has installed and started it. When nothing listens on the port, seven's service worker answers with HTTP 502 (`sw: nothing listening on kernel port 11435`), and the page counts that, like a `fetch` that rejects, as no server ([below](#the-page-module)). The Web Speech API is the page's own.

Before it speaks or listens, a command asks the page for the engines' status, picks the first one that is ready in the order above, and sends its request to that engine only: an engine that fails is never followed by the next one. On a kernel without `/dev/embedder` (one that doesn't check `engines.slicc-kernel`), every command that needs the page fails with `<cmd>: no audio in this kernel (needs slicc-kernel >= 1.153.0, for /dev/embedder)` and exits 1.

Playing audio and the microphone need seven's tab and a user gesture there (Chrome's autoplay policy, and a click before the microphone permission prompt); seven's page asks for that click before it hands the request to the page module. When the page still can't play (its `AudioContext` stays suspended, Web Speech says `not-allowed`), the command fails with `<cmd>: needs a click in seven's page`; when the microphone permission is denied, with `hear: microphone permission denied`. Both exit 1. Interrupting a command (Ctrl-C, `kill`, `timeout`) cancels its request, which stops the sound, the speech or the recording in the page.

#### The page bridge

The commands use slicc-kernel's [`/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder), the request channel slicc-open and slicc-capture use too. One open file description is one request: the script opens it read-write (`exec 3<>/dev/embedder`), writes a JSON header line, `{"kind":"audio.say","engine":"kokoro",…}`, whose other keys are the options below, then the body (text or audio) with `cat`, and reads the reply with `cat` to end-of-file; the first read ends the body. The kernel holds the header to 64 KiB, lets a write wait while 1 MiB of body is unread by the page, allows at most 16 open requests per process (`EMFILE`) and 256 MiB of request windows per kernel (`EAGAIN`), and has no timeout of its own. The page module refuses a body over 64 MiB.

Errors come back as errnos with the page's message, which the command prints as `<cmd>: <message>`, exiting 1: a refused permission or a missing click is `EACCES`; something the browser or the page doesn't do (no `speechSynthesis`, a kind the page doesn't answer, no page at all) `ENOTSUP`; a voice or a microphone that isn't there `ENOENT` (`say` adds `(say -v '?' lists them)`); anything else `EIO` (`afplay` names the file it can't decode, `afplay: <file>: cannot decode audio`). A signal during a request aborts it in the page, with `EINTR` for a blocked read; closing the request early aborts it too, which is how a killed command stops the page.

| kind | body | options | reply |
| --- | --- | --- | --- |
| `audio.play` | the encoded audio, any format the browser decodes | `volume` (0 to 1), `rate` (0.25 to 4), `time` (seconds), `quality` (1 keeps the pitch), `debug`, `sound: "chime"` (no body; the page makes the chime) | nothing, when playback ends; with `debug`, first `<format>, <rate> Hz, <n> channel(s), <seconds> s` |
| `audio.say` | the text, UTF-8 | `engine` (`kokoro` or `webspeech`), `voice`, `lang`, `rate` (a multiple), `model`, `interactive`, `output: { format, endian, kind, bits, channels, rate? }` (`say -o`), or `status` or `warmup` alone | nothing when it has spoken; with `interactive`, each line as it starts; with `output`, the file's bytes; with `status`, the `--status` lines; with `warmup`, `ortllama: ready (<model>)`, or the `hf download` command and then its argv, one word per line |
| `audio.voices` | none | `engine`, `model` | one voice per line: name, language as `en_US`, and `1` for the default, separated by tabs |
| `audio.record` | none | `seconds` (default 30; more than 0 and at most 86400), `pause` (stop at a second of silence after speech), `gate` (`false`: no speech threshold), `device` (an id `devices` lists: 1 to 256 characters, none of them a control character), or `devices` alone | the recording (WebM Opus from `MediaRecorder`) streamed from the first speech on, and nothing if nobody spoke; with `gate: false`, from the first chunk, silence and all, with `pause` ignored and, without `seconds`, until the request ends; with `devices`, `<id>\t<label>` lines |
| `audio.transcribe` | the audio (Whisper), or none (Web Speech, from the microphone) | `engine` (`whisper` or `webspeech`), `language`, `model`, `format` (`text`, `timestamps` or `srt`); for Web Speech `seconds`, `continuous` and `exit`; or `status`, `warmup` or `supported` alone | the transcript, one line per segment, ending with a newline; nothing for silence |

`hear` on the microphone with Whisper opens two requests, `audio.record` and `audio.transcribe`, and copies the recording from one into the other with `cat`; with `-x` it does that once per pause until a line ends with the word or `-T` runs out. With Web Speech, one `audio.transcribe` request listens and recognizes, and stops itself at the `-x` word. `-m`, `-x` and the check for no speech are the script's, on the reply.

#### The page module

`@ai-ecoverse/slicc-audio/page` is the page's side, in the kernel's own request hook shape, `{ kinds, handle }`, as the default export and as the named exports `kinds` and `handle`, so it can go straight into `createKernel({ requests })` or `createNodeKernel({ requests })`. `kinds` lists the five kinds above, each with the policy `{}`. `handle({ kind, options, body, stamp, signal, progress })` reads the whole body (a `ReadableStream<Uint8Array>`), does the work, and resolves with a `ReadableStream<Uint8Array>`, bytes, a string or nothing; it throws `DOMException`s named `NotAllowedError`, `NotSupportedError` and `NotFoundError` for the errnos above, and stops whatever it plays, speaks or records when `signal` aborts. `createAudio({ scope, ortllama })` makes another such object: `scope` replaces `globalThis` for every browser API it uses, and `ortllama` the server's URL (default `http://11435.kernel.localhost`).

The module does the mechanics only, and no security of its own: seven's page ([slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder)) pins the package exactly, wraps `handle` with its own checks (the session's tag, a prompt for an agent's request, the user activation, protected origins), and calls it only after they pass; its `signal` also fires when its prompt is dismissed. The only prompt the module causes is the browser's microphone permission.

It plays through Web Audio (`AudioContext`, `decodeAudioData`, an `AudioBufferSourceNode` through a `GainNode`; an `Audio` element with `preservesPitch` for `afplay -q 1`), records with `getUserMedia` and `MediaRecorder` (an `AnalyserNode` finds the speech and the pause; with `gate: false` there is none, and every 250 ms chunk goes out as it comes), speaks and recognizes with `speechSynthesis` and `SpeechRecognition` (or `webkitSpeechRecognition`), and posts to slicc-ortllama's `/v1/models`, `/v1/audio/voices`, `/v1/audio/speech` and `/v1/audio/transcriptions` with `fetch`.

- **No server:** a `fetch` that rejects, or any of them answering 502, means no server: `--status` says `ortllama: no server at <url> (pnpm add -g @ai-ecoverse/slicc-ortllama, then ortllama serve --detach)`, so `say` and `hear` go on to Web Speech, and `--engine ortllama`, `say -o`, `hear -i`, `--warmup` and every request to slicc-ortllama fail with that message. slicc-ortllama itself never answers 502; a 503 or a 504 is a server's answer (one shutting down, or slow), so neither counts as no server, and both fail with their message.
- **Ready:** the model is ready when `/v1/models` lists it; otherwise the page probes it with a one-letter `/v1/audio/speech` request or a tenth of a second of silence to `/v1/audio/transcriptions`: a 2xx is ready, a 404 `not cached` with the `hf download` command, and any other answer `ortllama: not ready (<message>)`.
- **Long text and files:** text over 4096 characters goes to `/v1/audio/speech` in pieces cut at sentence ends, as on a host, and `say -o` is converted in the page into the format asked for.
- **Recording:** an `audio.record` reply with `gate: false` is how [`media`](https://github.com/ai-ecoverse/slicc-media#a-microphone) records the microphone: it runs until `seconds` if given, else until the request is aborted, the reply is closed or the microphone's track ends, and each of those ends it normally. Every `audio.record` reply keeps at most 64 MiB of recording the program hasn't read yet, per request, counting, without `gate: false`, what it holds back before the speech; past that, it errors the reply with `the program reads too slowly` (`EIO`). Every exit (the end, an abort, a closed reply, an error, the 64 MiB cap, a speech gate that can't be set up) stops the microphone's tracks at once, before the recorder's last chunks are read. Before the microphone opens, a `gate` that isn't a boolean is `invalid gate`, a `seconds` that isn't a number more than 0 and at most 86400 `invalid seconds`, and a `device` that isn't a string of 1 to 256 characters with no control character `invalid device` (all `EIO`). Without `gate`, or with `gate: true`, `hear`'s recording is as above; `hear` never sends `gate`, sends `seconds` from 0.001 to 600, and sends `device` only when `-d` gives one.

#### say

```
say [-v voice] [-r rate] [-l lang] [-o file [--file-format=fmt] [--data-format=fmt] [--channels=n]] [-i] [-f file | text ...]
say -v '?' | --list | --status | --warmup
```

- **Text:** the arguments, joined by spaces; else the file named by `-f file` (`--input-file=file`), where `-` is stdin; else stdin. Empty text speaks nothing and exits 0.
- **`-v voice`, `--voice=voice`:** a voice name, matched case-insensitively as a prefix, then as a substring, against the voices of the engine that speaks (Kokoro voices are ids such as `af_heart` and `bf_emma`). No match prints `say: voice "<name>" not found (say -v '?' lists them)` and exits 1. `-v '?'` lists the voices as macOS does, one per line: the name, the language as `en_US`, then `# ` and a sample sentence. `--list` lists them as `<name> (<lang>) [kokoro]` or `[web speech]`, with ` [default]` after the default.
- **`-r rate`, `--rate=rate`:** from 0.1 to 10, a multiple of the normal rate; above 10, words per minute up to 1000, as in macOS `say`, where 175 is the normal rate. Anything else exits 2.
- **`-l lang`, `--lang=lang`:** a BCP 47 language tag (`en-US`, `es-ES`; `en_US` works too). Without `-v`, it picks that language's default voice: for Kokoro `af_heart` (`en-US` and `en`), `bf_emma` (`en-GB`), `ef_dora` (`es`), `ff_siwis` (`fr`), `hf_alpha` (`hi`), `if_sara` (`it`) and `pf_dora` (`pt`); for Web Speech, the first voice of that language. Without `-l` the voice decides, and without either, the engine's default voice speaks.
- **`-o file`, `--output-file=file`, `--out=file`:** writes the speech to a file instead of playing it, and prints nothing. `-o -` writes WAV to stdout. The format comes from `--file-format` (`WAVE`, `AIFF` or `caff`), else the extension (`.wav`, `.aiff` or `.aif`, `.caf`); a name without one of those gets `.aiff` appended, as in macOS `say`. `--data-format` takes macOS's linear PCM notation: optional `LE` or `BE`, `I`, `UI` or `F`, a sample size of 8, 16, 24 or 32 (64 for `F`), and an optional `@samplerate`, such as `LEI16@22050` (default `LEI16` for WAVE and `BEI16` for AIFF and caff, at the engine's rate; another rate is resampled linearly). `--channels` is 1 or 2 (the mono speech in both). `--file-format=?` and `--data-format=?` list what they take. Only slicc-ortllama can write a file: Web Speech can't record, so `-o` never falls back to it.
- **`-i`, `--interactive[=markup]`:** prints each line of the text to stdout as it starts being spoken. Words aren't highlighted, so `markup` is accepted and ignored.
- **`--engine=name`:** `ortllama` or `platform` (Web Speech) only, instead of the order above.
- **`--model=id`:** the slicc-ortllama model, a Hub ID such as `onnx-community/Kokoro-82M-v1.0-ONNX` (default: ortllama's `speech` role).
- **`--status`:** one line per engine, then exit 0: `ortllama: ready (onnx-community/Kokoro-82M-v1.0-ONNX)`, `ortllama: not cached (hf download …)`, `ortllama: no server at http://11435.kernel.localhost (…)` or `ortllama: not ready (<message>)`, and `platform: ready (Web Speech, <n> voices)` or `platform: unavailable (<why>)`.
- **`--warmup`:** when the Kokoro model isn't cached, runs the `hf download` command slicc-ortllama names if `hf` is on `PATH`; else prints it and exits 1.

The text never appears in an error, a log or a process's argv.

#### hear

```
hear [-i file] [-l lang] [-T seconds] [-d device] [-x word] [-m] [-p] [--timestamps | -S] [--device]
hear -a | -s | --status | --warmup
```

- **`-i file`, `--input file`, `--file file`:** transcribes an audio file instead of the microphone, in any format slicc-ortllama decodes (WAV, mp3, FLAC, Ogg Vorbis and Opus, WebM Opus, M4A and MP4, where the browser's WebCodecs decodes AAC); `-` reads stdin. A missing file prints `hear: cannot open <file>: No such file` and exits 1. Only Whisper transcribes files.
- **The microphone:** without `-i`, `hear` listens until a second of silence after speech, or until `-T` runs out, then prints the transcript. With `-x`, it keeps listening across pauses, printing one line per pause.
- **`-l lang`, `--locale lang`:** a BCP 47 language tag; the default is Whisper's detection (the Web Speech API takes the browser's language).
- **`-T seconds`, `-t seconds`, `--timeout seconds`:** the longest it listens, more than 0 and at most 600 (default 30).
- **`-d device`, `-n device`, `--input-device-id device`:** the microphone, by an id `hear -a` prints. Only Whisper can record a chosen microphone (the Web Speech API always listens to the browser's default), so `-d` leaves Web Speech out, and `--engine platform` with `-d` exits 2.
- **`-a`, `--audio-input-devices`, `--devices`:** lists the microphones, one per line, as `<id>\t<label>`.
- **`-s`, `--supported`:** lists the languages the engine recognizes, one tag per line.
- **`-x word`, `--exit word`:** stops when a line ends with that word (case-insensitively, ignoring punctuation after it).
- **`-m`, `--mode`:** prints the transcript on one line, joining its lines with spaces.
- **`-p`, `--punctuation`:** accepted; Whisper always punctuates, and leaving it out doesn't strip the punctuation.
- **`--timestamps`:** files only; each segment on its own line, as `[00:00:01.200 --> 00:00:03.000] text`. hear spells it `-T`, which here is the timeout.
- **`-S`, `--subtitle`:** files only; the transcript as SRT.
- **`--device`:** recognizes on the device only, which leaves out the Web Speech API (Chrome sends its audio to a server). Whisper always runs on the device.
- **`--engine name`:** `ortllama` or `platform` (Web Speech) only; `enhanced` and `builtin` are the same two.
- **`--model id`:** the slicc-ortllama model, such as `onnx-community/whisper-base` (default: ortllama's `transcribe` role, `onnx-community/whisper-tiny`).
- **`--status`, `--warmup`:** as for `say`, for the Whisper model.
- **`-v`, `--version`:** the version alone.

The transcript goes to stdout, ending with a newline. Nothing recognized prints `hear: no speech detected` to stderr and exits 1. The audio and the transcript never appear in an error or a log.

#### afplay

```
afplay [-v volume] [-t time] [-r rate] [-q quality] [-d] file
```

Exactly one file, with options before or after it, as in macOS `afplay`. It plays any format the browser decodes (WAV, mp3, AAC and M4A, FLAC, Ogg, WebM), and returns when playback ends.

- **`-v volume`, `--volume volume`:** from 0 to 1 (default 1).
- **`-t time`, `--time time`:** stops after that many seconds.
- **`-r rate`, `--rate rate`:** from 0.25 to 4 (default 1).
- **`-q quality`, `--rQuality quality`:** 0 (default) changes the pitch with the rate; 1 keeps the pitch.
- **`-d`, `--debug`:** prints the file's format, sample rate, channels and duration to stderr before playing.

A missing file prints `afplay: cannot open <file>: No such file`, one the browser can't decode `afplay: <file>: cannot decode audio`; both exit 1.

#### chime

```
chime
```

Plays the chime and returns when it ends; it takes no arguments. The chime is the same WAV everywhere, made in code rather than shipped: 0.45 seconds of 44.1 kHz 16-bit mono, an 880 Hz sine from the start and a 1318.5 Hz one from 0.1 s, each fading exponentially with a time constant of 0.12 s, peaking at −6 dBFS.

#### Help, errors and what doesn't work

`-h` and `--help` (`-help` for `afplay`, as on macOS) print the command's usage, the lines above, to stdout and exit 0.

An unknown option, a missing or invalid value, or an argument a command doesn't take prints `<cmd>: <error>` and the usage line to stderr and exits 2. So do the options that can't work in a browser, each with what it is, for example `say: -n (network send) isn't supported in SLICC`:

| command | option | why |
| --- | --- | --- |
| `say` | `-n`, `--network-send` | AUNetSend is macOS's |
| `say` | `-a`, `--audio-device` | the page plays through the browser's output |
| `say` | `--progress` | neither engine reports progress |
| `say` | `--bit-rate`, `--quality` | only for AAC, which isn't written |
| `say` | `--file-format` other than `WAVE`, `AIFF`, `caff`; `--data-format` other than linear PCM (`aac`, `alac`, `ulaw` …) | no encoder for them |
| `afplay` | `--leaks` | macOS's leaks analysis |

A command whose engines are all unavailable prints `<cmd>: no <speech|recognition> engine available`, then one line per engine with why and how to get it, and exits 1. An engine that is there but fails prints `<cmd>: ` and its message and exits 1, without trying the next one.

#### Changes from slicc 6

- `say` no longer needs `-l`, and no longer switches to WAV on stdout when stdout isn't a terminal; `-o -` does that.
- `hear` no longer reads stdin when stdin isn't a terminal; `-i -` does that.
- A bad option or value exits 2, not 1.
- `chime` no longer plays `/shared/sounds/chime.mp3`.

### On a host

The package's `bin` is `scsay`, `schear`, `scplay` and `scchime`, Node scripts in `host/`, so the host's own `say`, `afplay` and the rest are never shadowed. They take the options above and hand off to the first of these tools on `PATH`:

| platform | `scsay` | `scplay`, `scchime` |
| --- | --- | --- |
| macOS | `say` | `afplay` |
| Linux and other Unix systems | `spd-say`, else `espeak-ng`, else `espeak` | `paplay`, else `pw-play`, else `aplay`, else `ffplay` |
| Windows | `powershell.exe` with System.Speech's `SpeechSynthesizer` | `powershell.exe`, else `pwsh.exe`, with WPF's `MediaPlayer` |

`schear` has no platform tool; see [Engines](#engines).

- **Spawning:** each tool runs with a fixed argv and no shell. The text goes on stdin as UTF-8 (`say -f -`, `espeak-ng --stdin`; on Windows the script goes in `-EncodedCommand` and reads the text from stdin), except for `spd-say`, which takes it after `--`. File paths reach the PowerShell scripts through the environment, not the command line. The tool's stderr passes through; a tool that fails exits the command with 1.
- **macOS:** every `say` and `afplay` option passes through unchanged, including the ones SLICC refuses (`-n`, `-a`, `--progress`, `--bit-rate`, `--quality`, every format `say` knows, `--leaks`). `-r` as a multiple becomes words per minute (× 175). `-l` without `-v` picks the first `say -v '?'` voice whose locale matches. `-o -` has `say` write WAVE to a temporary file, which then goes to stdout.
- **Rate:** `spd-say -r` gets (rate − 1) × 100, held between −100 and 100; `espeak-ng -s` 175 × rate words per minute, held between 80 and 450; System.Speech's `Rate` 10 × log₃(rate), rounded and held between −10 and 10.
- **Voices and languages:** `-v` is `spd-say -y`, `espeak-ng -v` and `SelectVoice` (after the same prefix-then-substring match); `-l` alone is `spd-say -l`, `espeak-ng -v <lang>` and the first installed voice of that culture. `-v '?'` and `--list` list `spd-say -L`, `espeak-ng --voices` and `GetInstalledVoices()`, from the first engine that has its tools; `--list` tags each voice with its engine, `[platform]`, `[ortllama]` or `[ollama]` (whose only voice is `default`).
- **Files:** `-o` on Linux uses `espeak-ng -w` (or `espeak -w`), since `spd-say` can't write one, and on Windows `SetOutputToWaveFile`. That WAV is rewritten into the format asked for by the same code as in SLICC: `WAVE` takes little-endian `UI8`, `I16`, `I24`, `I32`, `F32` and `F64`, `AIFF` big-endian `I8` to `I32`, and `caff` either byte order of `I8` to `I32`, `F32` and `F64`; anything else exits 2. Outside macOS, `-n`, `-a`, `--progress`, `--bit-rate` and `--quality` exit 2 as in SLICC, so do `--file-format`, `--data-format` and `--channels` without `-o`, and `-i` prints each line before speaking it.
- **Playback:** `-v` is `paplay --volume` (× 65536), `pw-play --volume`, `ffplay -volume` (× 100) and `MediaPlayer.Volume`; `-r` is `ffplay -af atempo` and `MediaPlayer.SpeedRatio`. `aplay` takes neither, and `paplay` and `pw-play` take no rate, so with `-v` or `-r` other than 1 the tools that can't do it are skipped. The PowerShell script pumps its thread's WPF dispatcher while `MediaPlayer` opens the file, so the open state and `MediaFailed` arrive; a `MediaFailed` error passes through, and a file still not open after 10 seconds fails with `cannot decode audio`. `-t` stops the tool after that many seconds, except on macOS, where it passes through. `-q` passes through on macOS and is ignored elsewhere; `-d` passes through on macOS and elsewhere prints the tool and its argv to stderr.
- **`scchime`:** writes the chime's WAV to a temporary file, plays it as `scplay` does, and deletes it.

#### Engines

`scsay` and `schear` use the first available engine in this order:

| | `scsay` | `schear` |
| --- | --- | --- |
| 1 | `platform`: the tool in the table above | `whisper`: whisper.cpp's `whisper-cli` (else `whisper-cpp`, Homebrew's older name), with `ffmpeg` |
| 2 | `ortllama`: Kokoro through slicc-ortllama | `ortllama`: Whisper through slicc-ortllama |
| 3 | `ollama`: an Ollama server | `ollama`: an Ollama server |

`--engine <name>` (or `SLICC_AUDIO_ENGINE`; the option wins) uses only that engine. `--model <id>` (or `SLICC_AUDIO_MODEL`) names the model for the engine that runs, so it is most useful with `--engine`; `platform` takes none. An engine is unavailable when its tool isn't on `PATH`, its package isn't installed, its server doesn't answer, its runtime doesn't load, or its model isn't there; one that is there and then errors fails, without falling back. When none is available, the command exits 1 with:

```
schear: no recognition engine available
  whisper: whisper-cli not found (brew install whisper-cpp ffmpeg)
  ortllama: model not cached (hf download onnx-community/whisper-tiny --include …)
  ollama: no server at http://127.0.0.1:11434 (install Ollama from https://ollama.com, then ollama serve)
```

The hints are per platform: on Linux, the distribution's `whisper-cpp` package or a build from github.com/ggml-org/whisper.cpp, and `espeak-ng` or `speech-dispatcher`; on Windows, `whisper-bin-x64.zip` from the whisper.cpp releases and `winget install Gyan.FFmpeg`.

- **`whisper`:** `ffmpeg -nostdin -loglevel error -i <file> -ar 16000 -ac 1 -c:a pcm_s16le -f wav <tmp>` turns the input into 16 kHz mono WAV, then `whisper-cli -m <model> -f <tmp> -l <lang|auto> -np -nt` prints the transcript (without `-nt` for `--timestamps`, with `-osrt` for `-S`). The model is a ggml file: `--model` takes a name such as `tiny`, `base.en` or `large-v3-turbo`, or a path to a `.bin`; the default is `base`. A named model is downloaded on first use from `${HF_ENDPOINT:-https://huggingface.co}/ggerganov/whisper.cpp/resolve/main/ggml-<name>.bin` into the cache directory: `SLICC_AUDIO_CACHE`, else `~/Library/Caches/slicc-audio` on macOS, `${XDG_CACHE_HOME:-~/.cache}/slicc-audio` on Linux and `%LOCALAPPDATA%\slicc-audio\Cache` on Windows. It goes to a `.part` file with its progress on stderr, and is renamed only when its SHA-256 matches the hub's `X-Linked-ETag`; otherwise it is deleted and the command exits 1.
- **`ortllama`:** `@ai-ecoverse/slicc-ortllama` (1.28.0 or later), an optional dependency, imported when needed. The command starts its server in-process (`startServer({ port: 0 })`, on 127.0.0.1), sends one request, and closes it (`close()`).
  - `scsay` posts `{ input, voice, speed, response_format: "wav" }` to `/v1/audio/speech` (Kokoro, voice `af_heart` unless `-v` or `-l` says otherwise, `speed` the rate held between 0.25 and 4) and plays the WAV as `scplay` does. Text over 4096 characters, the most slicc-ortllama and OpenAI's API take, goes in pieces of at most 4096, cut at sentence ends (else at spaces), and their audio is joined into one WAV; the `ollama` engine does the same. `-v '?'`, `--list` and the `-v` match use slicc-ortllama's [`GET /v1/audio/voices`](https://github.com/ai-ecoverse/slicc-ortllama#voices), with `?model=` when `--model` is set; a server without the endpoint leaves `-v` as given.
  - `schear` posts the file as multipart `file`, with `language` and `response_format` (`json`, `verbose_json` for `--timestamps`, `srt` for `-S`), to `/v1/audio/transcriptions`; slicc-ortllama decodes the formats itself.
  - Models: slicc-ortllama downloads nothing and reads only the Hugging Face cache (`HF_HUB_CACHE`, else `HF_HOME/hub`, else `~/.cache/huggingface/hub`); a model that isn't cached answers `404` with the `hf download` command that fetches it, and the command passes it on.
  - Runtime: ONNX Runtime comes through slicc-ortllama's Node loader (`@ai-ecoverse/slicc-ortllama/ort/node`), whose fallback notice is silenced: `onnxruntime-node` when installed, else `onnxruntime-web`'s WebAssembly, which slicc-ortllama depends on, so the engine works right after the installers on every platform, macOS x64 included ([without onnxruntime-node](https://github.com/ai-ecoverse/slicc-ortllama#without-onnxruntime-node)). `onnxruntime-node` (113 MB to download, 301 MB unpacked) isn't a dependency. When neither runtime loads, the engine is unavailable, and `--status`, the error that lists every engine, `--engine ortllama` and `--warmup` say `ortllama: no ONNX Runtime (npm install --prefix <dir> --no-save --ignore-scripts onnxruntime-node@<version>)`, with `<dir>` the package's directory and `<version>` the one slicc-ortllama asks for.
- **`ollama`:** the same OpenAI-compatible requests, to `OLLAMA_HOST` (`host`, `host:port` or a URL; default `http://127.0.0.1:11434`) under `/v1`. `scsay` asks for model `phonon` with voice `default` unless `--model` and `-v` say otherwise, and sends `speed` only when the rate isn't 1 (Phonon answers `400` to one). A model that isn't pulled is unavailable, with `ollama pull <model>` as the hint. Ollama 0.40.9 serves `/v1/audio/speech` but no `/v1/audio/transcriptions`, so for `schear` this engine needs `--model` and a server with the endpoint; a `404` there counts as unavailable. Any server with OpenAI's audio endpoints at `OLLAMA_HOST` works, and `schear --device` leaves it out unless that host is a loopback address.
- **The microphone:** every `schear` engine records it with `ffmpeg` into a temporary 16 kHz mono WAV, from `-f avfoundation -i :<device|0>` on macOS, `-f pulse -i <device|default>` on Linux when `pactl info` works (else `-f alsa -i <device|default>`), and `-f dshow -i audio=<device>` on Windows (by default the first device `-a` lists). `-af silencedetect=noise=-30dB:d=1` marks the pauses: ffmpeg is stopped (with `q` on its stdin) at the first pause after speech, or after `-T`. `-a` lists the devices through ffmpeg's `-list_devices true` (avfoundation, dshow) or `pactl list short sources` (else `arecord -L`). Without `ffmpeg`, no engine has the microphone. On macOS, the first recording makes the system ask whether the terminal may use the microphone.
- **`--status` and `--warmup`:** `--status` prints one line per engine, as in SLICC (`whisper: ready (whisper-cli, ffmpeg, ggml-base.bin)`, `whisper: model not downloaded (schear --warmup)`), and exits 0. `--warmup` readies the engine `--engine` names, else the first one in the order that has its tools: `whisper` downloads its model; `ortllama` runs the `hf download` command if `hf` is on `PATH`, else prints it and exits 1; `ollama` prints `ollama pull <model>` and exits 1; `platform` has nothing to fetch.

#### Errors

- **No tool:** `scplay: no audio player found (tried paplay, pw-play, aplay, ffplay)`, with the names tried on that platform, to stderr, exit 1. `scsay` and `schear` list their engines instead, as above.
- **A failing tool or engine:** its stderr or error message passes through, exit 1. A transcript or text to speak never does.
- **Arguments:** `-h` and `--help` print the usage to stdout and exit 0; an unknown option, a bad value, or an option the platform can't do prints `<cmd>: <error>` (such as `scsay: -a isn't supported on linux`) and the usage line to stderr, and exits 2.

**In SLICC, the SLICC commands win.** The package's `bin` and `slicc.commands` both name `scsay`, `schear`, `scplay` and `scchime`, so, as for slicc-clipboard's `sccopy`, the kernel takes the `slicc.commands` entry and bios removes pnpm's `bin` link for those names.

### Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

`npm install` runs `slicc-install-hooks`, which gives each worktree its own hooks through the committed `.githooks/`.

- `npm run lint`: Biome, the no-comment check and the other [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web) checks, plus `scripts/lint-sh.sh` (ShellCheck on each command with `sh/common.sh`, and `dash -n` on every script).
- `npm test`: the integration tests in `test/integration/`. The SLICC commands run on a real slicc-kernel behind a fake page hook, the page module on fake browser APIs, and `host/` against fake tools on a temporary `PATH` with the platform forced, and a fake OpenAI-compatible server for slicc-ortllama, Ollama and the ggml downloads. `install.test.mjs` runs the installers and `--upgrade` against a fake release and Node distribution.
- `npm run test:windows`: on Windows, the host tests and `windows.test.mjs`, which installs with `install.ps1` under Windows PowerShell and `pwsh` and exercises the launchers, real System.Speech and, given an audio device, real playback. CI runs it on `windows-latest`; elsewhere it is skipped.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`, with coverage of `host/` and `page/` in `coverage/unit/lcov.info`; with `SLICC_AUDIO_TRACE` set to a directory, `scripts/cover-sh.mjs` adds the line coverage of `bin/` and `sh/` from bash's xtrace. The pre-commit hook wants 100% coverage of the changed lines.

CI never downloads a real model and never records real audio; it plays real audio only in `windows.test.mjs`, on a machine with an audio device, which `windows-latest` doesn't have. CI is `.github/workflows/ci.yml` on [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline): lint, `npm test` on Linux, `npm run test:windows` on `windows-latest`, then on a pull request the Claude and Codex reviews; the merge queue requires `ci / integration` and `ci / review`. A push to `main` releases with semantic-release and publishes to npm with provenance, so commit messages follow [Conventional Commits](https://www.conventionalcommits.org).

## License

Apache-2.0
