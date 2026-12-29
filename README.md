<div align="center">

# 🎬 Awesome Video & Animation

**Pick a task, find the right open-source video / animation tool.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-140-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Workflows](#workflows)
- [Tools by task](#by-task)
  - [Planning](#task-plan)
  - [Editing](#task-edit)
  - [Captions](#task-captions)
  - [Audio](#task-audio)
  - [Motion graphics](#task-motion)
  - [3D](#task-3d)
  - [AI generation](#task-gen)
  - [Effects & enhancement](#task-fx)
  - [Design & taste](#task-design)
  - [Styles](#task-style)
  - [Render & encode](#task-render)
  - [Analysis](#task-analysis)
  - [End-to-end pipelines](#task-pipeline)
  - [Assets](#task-asset)
  - [Meta](#task-meta)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Planning** — [Storyboard / scene sketch](#task-plan-storyboard) (2)
- **Editing** — [Jump cut / silence removal](#task-edit-jump-cut) (2) · [Trim & concat](#task-edit-trim-concat) (11) · [Reframe to 9:16](#task-edit-reframe) (1) · [Highlight / clip extraction](#task-edit-highlight) (3)
- **Captions** — [Speech-to-text](#task-captions-asr) (21) · [Word-level timestamps](#task-captions-word-timing) (2) · [Styled burn-in captions](#task-captions-burn-in) (1) · [Subtitle translation](#task-captions-translate) (4)
- **Audio** — [Sound effects](#task-audio-sfx) (4) · [Denoise / enhance](#task-audio-denoise) (3) · [Loudness / mastering](#task-audio-loudness) (2) · [Vocal / stem separation](#task-audio-separation) (5)
- **Motion graphics** — [Programmatic video (code→video)](#task-motion-code-video) (22) · [Web animation libraries (timelines](#task-motion-web-animation) (5) · [Keyframe / timeline editor](#task-motion-keyframe-editor) (1) · [Vector / Lottie animation](#task-motion-vector-lottie) (2) · [Hand-drawn / painted 2D](#task-motion-hand-drawn) (3) · [Kinetic typography](#task-motion-kinetic-type) (1) · [Explainer / math animation](#task-motion-explainer) (3) · [Audio-reactive visuals](#task-motion-audio-reactive) (2)
- **3D** — [Web 3D (browser)](#task-3d-web) (3) · [Blender automation](#task-3d-blender) (6) · [Headless 3D / VFX engines for agents](#task-3d-engine) (1)
- **AI generation** — [Text to video](#task-gen-text-to-video) (7) · [Image to video](#task-gen-image-to-video) (3) · [Talking avatar / lip-sync](#task-gen-avatar) (4) · [Generation workflow / node graph](#task-gen-workflow) (4)
- **Effects & enhancement** — [Upscale / restore](#task-fx-upscale) (2) · [Frame interpolation](#task-fx-interpolate) (1) · [Background removal](#task-fx-matting) (2) · [Face swap / face manipulation](#task-fx-face-swap) (1)
- **Design & taste** — [Anti-"AI look" design](#task-design-anti-slop) (2) · [Motion design principles](#task-design-motion-principles) (1) · [AI design workspace](#task-design-workspace) (1)
- **Styles** — [Style packs / prompt libraries](#task-style-library) (6)
- **Render & encode** — [HTML → MP4](#task-render-html-to-video) (2) · [Code framework render](#task-render-code-to-video) (1) · [Encode / convert](#task-render-encode) (2)
- **Analysis** — [Scene detection](#task-analysis-scene-detect) (2)
- **End-to-end pipelines** — [Short-form / talking-head auto pipeline](#task-pipeline-short-form) (5) · [Agentic long-form / film production](#task-pipeline-film) (6)
- **Assets** — [Media download](#task-asset-download) (3)
- **Meta** — [Other curated lists](#task-meta-collection) (2)

<a id="workflows"></a>
## Workflows

### Talking-head short (Reels / Shorts / TikTok)

From a raw 1–3 min talking-head take to a captioned 9:16 short — the maintainer's own pipeline.

1. **Grab source / reference clips** — [yt-dlp](https://github.com/yt-dlp/yt-dlp)
2. **Clean the voice** — [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet), [Demucs](https://github.com/adefossez/demucs)
3. **Transcribe with word timings (zh-TW: Breeze ASR)** — [WhisperX](https://github.com/m-bain/whisperX), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25), [Whisper](https://github.com/openai/whisper)
4. **Jump-cut silences & filler** — [auto-editor](https://github.com/WyattBlue/auto-editor), [AutoCut](https://github.com/mli/autocut)
5. **Reframe / pick highlights** — [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator), [PySceneDetect](https://github.com/Breakthrough/PySceneDetect)
6. **Captions, title cards, motion (code)** — [Remotion](https://github.com/remotion-dev/remotion), [HyperFrames](https://github.com/heygen-com/hyperframes), [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner)
7. **Loudness to −14 LUFS & encode** — [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize), [FFmpeg](https://github.com/FFmpeg/FFmpeg)
8. **Or let an agent run the whole pipeline** — [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

<a id="by-task"></a>
## Tools by task

<a id="task-plan"></a>
### Planning

<a id="task-plan-storyboard"></a>
#### Storyboard / scene sketch

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Excalidraw](https://github.com/excalidraw/excalidraw) | app | 138.2k | 🟢 | 📚 | Virtual whiteboard for hand-drawn-style diagrams; used to sketch storyboards / scene plans |
| [rea-video](https://github.com/JuneYaooo/rea-video) | skill | 22.4k | 🟢 | 🤖 | Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。 |

<a id="task-edit"></a>
### Editing

<a id="task-edit-jump-cut"></a>
#### Jump cut / silence removal

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | Edit video by editing its transcript in a text editor |
| [auto-editor](https://github.com/WyattBlue/auto-editor) 🏠 | CLI | 6.7k | 🟢 | 🤖⌨️ | Automatically cuts silent / dead sections from video and audio |

<a id="task-edit-trim-concat"></a>
#### Trim & concat

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | framework | 115.2k | 🟢 | 🤖⌨️🧩 | Open-source AI video editor by HeyGen: write HTML, render MP4; works with Claude Code, Codex or Studio app |
| [OpenCut](https://github.com/OpenCut-app/OpenCut) | app | 101.2k | 🟢 | — | The open-source CapCut alternative |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | Universal audio/video encode, decode, filter and mux toolkit |
| [video-use](https://github.com/browser-use/video-use) | skill | 32.8k | 🟢 | 🤖 | Edit videos with coding agents |
| [Concat](https://github.com/jub0t/Concat) | app | 30.3k | 🟡 | 📚 | The open-source CapCut alternative (with MCP). |
| [filmcraft](https://github.com/storytold/filmcraft) | app | 20.5k | 🟢 | 📚 | FilmCraft: An open-source, nonlinear video editor written from scratch in pure Rust |
| [MoviePy](https://github.com/Zulko/moviepy) 🏠 | library | 15.4k | 🟢 | 📚 | Video editing with Python (cut, concat, titles, compositing) |
| [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | MCP | 5.0k | 🟢 | 🔌 | MCP server for DaVinci Resolve Studio enabling Claude, Cursor, and other agents to control timelines, clips, and color workflows directly. |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | app | 3.9k | 🟡 | 🔌 | Open-source, local-first conversational AI video editor with a professional multi-track timeline, Agent Skills, MCP integration, and Remotion rendering. |
| [agent-plugin](https://github.com/ChatCut-Inc/agent-plugin) | MCP | 1.2k | 🟢 | 🤖🔌 | AI video editor for agents. ChatCut plugin and MCP server for Codex, ChatGPT, Claude Code, Cursor, Grok, Gemini CLI, WorkBuddy, Doubao Work and Qwen Work: edit your own footage by chatting, add captio |
| [Video Editing as Coding (vecode)](https://github.com/nagara214/video-editing-as-coding) | skill | 28 | 🟢 | 🤖🔌⌨️🧩 | Turns a video into an executable 3D Blender scene program so coding agents edit camera, physics, layout and appearance by writing Blender code; ships as skill, MCP and CLI |

<a id="task-edit-reframe"></a>
#### Reframe to 9:16

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) 🏠 | app | 6.9k | 🟢 | ⌨️ | Long videos → 9:16 shorts: LLM highlight detection, Whisper, auto vertical crop |

<a id="task-edit-highlight"></a>
#### Highlight / clip extraction

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | app | 25.4k | 🟢 | 🔌 | Local-first open-source OpusClip alternative with MCP server: turns long videos and podcasts into captioned short clips with titles and hooks. |
| [openshorts](https://github.com/mutonby/openshorts) | app | 11.0k | 🟢 | 🤖 | Open source AI clip generator: turns long videos into viral 9:16 shorts with AI moment detection, face tracking, subtitles and dubbing. Self-host free with Docker (MIT), or use the cloud with GPU spee |
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) 🏠 | app | 6.9k | 🟢 | ⌨️ | Long videos → 9:16 shorts: LLM highlight detection, Whisper, auto vertical crop |

<a id="task-captions"></a>
### Captions

<a id="task-captions-asr"></a>
#### Speech-to-text

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | model | 116.5k | 🟢 | ⌨️📚 | Robust speech recognition (with word timestamps) |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | library | 56.6k | 🟢 | 📚 | Port of OpenAI's Whisper model in C/C++ |
| [Handy](https://github.com/cjpais/Handy) | app | 44.1k | 🟢 | — | A free, open source, and extensible speech-to-text application that works completely offline. |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 🏠 | library | 27.9k | 🟢 | 📚 | Whisper transcription reimplemented with CTranslate2 — faster, less memory |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | ASR with word-level timestamps and speaker diarization |
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | app | 23.7k | 🟢 | — | Offline desktop transcription & translation powered by Whisper |
| [FunASR](https://github.com/modelscope/FunASR) | framework | 21.5k | 🟢 | 🔌 | Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving. |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | app | 16.9k | 🟡 | 🤖 | LLM-powered subtitle assistant: transcribe, segment, correct, translate, burn in |
| [FluidVoice](https://github.com/altic-dev/FluidVoice) | app | 13.9k | 🟡 | — | Fastest and only macOS Dictation app with on-device STT and custom trained AI enhancement model. Windows, iOS testflight!  Android, Linux waitlist open! A local Wispr Flow alternative. Follow https:// |
| [Hex](https://github.com/anomalyco/hex) | app | 12.2k | 🟢 | — | Cross-platform local voice dictation app (macOS, Windows, Linux): hold a hotkey to speak and paste, with Traditional Chinese UI support. |
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | Edit video by editing its transcript in a text editor |
| [Cicada (知了)](https://github.com/wquguru/cicada) | app | 4.9k | 🟢 | — | Free open-source live bilingual subtitles, simultaneous interpretation, and AI meeting notes from system audio across macOS, Windows, Linux, and Android. |
| [flycut-caption](https://github.com/x007xyz/flycut-caption) | library | 1.8k | ⚪ | 📚 | A complete video subtitle editing React component with AI-powered speech recognition and visual editing capabilities. |
| [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) | model | 1.6k | 🟢 | 📚 | Fun-ASR speech recognition models, with native Hugging Face Transformers support for Fun-ASR-Nano and separate FunASR, vLLM and llama.cpp deployment paths. |
| [FireRedASR2S](https://github.com/FireRedTeam/FireRedASR2S) | model | 764 | 🟢 | 📚 | A SOTA Industrial-Grade All-in-One ASR system with ASR, VAD, LID, and Punc modules. FireRedASR2 supports Chinese (Mandarin, 20+ dialects/accents), English, code-switching, and both speech and singing  |
| [Taiwan Tongues ASR CE](https://github.com/adi-gov-tw/Taiwan-Tongues-ASR-CE) | model | 128 | 🟢 | 📚 | Open ASR for Taiwan's languages: Mandarin, Taiwanese Hokkien, Hakka and English, with training/fine-tuning scripts and offline + streaming API services |
| [BlackBear-ASR (黑熊)](https://github.com/OpenFormosa/blackbear-asr) | model | 45 | 🟢 | ⌨️📚 | Open-source streaming ASR model that recognizes both Taiwanese Mandarin and Taiwanese Hokkien (Taigi) in a single model. |
| [ListenMiao](https://github.com/Scorpio-meow/ListenMiao) | app | 5 | 🟢 | 🤖🔌⌨️ | Local subtitle and transcription tool powered by Breeze ASR 25/26 for Taiwanese Mandarin, code-switching, and Taiwanese Hokkien, with diarization, SRT export, CLI, MCP, and Agent Skill. |
| [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) 🏠 | model | 🤗 | 🟢 | 📚 | MediaTek Research ASR fine-tuned from Whisper large-v2 for Taiwanese Mandarin & code-switching |
| [asr-crosscheck](https://github.com/romanticamaj/asr-crosscheck) 🏠 | CLI | 0 | 🟢 | ⌨️ | Cross-model transcription for recordings a single ASR pass can't handle — flags only the segments a human needs to review |
| [haoji](https://github.com/romanticamaj/haoji) 🏠 | app | 0 | 🟢 | — | 好記 — account-free Traditional-Chinese meeting recorder. iOS/Android app + self-hosted GPU backend (Breeze ASR, pyannote, Ollama) with a web control console. |

<a id="task-captions-word-timing"></a>
#### Word-level timestamps

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | model | 116.5k | 🟢 | ⌨️📚 | Robust speech recognition (with word timestamps) |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | ASR with word-level timestamps and speaker diarization |

<a id="task-captions-burn-in"></a>
#### Styled burn-in captions

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | app | 16.9k | 🟡 | 🤖 | LLM-powered subtitle assistant: transcribe, segment, correct, translate, burn in |

<a id="task-captions-translate"></a>
#### Subtitle translation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | app | 23.7k | 🟢 | — | Offline desktop transcription & translation powered by Whisper |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) 🏠 | app | 19.9k | 🟢 | — | Netflix-level subtitle cutting, translation, alignment and dubbing, one click |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | app | 16.9k | 🟡 | 🤖 | LLM-powered subtitle assistant: transcribe, segment, correct, translate, burn in |
| [OpenCreator](https://github.com/krillinai/OpenCreator) | app | 15.2k | 🟢 | 🤖 | Formerly KrillinAI, VideoTranslation and Dubbing Tool for 120+ Languages. Open-source AI workspace for creators, powered by Codex. Video downloader, video translation, create videos, images, audios, a |

<a id="task-audio"></a>
### Audio

<a id="task-audio-sfx"></a>
#### Sound effects

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | model | 24.1k | 🟢 | 📚 | Meta's library for audio generation research: MusicGen (text→music), AudioGen (text→sound) |
| [earshot](https://github.com/Leonxlnx/earshot) | skill | 8.0k | 🟢 | 🤖⌨️📚🧩 | Sound effects for coding agents: describe in words, rendered in code; CPU-only, no audio model |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | library | 3.9k | 🟢 | 📚 | Training and inference code for Stability's conditional audio diffusion models |
| [video-scoring](https://github.com/romanticamaj/video-scoring) 🏠 | skill | 0 | 🟢 | 🤖 | 把剪好的影片變成 Cubase 成音工程 —— agent 驅動的 spotting 管線：ASR + 鏡頭分析 + 畫面理解交叉比對出音效點，接 Splice 與 Suno，輸出 .dawproject |

<a id="task-audio-denoise"></a>
#### Denoise / enhance

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) 🏠 | model | 5.3k | 🟢 | ⌨️📚 | Real-time noise suppression using deep filtering |
| [Inworld Voice Isolator](https://github.com/inworld-ai/voice-isolator) | model | 744 | 🟢 | 📚 | Apache-2.0 48 kHz voice isolation models (64M offline and 58M real-time) for separating clean speech from background noise and mixed audio. |
| [openaudiofix](https://github.com/romanticamaj/openaudiofix) 🏠 | app | 0 | 🟢 | — | Repair damaged recordings on your own computer: rebuild clipped peaks, fix dropouts, remove noise, keep only speech. Samples outside repairs stay bit-exact. |

<a id="task-audio-loudness"></a>
#### Loudness / mastering

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | Universal audio/video encode, decode, filter and mux toolkit |
| [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) 🏠 | CLI | 1.6k | 🟢 | ⌨️📚 | EBU R128 / loudness normalization for audio and video via ffmpeg |

<a id="task-audio-separation"></a>
#### Vocal / stem separation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Spleeter](https://github.com/deezer/spleeter) 🏠 | model | 28.6k | 🟢 | ⌨️📚 | Deezer's source separation library with pretrained 2/4/5-stem models |
| [Ultimate Vocal Remover (UVR)](https://github.com/Anjok07/ultimatevocalremovergui) 🏠 | app | 28.4k | 🟢 | — | GUI for state-of-the-art vocal/instrument separation models (MDX-Net, Demucs, VR) |
| [Demucs](https://github.com/adefossez/demucs) 🏠 | model | 3.8k | 🟢 | ⌨️📚 | Hybrid spectrogram/waveform source separation (vocals, drums, bass, other) |
| [asteroid](https://github.com/asteroid-team/asteroid) | library | 2.6k | 🟢 | 📚 | The PyTorch-based audio source separation toolkit for researchers |
| [DeFormer](https://github.com/facebookresearch/DeFormer) | model | 1.1k | 🟠 | ⌨️📚 | Meta's latent music source separation into 12 instrument stems (drums, bass, vocals, piano, guitars, wind, keys, strings and more); CC BY-NC 4.0, non-commercial |

<a id="task-motion"></a>
### Motion graphics

<a id="task-motion-code-video"></a>
#### Programmatic video (code→video)

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | framework | 115.2k | 🟢 | 🤖⌨️🧩 | Open-source AI video editor by HeyGen: write HTML, render MP4; works with Claude Code, Codex or Studio app |
| [Open Design](https://github.com/nexu-io/open-design) | app | 113.8k | 🟢 | 🤖🧩 | Local-first collaborative AI design-agent workspace: motion, prototypes, sites, slides, images, videos |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) 🏠 | framework | 91.5k | 🟡 | 🤖⌨️ | Agentic video production system: 12 pipelines, 100+ tools, 700+ agent skill/knowledge files |
| [Remotion](https://github.com/remotion-dev/remotion) | framework | 82.0k | 🟠¹ | 🤖⌨️📚 | Make videos programmatically with React |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | style pack | 34.0k | 🟠 | 🤖🧩 | Toolbox of film styles made in code for Claude Code: 99 styles, each a style prompt + demo film, no video model |
| [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | skill | 29.5k | 🟢 | 🤖 | AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards, 150 motion previews, beat sync, sound design, Motion Workbench & JianYing (CapCut CN)  |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | framework | 21.7k | 🟢 | 📚 | Visualize ideas with code — animated explainers in TypeScript with an editor |
| [openmotion](https://github.com/nexu-io/openmotion) | app | 21.2k | 🟢 | 🤖 | The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A fu |
| [Cinetic](https://github.com/Leonxlnx/cinetic) 🎯 | skill | 14.7k | 🟢 | 🤖🧩 | Motion design skill for coding agents (v3): give it a brief for a launch film, feature demo, product update or explainer, and Cinetic Studio helps the agent write the script, animate original artwork, cut to music and sound effects, and check the export. Delivers the film plus editable source. Default 1920×1080 at 60 fps. Also ships the older Cinetic 2 Remotion kit for existing projects. Studio tools need Python 3.10+ and FFmpeg; the Remotion kit needs Node 22+ and ffmpeg 6+. |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) | skill | 10.5k | ⚪ | 🤖 | Official Remotion agent skills (best practices for Remotion projects) |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | skill | 9.3k | 🟢 | 🤖 | 艺术动画skill：35种艺术风格、9种解说语法，用代码让画动起来。 |
| [fframes](https://github.com/dmtrKovalenko/fframes) | framework | 7.9k | 🟢 | 📚 | programmatic video rendering framework that is actually fast |
| [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | skill | 7.9k | 🟢 | 🤖 | Claude skill for local 55–70s vertical animated story shorts (2D characters in a 3D world) built with Three.js and Remotion. |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | style pack | 5.1k | 🟢 | — | 15 motion-design styles, each a film coded by an LLM from one prompt, with prompts and full source |
| [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | skill | 4.2k | 🟢 | 🤖 | 16 Claude Code skills for making animated Reels with no footage needed: 3D cartoon explainers, stick figures, 3D map routes, exploded views, charts, and more. |
| [huashu-motion](https://github.com/alchaincyf/huashu-motion) | skill | 3.9k | 🟢 | 🤖 | Agent skill for commercial-grade product launch films: composes music and supports point-at-the-frame editing with your coding agent. |
| [motion-skills](https://github.com/iart-ai/motion-skills) | skill | 3.8k | 🟢 | 🤖🔌 | 56 open-source skills that teach your AI coding agent to make motion graphics, animation & video — kinetic typography, data-viz, explainers, TikTok/Reels, WebGL, Manim. 19 installable packs. By iart.a |
| [CineCode](https://github.com/sarpstar/cinecode) | skill | 3.7k | 🟢 | 🤖 | Code-driven filmmaking skill for Claude Code and Cursor: writes the script, generates every frame in code, designs sound, and exports MP4. |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | Agent plugin/skills: art & animation written as code (loops, illustrations, launch videos), deterministic renders |
| [LumReels](https://github.com/lumtekvn/lumreels) | skill | 1.0k | 🟢 | 🤖⌨️ | Text-to-vertical-video tool in 160+ styles: AI codes each HTML/SVG/WebGL scene and renders 9:16 1080×1920 MP4s. |
| [ZeroChrome](https://github.com/codejunkie99/zerochrome) | framework | 399 | 🟠¹ | ⌨️📚 | Experimental programmatic video engine rewritten from Remotion in Rattle, with no Chromium or Node.js runtime (native Linux x86-64; macOS via a Skia engine) |
| [Opus 5.6 Blender Motion Graphics Skill](https://github.com/Hash-7777/Opus-5.6_blender_motion_graphics_skill) | skill | 87 | 🟢 | 🤖 | Agent skill that turns one sentence into a 3D motion graphics video in Blender (launch films, explainers, trailers, logo animations), with voice cloning and original music |

<a id="task-motion-web-animation"></a>
#### Web animation libraries (timelines

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [anime.js](https://github.com/juliangarnier/anime) | library | 76.6k | 🟢 | 📚 | Lightweight JavaScript animation engine |
| [Motion](https://github.com/motiondivision/motion) | library | 37.6k | 🟢 | 🤖📚 | Animation library for React and JavaScript (springs, layout animation) |
| [GSAP](https://github.com/greensock/GSAP) | library | 33.2k | 🟠 | 📚 | GreenSock Animation Platform — JS animation library (timelines, easing, plugins) |
| [GSAP skills](https://github.com/greensock/gsap-skills) 🏛 | skill | 20.6k | 🟢 | 🤖🧩 | Official AI skills teaching coding agents to use GSAP correctly |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | Agent skill for games, interactive scenes and animations in a pop-up papercraft style |

<a id="task-motion-keyframe-editor"></a>
#### Keyframe / timeline editor

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Theatre.js](https://github.com/theatre-js/theatre) 👀 | library | 13.5k | 🟢 | 📚 | Motion design editor for the web (in-browser keyframe/timeline editor) |

<a id="task-motion-vector-lottie"></a>
#### Vector / Lottie animation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) 👀 | library | 33.5k | 🟢 | 📚 | Renders After Effects animations (Lottie JSON) natively on web, Android, iOS and React Native |
| [pixel2motion](https://github.com/nolangz/pixel2motion) | skill | 2.8k | 🟢 | 🤖 | AI logo animation skill: turn raster logos into smooth SVG animation, animated HTML demos, GIF/video previews, and motion QA evidence. |

<a id="task-motion-hand-drawn"></a>
#### Hand-drawn / painted 2D

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | template | 3.8k | 🟢 | — | Starter kit for animating hand-painted cartoons with Claude: p5.js + p5.brush, 31 acted emotions, model guide |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | Agent plugin/skills: art & animation written as code (loops, illustrations, launch videos), deterministic renders |
| [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) | skill | 660 | 🟢 | 🤖🧩 | Video-making skills for Claude Code: hand-painted animation, kinetic-typography reels — all in code |

<a id="task-motion-kinetic-type"></a>
#### Kinetic typography

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) | skill | 660 | 🟢 | 🤖🧩 | Video-making skills for Claude Code: hand-painted animation, kinetic-typography reels — all in code |

<a id="task-motion-explainer"></a>
#### Explainer / math animation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | framework | 21.7k | 🟢 | 📚 | Visualize ideas with code — animated explainers in TypeScript with an editor |
| [stickman-video-director](https://github.com/doorlessai/stickman-video-director) | skill | 15.4k | 🟢 | 🤖 | AI Agent Skill (Claude Code, Codex & more): Turn any script into animated stickman videos for faceless YouTube, Shorts & TikTok. 20+ styles with voiceover, captions & SFX. Free & open-source (MIT). |
| [explainer-video](https://github.com/doorlessai/explainer-video) | skill | 7.2k | 🟢 | 🤖 | Agent skill that generates 1080p explainer videos from a prompt using 132 Three.js, WebGL, and Canvas templates across 100+ YouTube animation styles (Vox, Kurzgesagt, etc.). |

<a id="task-motion-audio-reactive"></a>
#### Audio-reactive visuals

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [astrofox](https://github.com/astrofox-io/astrofox) | app | 2.0k | 🟢 | — | Astrofox is a motion graphics program that lets you turn audio into stunning visuals. |
| [modV](https://github.com/vcync/modV) | app | 498 | 🟢 | — | modular audio visualisation powered by JavaScript |

<a id="task-3d"></a>
### 3D

<a id="task-3d-web"></a>
#### Web 3D (browser)

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Three.js](https://github.com/mrdoob/three.js) | library | 123.1k | 🟢 | 📚 | JavaScript 3D library (WebGL/WebGPU) |
| [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | library | 34.7k | 🟢 | 📚 | React renderer for Three.js |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | framework | 26.8k | 🟢 | 🤖📚 | Open web game & rendering engine |

<a id="task-3d-blender"></a>
#### Blender automation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Blender MCP](https://github.com/ahujasid/mcp-for-blender) | MCP | 42.0k | 🟠 | 🔌🧩 | Community MCP server + add-on to control Blender with any LLM |
| [blender-skills](https://github.com/EL4CTEO/blender-skills) | skill | 7.9k | 🟢 | 🤖 | Professional Blender 5.x workflows (modeling, UV, PBR, baking, rigging, animation, export, QA) packaged as Agent Skills for Claude Code, Codex, Gemini CLI, and Cursor. |
| [Physika](https://github.com/voyager-so/physika) | library | 732 | 🟠 | 🤖⌨️📚 | Open-source physics engine for AI agents, starting in Blender: cloth, soft bodies, rigid bodies, fracture, smoke, fire, liquid, particles and hair; bake in Blender or script it in Python |
| [Opus 5.6 Blender Motion Graphics Skill](https://github.com/Hash-7777/Opus-5.6_blender_motion_graphics_skill) | skill | 87 | 🟢 | 🤖 | Agent skill that turns one sentence into a 3D motion graphics video in Blender (launch films, explainers, trailers, logo animations), with voice cloning and original music |
| [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) | skill | 50 | 🟢 | 🤖 | Claude skill: stop-motion claymation films in Blender from one prompt |
| [Video Editing as Coding (vecode)](https://github.com/nagara214/video-editing-as-coding) | skill | 28 | 🟢 | 🤖🔌⌨️🧩 | Turns a video into an executable 3D Blender scene program so coding agents edit camera, physics, layout and appearance by writing Blender code; ships as skill, MCP and CLI |

<a id="task-3d-engine"></a>
#### Headless 3D / VFX engines for agents

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [vork](https://github.com/voyager-so/vork) | framework | 2.9k | ⚪ | 📚 | Headless 3D, VFX, and motion graphics engine for agents |

<a id="task-gen"></a>
### AI generation

<a id="task-gen-text-to-video"></a>
#### Text to video

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | app | 153.5k | 🟡 | 📚 | Modular node-graph GUI, API and backend for diffusion models (image & video) |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) 🏠 | model | 21.1k | 🟢 | ⌨️ | Open large-scale video generation models — major upgrade of Wan2.1 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | model | 13.0k | 🟠¹ | ⌨️ | Tencent's systematic framework for large video generation models |
| [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) 🏠 | model | 10.8k | 🟢 | ⌨️📚 | Python inference + LoRA trainer for the LTX-2 audio–video model (hosts LTX-2.5) |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | app | 6.7k | 🟢 | — | Local desktop app for AI video generation running MiniMax H3 in as little as 8 GB VRAM + 16 GB RAM. |
| [FastVideo](https://github.com/hao-ai-lab/FastVideo) | framework | 4.9k | 🟢 | 📚 | A unified inference and post-training framework for accelerated video generation. |
| [SparkDiffusion](https://github.com/AlibabaResearch/SparkDiffusion) | framework | 551 | 🟢 | 📚 | Video-generation acceleration framework (up to 265x on Wan) plus SparkStreamer for streaming audio-visual generation; community ComfyUI nodes available |

<a id="task-gen-image-to-video"></a>
#### Image to video

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) 🏠 👀 | model | 27.4k | 🟢 | 📚 | Stability AI's reference code for SDXL, SD-Turbo and Stable Video Diffusion |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) 🏠 | model | 21.1k | 🟢 | ⌨️ | Open large-scale video generation models — major upgrade of Wan2.1 |
| [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) 🏠 | model | 10.8k | 🟢 | ⌨️📚 | Python inference + LoRA trainer for the LTX-2 audio–video model (hosts LTX-2.5) |

<a id="task-gen-avatar"></a>
#### Talking avatar / lip-sync

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) | app | 4.2k | 🟡 | — | Open-source WebGL2 Live2D animation and local face-tracking studio: rig a character from layered art and drive it with your webcam |
| [Ultralight-Digital-Human](https://github.com/anliyuan/Ultralight-Digital-Human) | model | 2.7k | ⚪ | 📚 | 一个超轻量级、可以在移动端实时运行的数字人模型 |
| [LiveTalk](https://github.com/GAIR-NLP/LiveTalk) | model | 358 | ⚪ | 📚 | Real-time multimodal interactive video diffusion: talking avatars that respond live (GAIR-NLP). |
| [OpenHeyGen](https://github.com/imagine-art/OpenHeyGen) | app | 33 | 🟢 | — | Open-source HeyGen alternative and presenter video studio: script, presenter photo and voice become a captioned talking video in the browser or with local model plugins |

<a id="task-gen-workflow"></a>
#### Generation workflow / node graph

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | app | 153.5k | 🟡 | 📚 | Modular node-graph GUI, API and backend for diffusion models (image & video) |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) 🏠 | app | 4.9k | 🟢 | — | Modular AI image/video generation web UI with a ComfyUI backend |
| [H3 Motion Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) | plugin | 1.6k | 🟡 | — | ComfyUI nodes that chain MiniMax H3 clips so motion and audio genuinely continue across joins |
| [Craft Flow](https://github.com/ZSeven-W/craft-flow) | app | 483 | 🟢 | 🤖🔌 | AI-native creative studio for Google Antigravity: generate images and videos with your Google Flow credits, then edit layers, SVG text and timelines locally |

<a id="task-fx"></a>
### Effects & enhancement

<a id="task-fx-upscale"></a>
#### Upscale / restore

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 👀 | model | 38.4k | 🟢 | ⌨️📚 | Practical image/video restoration and upscaling |
| [video2x](https://github.com/k4yt3x/video2x) | app | 23.3k | 🟡 | — | A machine learning-based video super resolution and frame interpolation framework. Est. Hack the Valley II, 2018. |

<a id="task-fx-interpolate"></a>
#### Frame interpolation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Practical-RIFE](https://github.com/hzwer/Practical-RIFE) | model | 1.1k | 🟢 | 📚 | More practical frame interpolation approach. |

<a id="task-fx-matting"></a>
#### Background removal

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [rembg](https://github.com/danielgatis/rembg) | CLI | 26.4k | 🟢 | ⌨️📚 | Removes image backgrounds (CLI, Python library, HTTP server) |
| [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) 🏠 | model | 4.6k | 🟢 | 📚 | High-resolution dichotomous segmentation — state-of-the-art background removal |

<a id="task-fx-face-swap"></a>
#### Face swap / face manipulation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [facefusion](https://github.com/facefusion/facefusion) | app | 31.3k | ⚪ | — | Industry leading face manipulation platform |

<a id="task-design"></a>
### Design & taste

<a id="task-design-anti-slop"></a>
#### Anti-"AI look" design

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Hallmark](https://github.com/Nutlope/hallmark) | skill | 73.3k | 🟢 | 🤖🧩 | Anti-AI-slop design skill for Claude Code, Cursor and Codex |
| [unslop](https://github.com/heydamir/unslop) | skill | 34.6k | 🟢 | 🤖🧩 | Claude skill that turns vibecoded, AI-looking UI into a designed interface |

<a id="task-design-motion-principles"></a>
#### Motion design principles

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) 🏛 | skill | 5.2k | 🟢 | 🤖 | Motion design principles for AI agents: timing, easing, choreography, Disney principles |

<a id="task-design-workspace"></a>
#### AI design workspace

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Open Design](https://github.com/nexu-io/open-design) | app | 113.8k | 🟢 | 🤖🧩 | Local-first collaborative AI design-agent workspace: motion, prototypes, sites, slides, images, videos |

<a id="task-style"></a>
### Styles

<a id="task-style-library"></a>
#### Style packs / prompt libraries

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | style pack | 34.0k | 🟠 | 🤖🧩 | Toolbox of film styles made in code for Claude Code: 99 styles, each a style prompt + demo film, no video model |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | Agent skill for games, interactive scenes and animations in a pop-up papercraft style |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | style pack | 5.1k | 🟢 | — | 15 motion-design styles, each a film coded by an LLM from one prompt, with prompts and full source |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | Agent plugin/skills: art & animation written as code (loops, illustrations, launch videos), deterministic renders |
| [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | list | 3.3k | 🟢 | 🤖 | Explore 630 animation styles and 15 longer films. Find a look, study a shot and adapt the C++ to a new scene. |
| [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) | skill | 50 | 🟢 | 🤖 | Claude skill: stop-motion claymation films in Blender from one prompt |

<a id="task-render"></a>
### Render & encode

<a id="task-render-html-to-video"></a>
#### HTML → MP4

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | framework | 115.2k | 🟢 | 🤖⌨️🧩 | Open-source AI video editor by HeyGen: write HTML, render MP4; works with Claude Code, Codex or Studio app |
| [html-video](https://github.com/nexu-io/html-video) | framework | 5.1k | 🟢 | 📚 | Programmatic video for coding agents — HTML to video on your laptop. Turn HTML, CSS & data into real MP4s with pluggable render engines, 21 templates, AI soundtrack. Apache-2.0, no per-render fees. An |

<a id="task-render-code-to-video"></a>
#### Code framework render

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Remotion](https://github.com/remotion-dev/remotion) | framework | 82.0k | 🟠¹ | 🤖⌨️📚 | Make videos programmatically with React |

<a id="task-render-encode"></a>
#### Encode / convert

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | Universal audio/video encode, decode, filter and mux toolkit |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | skill | 19.0k | 🟢 | 🤖🔌 | Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No clou |

<a id="task-analysis"></a>
### Analysis

<a id="task-analysis-scene-detect"></a>
#### Scene detection

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Clipy](https://github.com/clipy-recorder/clipy) | app | 6.1k | 🟢 | — | Open-source, AI-native screen recorder designed so coding agents can understand your screen recordings and voice narration; ships a Claude Code watch plugin. |
| [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) 🏠 | CLI | 5.9k | 🟢 | ⌨️📚 | Scene cut / transition detection CLI and Python library |

<a id="task-pipeline"></a>
### End-to-end pipelines

<a id="task-pipeline-short-form"></a>
#### Short-form / talking-head auto pipeline

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | app | 151.1k | 🟢 | — | 利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow. |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) 🏠 | framework | 91.5k | 🟡 | 🤖⌨️ | Agentic video production system: 12 pipelines, 100+ tools, 700+ agent skill/knowledge files |
| [brag](https://github.com/latent-spaces/brag) | skill | 25.0k | 🟢 | 🤖 | You built it. Now brag. Turn the project you just created into a short, shareable launch video with one command. |
| [filming-software (ibelick)](https://github.com/ibelick/skills/tree/HEAD/skills/filming-software) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | Shoot a product film of a website or app: camera moves, hard cuts, frame-by-frame render to MP4. Supports 9:16 / 15–30 s social clips as well as 1080p launch films. Uses photographing-software and device-frames from the same pack; needs a headless Chrome and ffmpeg. |
| [session-reels (ibelick)](https://github.com/ibelick/skills/tree/HEAD/skills/session-reels) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | Turn past coding-agent sessions into a swipeable feed of short reels (one session = one reel) and export any of them as MP4. Needs Node 22.18+ (or 23.6+), Chrome and ffmpeg. Local only — transcripts stay on the machine. |

<a id="task-pipeline-film"></a>
#### Agentic long-form / film production

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | app | 25.8k | 🟢 | 📚 | 短剧、漫剧制作工具 Toonflow：开源 AI 视频创作平台，集成剧本创作、智能分镜、角色与场景资产管理、图像生成和视频生成。融合无限画布、AI Agent 与可视化工作流，支持本地部署、自选模型、跨平台客户端、MCP 与插件扩展。Open-source AI short drama and motion comic creation tool with an infinite canvas,  |
| [waoowaoo](https://github.com/waooAI/waoowaoo) | app | 15.1k | ⚪ | — | 首家工业级全流程 AI 影视生产平台。Industry-first professional AI Agent platform for controllable film & video production. From shorts to live-action with Hollywood-standard workflows. |
| [ViMax](https://github.com/HKUDS/ViMax) | framework | 13.8k | 🟢 | 📚 | "ViMax: Agentic Video Generation (Director, Screenwriter, Producer, and Video Generator All-in-One)" |
| [openfilm](https://github.com/openfilm/openfilm) | skill | 11.9k | 🟢 | 🤖 | The open source AI video agent: turns any coding agent into a video agent, with editors to change anything it makes. |
| [Maestro](https://github.com/Blizaine/Maestro) | app | 1.2k | ⚪ | — | An all-in-one, 100% local AI video, image, and music studio. Director mode plans full music videos and short films from a single prompt. Built on the WanGP pipeline. Install via Pinokio. |
| [ViralForge](https://github.com/fendouai/ViralForge) | app | 611 | 🟢 | — | Agent-native viral video studio: deconstruct scripts, replicate structures, export editable projects and costed variants. |

<a id="task-asset"></a>
### Assets

<a id="task-asset-download"></a>
#### Media download

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) 🏠 | CLI | 219.0k | 🟢 | ⌨️📚 | Feature-rich command-line audio/video downloader |
| [VidBee](https://github.com/nexmoe/VidBee) | app | 11.4k | 🟢 | 🤖 | Download video and audio from 1000+ sites, transcribe locally with speaker labels, and summarize, translate, or chat with your media using your preferred AI provider. |
| [youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills) | skill | 43 | 🟢 | 🤖 | YouTube transcript Agent Skill for Claude Code, Cursor, Codex and OpenClaw: fetch YouTube video transcripts, search videos, browse channels and playlists. |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | list | 4.4k | 🟢 | — | Curated list: 180 open-source video skills/toolkits for coding agents, by type, security-graded |
| [Awesome-Blender-Seedance-Workflow-Usecases](https://github.com/Evolink-AI/Awesome-Blender-Seedance-Workflow-Usecases) | list | 371 | ⚪ | 🔌 | Curated Blender + Seedance workflows for AI filmmaking: previs, camera control, Blender MCP, reference video, and agent-guided use cases. |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|
| Plan / storyboard | [Excalidraw](https://github.com/excalidraw/excalidraw) · [Open Design](https://github.com/nexu-io/open-design) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| Create assets/scenes | [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [Open Design](https://github.com/nexu-io/open-design) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) · [anidoodle](https://github.com/alexgreensh/anidoodle) · [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) |
| AI generate | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) · [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) · [Wan 2.2](https://github.com/Wan-Video/Wan2.2) · [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) · [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) · [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) |
| Animate | [Three.js](https://github.com/mrdoob/three.js) · [Remotion](https://github.com/remotion-dev/remotion) · [anime.js](https://github.com/juliangarnier/anime) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Motion](https://github.com/motiondivision/motion) · [React Three Fiber](https://github.com/pmndrs/react-three-fiber) · [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) · [GSAP](https://github.com/greensock/GSAP) · [Babylon.js](https://github.com/BabylonJS/Babylon.js) · [Motion Canvas](https://github.com/motion-canvas/motion-canvas) · [GSAP skills](https://github.com/greensock/gsap-skills) · [Theatre.js](https://github.com/theatre-js/theatre) · [Remotion Agent Skills](https://github.com/remotion-dev/skills) · [papercraft](https://github.com/xikhar/papercraft) · [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) · [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) · [anidoodle](https://github.com/alexgreensh/anidoodle) · [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) |
| Style / taste pass | [Hallmark](https://github.com/Nutlope/hallmark) · [unslop](https://github.com/heydamir/unslop) · [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| Clean up / enhance | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) · [rembg](https://github.com/danielgatis/rembg) · [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) |
| Sound | [VideoLingo](https://github.com/Huanshere/VideoLingo) · [earshot](https://github.com/Leonxlnx/earshot) · [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) · [Demucs](https://github.com/adefossez/demucs) · [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) |
| Captions | [Whisper](https://github.com/openai/whisper) · [faster-whisper](https://github.com/SYSTRAN/faster-whisper) · [WhisperX](https://github.com/m-bain/whisperX) · [Buzz](https://github.com/chidiwilliams/buzz) · [VideoLingo](https://github.com/Huanshere/VideoLingo) · [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) · [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) |
| Edit / assemble | [HyperFrames](https://github.com/heygen-com/hyperframes) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · [Remotion](https://github.com/remotion-dev/remotion) · [MoviePy](https://github.com/Zulko/moviepy) · [Remotion Agent Skills](https://github.com/remotion-dev/skills) · [AutoCut](https://github.com/mli/autocut) · [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [auto-editor](https://github.com/WyattBlue/auto-editor) · [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) |
| Render / encode | [HyperFrames](https://github.com/heygen-com/hyperframes) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · [Remotion](https://github.com/remotion-dev/remotion) · [FFmpeg](https://github.com/FFmpeg/FFmpeg) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) · [Babylon.js](https://github.com/BabylonJS/Babylon.js) · [Motion Canvas](https://github.com/motion-canvas/motion-canvas) · [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) · [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) · [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) |
| Deliver / publish | [FFmpeg](https://github.com/FFmpeg/FFmpeg) · [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) |

<a id="watch"></a>
## Watch & deprecated

| Tool | Status | Why |
|---|---|---|
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 861 days |
| [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) | 👀 watch | no push for 483 days |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | ⛔ deprecated | superseded by ltx-2 → ltx-2 |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 👀 watch | no push for 874 days |
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) | 👀 watch | no push for 377 days |
| [Theatre.js](https://github.com/theatre-js/theatre) | 👀 watch | no push for 866 days |
| [Wan 2.1](https://github.com/Wan-Video/Wan2.1) | ⛔ deprecated | superseded by wan2-2 → wan2-2 |

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-video-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "plan.storyboard") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `video`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
