# slicc-audio

![A felt parrot with headphones sits on the horn of a gramophone](https://raw.githubusercontent.com/ai-ecoverse/slicc-audio/main/docs/hero.webp)

Speech, listening and sound for SLICC and for ordinary computers. `say` reads text aloud, `hear` writes down what it hears, `afplay` plays a sound file and `chime` plays a short notification sound. They take the options of macOS `say` and `afplay` and of the [`hear`](https://github.com/sveinbjornt/hear) CLI wherever those make sense, so a script or an agent written for a Mac works in a SLICC tab too.

SLICC's kernel processes have no speakers or microphone; seven's page does, and slicc-audio lets a shell script use them. On macOS, Linux and Windows the same four commands are called `scsay`, `schear`, `scplay` and `scchime`, so they never shadow the host's own `say` or `afplay`; they hand off to the platform's own tools, or to local models through [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama) or [Ollama](https://ollama.com).

## Install

On macOS and Linux:

```sh
curl -fsSL https://get.sliccy.ai/slicc-audio | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/slicc-audio.ps1 | iex
```

If the short URLs are unreachable, the same `install.sh` and `install.ps1` are assets of the [latest release](https://github.com/ai-ecoverse/slicc-audio/releases/latest).

The installers don't need Node first: they use a Node 24 or later from `PATH`, or download an official one from nodejs.org, and put `scsay`, `schear`, `scplay` and `scchime` in `~/.local/bin` (on Windows, `%LOCALAPPDATA%\slicc-audio\bin`, which they add to your `PATH`). They take a few options:

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` | `-Dir DIR` | where the commands go |
| `--help` | `-Help` | print the usage |

Pass them after `sh -s --`, for example `curl -fsSL https://get.sliccy.ai/slicc-audio | sh -s -- --dir ~/bin`, or to `install.ps1` through a script block: `& ([scriptblock]::Create((irm https://get.sliccy.ai/slicc-audio.ps1))) -Version 0.4.0`. slicc-audio shares this installer with [slicc-open](https://github.com/ai-ecoverse/slicc-open#the-installer), slicc-capture and slicc-man.

With npm, on a machine with Node 24 or later, run `npm install -g @ai-ecoverse/slicc-audio`, or try it without installing: `npx -p @ai-ecoverse/slicc-audio scsay hello`.

In SLICC (slicc-kernel 1.153.0 or later), `pnpm add -g @ai-ecoverse/slicc-audio` puts `say`, `hear`, `afplay`, `chime` and the four `sc` names in `/usr/bin`. For natural voices and Whisper transcription there, also install and start slicc-ortllama: `pnpm add -g @ai-ecoverse/slicc-ortllama`, then `ortllama serve --detach`.

## `--upgrade`

Every host command takes `--upgrade`, which installs the latest release in place and prints `scsay: 0.4.0 → 0.5.0`, or `already up to date`. A command installed with npm prints the `npm install -g` line to run instead, and in SLICC it prints the `pnpm add -g` line. `--version` prints the version.

## Usage

```sh
say "The build is green"
say -v af_heart -o greeting.wav "Hello there"
hear -T 10
hear -i meeting.m4a --timestamps
afplay -v 0.5 done.mp3
make test; chime
```

On a host, use the `sc` names: `scsay "The build is green"`, `schear -i memo.m4a`, `scplay done.mp3`, `scchime`. Every command prints its usage with `-h` or `--help` (`-help` for `afplay`, as on macOS).

### say

```
say [-v voice] [-r rate] [-l lang] [-o file] [-i] [-f file | text ...]
say -v '?' | --list | --status | --warmup
```

`say` speaks its arguments, or the file `-f` names, or stdin. It plays the speech and returns when it is done.

| option | what it does |
| --- | --- |
| `-v voice` | a voice by name, matched by prefix, then anywhere in the name (Kokoro voices are ids such as `af_heart` and `bf_emma`); `-v '?'` and `--list` list them |
| `-r rate` | from 0.1 to 10 as a multiple of the normal speed, or above 10 as words per minute, as on macOS (175 is normal) |
| `-l lang` | a language such as `en-US`, `en-GB`, `es`, `fr`, `hi`, `it` or `pt`, which picks that language's default voice |
| `-o file` | writes the speech to a file instead of playing it: WAV, AIFF or CAF by its extension (`-o -` writes WAV to stdout); `--file-format`, `--data-format` and `--channels` take macOS `say`'s values for linear PCM |
| `-i` | prints each line as it starts being spoken |
| `--engine name`, `--model id` | pick the engine or model yourself (see [Engines](#engines)) |
| `--status`, `--warmup` | show which engines are ready, or fetch the model that's missing |

### hear

```
hear [-i file] [-l lang] [-T seconds] [-d device] [-x word] [-m] [--timestamps | -S]
hear -a | -s | --status | --warmup
```

`hear` listens to the microphone until a second of silence after you stop speaking, then prints what you said. With `-i` it transcribes a file instead.

| option | what it does |
| --- | --- |
| `-i file` | transcribes an audio file (WAV, mp3, FLAC, Ogg, WebM, M4A); `-i -` reads stdin |
| `-l lang` | the language; by default Whisper detects it |
| `-T seconds` (`-t`) | the longest it listens, up to 600 (default 30) |
| `-d device` | the microphone, by an id from `hear -a` |
| `-x word` | keeps listening across pauses, one line per pause, until a line ends with that word |
| `-m` | prints the whole transcript on one line |
| `--timestamps`, `-S` | for files: one timestamped line per segment, or SRT subtitles |
| `--device` | recognizes on this device only, never through a cloud service |
| `-s` | lists the languages the engine recognizes |
| `--engine name`, `--model id`, `--status`, `--warmup` | as for `say` |

When nobody speaks, `hear` prints `hear: no speech detected` and exits 1.

### afplay

```
afplay [-v volume] [-t time] [-r rate] [-q quality] [-d] file
```

`afplay` plays one audio file in any format the browser or platform decodes, and returns when playback ends. `-v` is the volume from 0 to 1, `-t` stops after that many seconds, `-r` is the speed from 0.25 to 4, `-q 1` keeps the pitch when the speed changes (in SLICC and on macOS), and `-d` prints the file's format and length before playing.

### chime

`chime` takes no arguments. It plays a short two-tone chime, the same everywhere, and returns when it ends: handy after a long job (`make test; chime`).

### Exit codes

Every command exits 0 on success, 1 when something fails (a missing tool, engine, file or permission, or no speech heard) and 2 for a bad option or one that can't work where it runs, such as `say -n` (network send) in SLICC.

## Engines

The commands use the first engine that is ready, in this order. An engine that is ready and then fails reports its error rather than falling back to the next one.

| | `say` | `hear` |
| --- | --- | --- |
| In SLICC | Kokoro through slicc-ortllama, then the browser's Web Speech API | Whisper through slicc-ortllama, then Web Speech (microphone only) |
| On a host | the platform's voice, then Kokoro through slicc-ortllama, then an Ollama server | whisper.cpp with `ffmpeg`, then Whisper through slicc-ortllama, then an Ollama server |

`--status` prints one line per engine saying whether it is ready and, if not, how to get it. `--warmup` fetches what the first usable engine is missing. When no engine is available, the command lists each one with an install hint for your platform (such as `brew install whisper-cpp ffmpeg`) and exits 1.

| setting | what it does |
| --- | --- |
| `--engine name`, `SLICC_AUDIO_ENGINE` | use only that engine: on a host `platform`, `ortllama` or `ollama` for `scsay`, and `whisper`, `ortllama` or `ollama` for `schear`; in SLICC `ortllama` or `platform` (Web Speech) |
| `--model id`, `SLICC_AUDIO_MODEL` | the model for that engine: a Hugging Face id for slicc-ortllama, a ggml name such as `base.en` or a `.bin` path for whisper.cpp, or an Ollama model |
| `OLLAMA_HOST` | where the Ollama engine (or any server with OpenAI's audio endpoints) listens; default `http://127.0.0.1:11434` |
| `SLICC_AUDIO_CACHE` | where whisper.cpp models are kept; default your platform's cache directory |
| `HF_HUB_CACHE`, `HF_HOME` | the Hugging Face cache slicc-ortllama reads its models from |

slicc-ortllama comes with the installers on a host and runs on every platform, on WebAssembly when `onnxruntime-node` isn't installed. Its models come from the Hugging Face cache; `--warmup` runs the `hf download` command that fills it, or prints it when `hf` isn't installed. See [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama#quick-start) for its models and voices.

## In SLICC

In SLICC the commands are small POSIX `sh` scripts. Each checks its own arguments, then asks seven's page to do the audio work through the kernel's `/dev/embedder` ([slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel), [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder)). The page uses Web Audio, `getUserMedia` and the Web Speech API, and reaches slicc-ortllama on the kernel's loopback, `http://11435.kernel.localhost`.

Browsers only play sound and open the microphone after a click, so seven's page asks for one first; without it a command fails with `needs a click in seven's page`, and a refused microphone gives `hear: microphone permission denied`. Ctrl-C or `kill` stops the sound, speech or recording at once.

The page's side ships as `@ai-ecoverse/slicc-audio/page`, a request hook in the kernel's `{ kinds, handle }` shape for `createKernel({ requests })` or `createNodeKernel({ requests })`. It does the audio only; permission checks are the embedder's, and seven adds its own.

## On a host

`scsay`, `schear`, `scplay` and `scchime` are small Node scripts that hand off to the first of these tools on your `PATH`:

| platform | `scsay` | `scplay`, `scchime` |
| --- | --- | --- |
| macOS | `say` | `afplay` |
| Linux | `spd-say`, `espeak-ng` or `espeak` | `paplay`, `pw-play`, `aplay` or `ffplay` |
| Windows | PowerShell with System.Speech | PowerShell with WPF's `MediaPlayer` |

On macOS every `say` and `afplay` option passes straight through, including the ones SLICC refuses. Elsewhere the commands translate the options for each tool and skip a player that can't do what you asked (`aplay` has no volume control, for example); `-o` on Linux writes with `espeak-ng`, since `spd-say` can't. `schear` records the microphone with `ffmpeg` for every engine; on macOS, the first recording asks whether your terminal may use the microphone.

In SLICC, the SLICC versions of `scsay`, `schear`, `scplay` and `scchime` win over the host ones.

## What you can rely on

- **Your words stay private.** The text you speak and the transcript you hear never appear in an error or a log, nor in a process's argv, except on Linux hosts with `spd-say`, which takes the text as an argument. Tools run with a fixed argv and no shell.
- **Nothing in SLICC plays or listens on its own.** seven's page checks every request and asks for a click first; the microphone also needs the browser's permission.
- **Downloads are checked.** The installers verify Node and the package against their SHA-256 sums. Apart from them and `--upgrade`, the only download is a whisper.cpp model on a host, kept only when its SHA-256 matches the hub's. slicc-ortllama reads only the Hugging Face cache and downloads nothing itself.
- **Your own commands stay yours.** The host commands never shadow `say` or `afplay`.
- **Compatibility:** Node 24 or later on a host (the installers fetch one if needed), slicc-kernel 1.153.0 or later in SLICC, and slicc-ortllama 1.28.0 or later for its engine.

## Related projects

- [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama#quick-start): the local speech and transcription server.
- [slicc-media](https://github.com/ai-ecoverse/slicc-media#capture): recording the microphone, camera or screen to a file.
- [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder): seven's page, which checks and answers the requests.
- [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel): the kernel the SLICC commands run on.
- [slicc-open](https://github.com/ai-ecoverse/slicc-open#the-installer): the shared installer.

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm run lint`: Biome, ShellCheck, `dash -n` and the [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web#rules-every-repo-follows) rules, such as no comments anywhere.
- `npm test`: the integration tests in `test/integration/`, which specify how the commands behave. They run the SLICC commands on a real slicc-kernel, the page module on fake browser APIs, and the host commands against fake tools on `PATH` and a fake model server, so nothing downloads a real model or touches real audio.
- `npm run test:windows`: on Windows, the installer, the launchers and the real System.Speech.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`, with coverage; the pre-commit hook wants every changed line covered.

CI runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline): lint, the integration tests on Linux and Windows, and AI reviews on pull requests. A push to `main` releases to npm through semantic-release, so commit messages follow [Conventional Commits](https://www.conventionalcommits.org).

## License

Apache-2.0
