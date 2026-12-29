<div align="center">

# 🎬 Awesome 影片與動畫

**依任務找到對的開源影片／動畫工具**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-140-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🌀 [UI 動態與設計 Skill](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [音樂生成](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [聲音／TTS／語音控制](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agent 與基礎設施](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [音訊開發與 DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## 目錄

- [我想要…](#want)
- [工作流程](#workflows)
- [依任務分類](#by-task)
  - [企劃](#task-plan)
  - [剪輯](#task-edit)
  - [字幕](#task-captions)
  - [音訊](#task-audio)
  - [動態圖像](#task-motion)
  - [3D](#task-3d)
  - [AI 生成](#task-gen)
  - [特效與畫質](#task-fx)
  - [設計與質感](#task-design)
  - [風格](#task-style)
  - [算圖與轉檔](#task-render)
  - [影片分析](#task-analysis)
  - [一條龍流程](#task-pipeline)
  - [素材](#task-asset)
  - [其他清單](#task-meta)
- [依製作階段](#by-stage)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **企劃** — [分鏡草圖](#task-plan-storyboard) (2)
- **剪輯** — [跳剪／去停頓](#task-edit-jump-cut) (2) · [裁切與拼接](#task-edit-trim-concat) (11) · [直式重構圖](#task-edit-reframe) (1) · [精華切片](#task-edit-highlight) (3)
- **字幕** — [語音辨識](#task-captions-asr) (21) · [逐字時間軸](#task-captions-word-timing) (2) · [燒錄動態字幕](#task-captions-burn-in) (1) · [字幕翻譯](#task-captions-translate) (4)
- **音訊** — [音效](#task-audio-sfx) (4) · [降噪／人聲增強](#task-audio-denoise) (3) · [響度標準化](#task-audio-loudness) (2) · [人聲／分軌分離](#task-audio-separation) (5)
- **動態圖像** — [程式化影片](#task-motion-code-video) (22) · [網頁動畫函式庫](#task-motion-web-animation) (5) · [關鍵影格編輯器](#task-motion-keyframe-editor) (1) · [向量／Lottie 動畫](#task-motion-vector-lottie) (2) · [手繪 2D 動畫](#task-motion-hand-drawn) (3) · [動態文字](#task-motion-kinetic-type) (1) · [解說／數學動畫](#task-motion-explainer) (3) · [聲音驅動視覺](#task-motion-audio-reactive) (2)
- **3D** — [網頁 3D](#task-3d-web) (3) · [Blender 自動化](#task-3d-blender) (6) · [給 agent 用的無頭 3D／特效引擎](#task-3d-engine) (1)
- **AI 生成** — [文字生影片](#task-gen-text-to-video) (7) · [圖片生影片](#task-gen-image-to-video) (3) · [數位人／對嘴](#task-gen-avatar) (4) · [生成工作流（節點）](#task-gen-workflow) (4)
- **特效與畫質** — [超解析／修復](#task-fx-upscale) (2) · [補幀](#task-fx-interpolate) (1) · [去背](#task-fx-matting) (2) · [換臉／臉部編修](#task-fx-face-swap) (1)
- **設計與質感** — [去 AI 味](#task-design-anti-slop) (2) · [動態設計原則](#task-design-motion-principles) (1) · [AI 設計工作區](#task-design-workspace) (1)
- **風格** — [風格包／提示詞庫](#task-style-library) (6)
- **算圖與轉檔** — [HTML 轉影片](#task-render-html-to-video) (2) · [程式框架算圖](#task-render-code-to-video) (1) · [編碼轉檔](#task-render-encode) (2)
- **影片分析** — [場景偵測](#task-analysis-scene-detect) (2)
- **一條龍流程** — [短影音／口播自動化](#task-pipeline-short-form) (5) · [Agent 化長片／影視製作流程](#task-pipeline-film) (6)
- **素材** — [影音下載](#task-asset-download) (3)
- **其他清單** — [其他精選清單](#task-meta-collection) (2)

<a id="workflows"></a>
## 工作流程

### 口播短影音（Reels／Shorts／TikTok）

從 1–3 分鐘的口播原檔，做到有字幕的 9:16 短影音——維護者自己在用的流程。

1. **取得素材與參考影片** — [yt-dlp](https://github.com/yt-dlp/yt-dlp)
2. **人聲降噪** — [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet), [Demucs](https://github.com/adefossez/demucs)
3. **逐字轉錄與時間軸（繁中可用 Breeze ASR）** — [WhisperX](https://github.com/m-bain/whisperX), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25), [Whisper](https://github.com/openai/whisper)
4. **跳剪停頓與贅字** — [auto-editor](https://github.com/WyattBlue/auto-editor), [AutoCut](https://github.com/mli/autocut)
5. **直式重構圖／挑精華** — [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator), [PySceneDetect](https://github.com/Breakthrough/PySceneDetect)
6. **字幕、字卡、動態（程式化）** — [Remotion](https://github.com/remotion-dev/remotion), [HyperFrames](https://github.com/heygen-com/hyperframes), [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner)
7. **響度標準化到 −14 LUFS 並輸出** — [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize), [FFmpeg](https://github.com/FFmpeg/FFmpeg)
8. **或交給 agent 跑完整流程** — [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

<a id="by-task"></a>
## 依任務分類

<a id="task-plan"></a>
### 企劃

<a id="task-plan-storyboard"></a>
#### 分鏡草圖

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Excalidraw](https://github.com/excalidraw/excalidraw) | 應用程式 | 138.2k | 🟢 | 📚 | 手繪風白板，用來畫分鏡和場景規劃 |
| [rea-video](https://github.com/JuneYaooo/rea-video) | skill | 22.4k | 🟢 | 🤖 | 逐鏡頭逆向分析任何影片（實拍、AI 生成或程式做的）並說明怎麼重製，輸出開放的 VIDEO.md 格式 |

<a id="task-edit"></a>
### 剪輯

<a id="task-edit-jump-cut"></a>
#### 跳剪／去停頓

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | 用文字編輯器剪影片（改逐字稿＝剪片） |
| [auto-editor](https://github.com/WyattBlue/auto-editor) 🏠 | CLI | 6.7k | 🟢 | 🤖⌨️ | 自動剪掉影片中沒聲音的段落（跳剪） |

<a id="task-edit-trim-concat"></a>
#### 裁切與拼接

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 框架 | 115.2k | 🟢 | 🤖⌨️🧩 | HeyGen 開源的 AI 影片編輯框架：寫 HTML、算出 MP4，可搭 Claude Code／Codex 或 Studio App |
| [OpenCut](https://github.com/OpenCut-app/OpenCut) | 應用程式 | 101.2k | 🟢 | — | 開源的 CapCut 替代品 |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | 影音轉檔、剪接、濾鏡的萬用工具 |
| [video-use](https://github.com/browser-use/video-use) | skill | 32.8k | 🟢 | 🤖 | 讓寫程式的 agent 幫你剪影片（browser-use 出品） |
| [Concat](https://github.com/jub0t/Concat) | 應用程式 | 30.3k | 🟡 | 📚 | 開源的 CapCut 替代品，內建 MCP 讓 agent 一起剪 |
| [filmcraft](https://github.com/storytold/filmcraft) | 應用程式 | 20.5k | 🟢 | 📚 | 用純 Rust 從零寫的開源非線性剪輯軟體 |
| [MoviePy](https://github.com/Zulko/moviepy) 🏠 | 函式庫 | 15.4k | 🟢 | 📚 | 用 Python 剪片（剪接、字卡、合成） |
| [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | MCP | 5.0k | 🟢 | 🔌 | DaVinci Resolve Studio 的 MCP server，讓 Claude／Cursor 等 agent 直接操控剪輯時間軸與調色流程 |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 應用程式 | 3.9k | 🟡 | 🔌 | 開源、本機優先的對話式 AI 剪輯器，有專業多軌時間軸、Agent Skills、MCP 與 Remotion 算圖 |
| [agent-plugin](https://github.com/ChatCut-Inc/agent-plugin) | MCP | 1.2k | 🟢 | 🤖🔌 | 給 agent 用的 AI 剪輯器：ChatCut 外掛與 MCP 伺服器，支援 Codex、Claude Code、Cursor、Gemini CLI 等 |
| [Video Editing as Coding (vecode)](https://github.com/nagara214/video-editing-as-coding) | skill | 28 | 🟢 | 🤖🔌⌨️🧩 | 把影片轉成可執行的 3D Blender 場景程式，讓 coding agent 透過程式修改鏡頭、物理、構圖與外觀；提供 skill、MCP 與 CLI |

<a id="task-edit-reframe"></a>
#### 直式重構圖

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) 🏠 | 應用程式 | 6.9k | 🟢 | ⌨️ | 長片轉 9:16 短影音：LLM 挑精華、Whisper 字幕、自動直式裁切 |

<a id="task-edit-highlight"></a>
#### 精華切片

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AutoClip](https://github.com/zhouxiaoka/autoclip) | 應用程式 | 25.4k | 🟢 | 🔌 | 開源本機優先的 OpusClip 替代品（附 MCP server）：把長片與 podcast 自動剪成帶字幕短影音，附封面與發佈文案 |
| [openshorts](https://github.com/mutonby/openshorts) | 應用程式 | 11.0k | 🟢 | 🤖 | 開源 AI 短片產生器：自動找亮點、追蹤人臉，把長片剪成 9:16 短影音 |
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) 🏠 | 應用程式 | 6.9k | 🟢 | ⌨️ | 長片轉 9:16 短影音：LLM 挑精華、Whisper 字幕、自動直式裁切 |

<a id="task-captions"></a>
### 字幕

<a id="task-captions-asr"></a>
#### 語音辨識

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | 模型 | 116.5k | 🟢 | ⌨️📚 | 語音辨識（可輸出逐字時間軸） |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 函式庫 | 56.6k | 🟢 | 📚 | OpenAI Whisper 的 C/C++ 移植版，不需 GPU 也能在本機跑 |
| [Handy](https://github.com/cjpais/Handy) | 應用程式 | 44.1k | 🟢 | — | 免費、開源、可擴充、完全離線的語音轉文字 app |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 🏠 | 函式庫 | 27.9k | 🟢 | 📚 | 以 CTranslate2 重寫的 Whisper，更快、更省記憶體 |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | 語音辨識＋逐字時間軸＋說話者分離 |
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | 應用程式 | 23.7k | 🟢 | — | 離線桌面版語音轉文字與翻譯（Whisper） |
| [FunASR](https://github.com/modelscope/FunASR) | 框架 | 21.5k | 🟢 | 🔌 | 阿里達摩院的開源語音辨識工具包：串流 ASR、VAD、標點、說話者分離 |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | 應用程式 | 16.9k | 🟡 | 🤖 | 以 LLM 做字幕：辨識、斷句、校正、翻譯、燒錄 |
| [FluidVoice](https://github.com/altic-dev/FluidVoice) | 應用程式 | 13.9k | 🟡 | — | macOS 聽寫 app，裝置端語音辨識加自訂 AI 潤飾 |
| [Hex](https://github.com/anomalyco/hex) | 應用程式 | 12.2k | 🟢 | — | 跨平台本機語音輸入工具（按住快捷鍵說話即貼上），介面支援繁體中文 |
| [AutoCut](https://github.com/mli/autocut) 🏠 | CLI | 7.9k | 🟢 | ⌨️ | 用文字編輯器剪影片（改逐字稿＝剪片） |
| [Cicada (知了)](https://github.com/wquguru/cicada) | 應用程式 | 4.9k | 🟢 | — | 知了 Cicada：直接監聽系統音訊，替任何會議或直播提供即時雙語字幕、同步口譯與 AI 會議紀要 |
| [flycut-caption](https://github.com/x007xyz/flycut-caption) | 函式庫 | 1.8k | ⚪ | 📚 | 完整的影片字幕編輯 React 元件，內建 AI 語音辨識與視覺化編輯 |
| [Fun-ASR](https://github.com/QwenAudio/Fun-ASR) | 模型 | 1.6k | 🟢 | 📚 | Fun-ASR 語音辨識模型，原生支援 Hugging Face Transformers，也能用 FunASR、vLLM、llama.cpp 部署 |
| [FireRedASR2S](https://github.com/FireRedTeam/FireRedASR2S) | 模型 | 764 | 🟢 | 📚 | 工業級一體化語音辨識系統：ASR、VAD、語言辨識與標點；支援普通話與 20 多種方言、英文與中英夾雜 |
| [Taiwan Tongues ASR CE](https://github.com/adi-gov-tw/Taiwan-Tongues-ASR-CE) | 模型 | 128 | 🟢 | 📚 | 台灣多元語言開源語音辨識：國語、台語、客語與英語，附訓練／微調流程與離線、即時 API 服務 |
| [BlackBear-ASR (黑熊)](https://github.com/OpenFormosa/blackbear-asr) | 模型 | 45 | 🟢 | ⌨️📚 | OpenFormosa 黑熊 ASR：單一模型同時聽得懂台灣華語與台語的開源串流語音辨識 |
| [ListenMiao](https://github.com/Scorpio-meow/ListenMiao) | 應用程式 | 5 | 🟢 | 🤖🔌⌨️ | 用 Breeze ASR 25／26 在本機把錄音與影片轉成字幕，支援台灣華語、中英夾雜與台語，附講者分離、SRT 匯出、MCP 與 Agent Skill |
| [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) 🏠 | 模型 | 🤗 | 🟢 | 📚 | 聯發科創新基地的語音辨識模型（Whisper large-v2 微調，強化台灣華語與中英夾雜） |
| [asr-crosscheck](https://github.com/romanticamaj/asr-crosscheck) 🏠 | CLI | 0 | 🟢 | ⌨️ | 單次 ASR 搞不定的錄音，用多個模型交叉轉錄，只標出需要人工檢查的片段 |
| [haoji](https://github.com/romanticamaj/haoji) 🏠 | 應用程式 | 0 | 🟢 | — | 好記：免帳號的繁中會議錄音 app（iOS／Android）＋自架 GPU 後端（Breeze ASR、pyannote、Ollama） |

<a id="task-captions-word-timing"></a>
#### 逐字時間軸

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Whisper](https://github.com/openai/whisper) | 模型 | 116.5k | 🟢 | ⌨️📚 | 語音辨識（可輸出逐字時間軸） |
| [WhisperX](https://github.com/m-bain/whisperX) 🏠 | CLI | 27.2k | 🟢 | ⌨️📚 | 語音辨識＋逐字時間軸＋說話者分離 |

<a id="task-captions-burn-in"></a>
#### 燒錄動態字幕

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | 應用程式 | 16.9k | 🟡 | 🤖 | 以 LLM 做字幕：辨識、斷句、校正、翻譯、燒錄 |

<a id="task-captions-translate"></a>
#### 字幕翻譯

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Buzz](https://github.com/chidiwilliams/buzz) 🏠 | 應用程式 | 23.7k | 🟢 | — | 離線桌面版語音轉文字與翻譯（Whisper） |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) 🏠 | 應用程式 | 19.9k | 🟢 | — | 字幕切分、翻譯、對齊甚至配音，一鍵完成 |
| [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) 🏠 | 應用程式 | 16.9k | 🟡 | 🤖 | 以 LLM 做字幕：辨識、斷句、校正、翻譯、燒錄 |
| [OpenCreator](https://github.com/krillinai/OpenCreator) | 應用程式 | 15.2k | 🟢 | 🤖 | 原 KrillinAI：支援 120 多種語言的影片翻譯與配音工具，現為創作者 AI 工作台 |

<a id="task-audio"></a>
### 音訊

<a id="task-audio-sfx"></a>
#### 音效

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | 模型 | 24.1k | 🟢 | 📚 | Meta 的音訊生成研究庫：MusicGen（文字生音樂）、AudioGen（文字生音效） |
| [earshot](https://github.com/Leonxlnx/earshot) | skill | 8.0k | 🟢 | 🤖⌨️📚🧩 | 給 coding agent 的音效生成：用文字描述、程式算出，純 CPU |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | 函式庫 | 3.9k | 🟢 | 📚 | Stability AI 音訊擴散模型的訓練與推論程式 |
| [video-scoring](https://github.com/romanticamaj/video-scoring) 🏠 | skill | 0 | 🟢 | 🤖 | 把剪好的影片轉成 Cubase 成音工程：ASR、鏡頭分析與畫面理解交叉找出音效點，接 Splice 與 Suno，輸出 .dawproject |

<a id="task-audio-denoise"></a>
#### 降噪／人聲增強

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) 🏠 | 模型 | 5.3k | 🟢 | ⌨️📚 | 即時降噪（deep filtering） |
| [Inworld Voice Isolator](https://github.com/inworld-ai/voice-isolator) | 模型 | 744 | 🟢 | 📚 | Apache-2.0 授權的 48kHz 人聲分離模型（64M 離線版／58M 即時版），可從噪音與混音中抽出乾淨人聲 |
| [openaudiofix](https://github.com/romanticamaj/openaudiofix) 🏠 | 應用程式 | 0 | 🟢 | — | 在自己電腦修復受損錄音：重建削波峰值、補斷訊、降噪、只留人聲；未修的樣本位元級不變 |

<a id="task-audio-loudness"></a>
#### 響度標準化

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | 影音轉檔、剪接、濾鏡的萬用工具 |
| [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) 🏠 | CLI | 1.6k | 🟢 | ⌨️📚 | 用 ffmpeg 做響度標準化（EBU R128，例如 −14 LUFS） |

<a id="task-audio-separation"></a>
#### 人聲／分軌分離

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Spleeter](https://github.com/deezer/spleeter) 🏠 | 模型 | 28.6k | 🟢 | ⌨️📚 | Deezer 的分軌函式庫（2／4／5 軌預訓練模型） |
| [Ultimate Vocal Remover (UVR)](https://github.com/Anjok07/ultimatevocalremovergui) 🏠 | 應用程式 | 28.4k | 🟢 | — | 人聲／樂器分離 GUI（MDX-Net、Demucs 等模型） |
| [Demucs](https://github.com/adefossez/demucs) 🏠 | 模型 | 3.8k | 🟢 | ⌨️📚 | 人聲／鼓／貝斯分軌分離 |
| [asteroid](https://github.com/asteroid-team/asteroid) | 函式庫 | 2.6k | 🟢 | 📚 | 給研究者用的 PyTorch 音源分離工具包 |
| [DeFormer](https://github.com/facebookresearch/DeFormer) | 模型 | 1.1k | 🟠 | ⌨️📚 | Meta 的潛在空間音樂分軌模型，一次拆成 12 個樂器軌（鼓、貝斯、人聲、鋼琴、吉他、管樂、鍵盤、弦樂等）；CC BY-NC 4.0，禁止商用 |

<a id="task-motion"></a>
### 動態圖像

<a id="task-motion-code-video"></a>
#### 程式化影片

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 框架 | 115.2k | 🟢 | 🤖⌨️🧩 | HeyGen 開源的 AI 影片編輯框架：寫 HTML、算出 MP4，可搭 Claude Code／Codex 或 Studio App |
| [Open Design](https://github.com/nexu-io/open-design) | 應用程式 | 113.8k | 🟢 | 🤖🧩 | 本機優先、開源的 AI 設計 agent 工作區，可做動態、原型、網站、簡報、圖片、影片 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) 🏠 | 框架 | 91.5k | 🟡 | 🤖⌨️ | Agent 驅動的影片製作系統：12 條製作流程、100+ 工具、700+ skill 與知識檔 |
| [Remotion](https://github.com/remotion-dev/remotion) | 框架 | 82.0k | 🟠¹ | 🤖⌨️📚 | 用 React 寫程式做影片 |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 風格包 | 34.0k | 🟠 | 🤖🧩 | Claude Code 用程式做片的風格工具箱：99 種風格（風格 prompt＋示範片），不用影片模型 |
| [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | skill | 29.5k | 🟢 | 🤖 | Claude Code／Codex 的影片 skill：用 Remotion 做電影感、可編輯的產品宣傳片，附 124 張鏡頭配方卡、對拍與音效設計 |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | 框架 | 21.7k | 🟢 | 📚 | 用 TypeScript 寫解說動畫，附即時編輯器 |
| [openmotion](https://github.com/nexu-io/openmotion) | 應用程式 | 21.2k | 🟢 | 🤖 | 開源的 Claude Motion 與 CapCut 替代品：把參考影片變成套用品牌風格、可編輯的動態圖像，輸出各平台 MP4 |
| [Cinetic](https://github.com/Leonxlnx/cinetic) 🎯 | skill | 14.7k | 🟢 | 🤖🧩 | 給寫程式 agent 的動態設計 skill（v3）：給一份發表片、功能展示、產品更新或解說片的 brief，Cinetic Studio 會協助 agent 寫腳本、做原創動態、配合音樂與音效剪接，並檢查輸出。交付影片和可修改的原始碼，預設 1920×1080、60 fps。另附舊版 Cinetic 2 Remotion kit，給既有專案使用。Studio 工具需要 Python 3.10+ 與 FFmpeg；Remotion kit 需要 Node 22+ 與 ffmpeg 6+。 |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) | skill | 10.5k | ⚪ | 🤖 | Remotion 官方 agent skills |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | skill | 9.3k | 🟢 | 🤖 | 藝術動畫 skill：35 種藝術風格、9 種解說語法，用程式碼讓畫面動起來 |
| [fframes](https://github.com/dmtrKovalenko/fframes) | 框架 | 7.9k | 🟢 | 📚 | 真正快速的程式化影片算圖框架（Rust） |
| [claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | skill | 7.9k | 🟢 | 🤖 | 用 Three.js + Remotion 在本機做 55–70 秒直式動畫故事短片的 Claude skill（2D 角色＋3D 世界、鏡頭與配樂） |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | 風格包 | 5.1k | 🟢 | — | 15 種動態設計風格範例：每支片都由 LLM 從一句 prompt 寫程式產生，附 prompt 與原始碼 |
| [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | skill | 4.2k | 🟢 | 🤖 | 16 個免素材做 Reels 動畫的 Claude Code skills（3D 卡通解說、火柴人、3D 地圖路線、爆炸圖、圖表等） |
| [huashu-motion](https://github.com/alchaincyf/huashu-motion) | skill | 3.9k | 🟢 | 🤖 | 花叔出的產品宣傳片 skill：讓 coding agent 一鍵做商業級發表片，會作曲、支援「指著畫面」修改 |
| [motion-skills](https://github.com/iart-ai/motion-skills) | skill | 3.8k | 🟢 | 🤖🔌 | 56 個開源 skill，教寫程式的 agent 做動態圖像、動畫與影片：動態文字、資料視覺化、解說片、短影音、WebGL |
| [CineCode](https://github.com/sarpstar/cinecode) | skill | 3.7k | 🟢 | 🤖 | 「用程式碼拍片」skill：讓 coding agent 寫腳本、用程式生成每一格畫面並設計聲音，直接輸出 MP4 |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | 用程式碼做插畫與動畫的 agent 外掛／skill（循環動畫、發表影片），每次算圖結果一致 |
| [LumReels](https://github.com/lumtekvn/lumreels) | skill | 1.0k | 🟢 | 🤖⌨️ | 文字轉 1080×1920 直式短片，支援 160+ 風格：讓 AI 現寫 HTML／SVG／WebGL 場景並直接算圖 |
| [ZeroChrome](https://github.com/codejunkie99/zerochrome) | 框架 | 399 | 🟠¹ | ⌨️📚 | 實驗性程式化影片引擎，用 Rattle 從頭改寫 Remotion，不需 Chromium 或 Node.js（原生支援 Linux x86-64；macOS 改用 Skia 引擎） |
| [Opus 5.6 Blender Motion Graphics Skill](https://github.com/Hash-7777/Opus-5.6_blender_motion_graphics_skill) | skill | 87 | 🟢 | 🤖 | 把一句話變成 Blender 3D 動態圖像影片的 agent skill（發表影片、解說、預告、logo 動畫），附聲音複製與原創配樂 |

<a id="task-motion-web-animation"></a>
#### 網頁動畫函式庫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [anime.js](https://github.com/juliangarnier/anime) | 函式庫 | 76.6k | 🟢 | 📚 | 輕量 JavaScript 動畫引擎 |
| [Motion](https://github.com/motiondivision/motion) | 函式庫 | 37.6k | 🟢 | 🤖📚 | React／JS 動畫函式庫（彈簧、版面動畫） |
| [GSAP](https://github.com/greensock/GSAP) | 函式庫 | 33.2k | 🟠 | 📚 | GSAP：JavaScript 動畫函式庫（時間軸、緩動、外掛） |
| [GSAP skills](https://github.com/greensock/gsap-skills) 🏛 | skill | 20.6k | 🟢 | 🤖🧩 | GSAP 官方 agent skills |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | 做立體紙藝（pop-up）風格動畫、互動場景的 agent skill |

<a id="task-motion-keyframe-editor"></a>
#### 關鍵影格編輯器

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Theatre.js](https://github.com/theatre-js/theatre) 👀 | 函式庫 | 13.5k | 🟢 | 📚 | 網頁版動態設計編輯器（瀏覽器內關鍵影格時間軸） |

<a id="task-motion-vector-lottie"></a>
#### 向量／Lottie 動畫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) 👀 | 函式庫 | 33.5k | 🟢 | 📚 | 把 After Effects 動畫（Lottie JSON）直接在網頁、手機上播放 |
| [pixel2motion](https://github.com/nolangz/pixel2motion) | skill | 2.8k | 🟢 | 🤖 | AI Logo 動畫 skill：把點陣 Logo 變成流暢的 SVG 動畫、HTML 示範與 GIF／影片預覽 |

<a id="task-motion-hand-drawn"></a>
#### 手繪 2D 動畫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | 範本 | 3.8k | 🟢 | — | 用 Claude 做手繪卡通的起手包（p5.js + p5.brush、31 種情緒表演） |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | 用程式碼做插畫與動畫的 agent 外掛／skill（循環動畫、發表影片），每次算圖結果一致 |
| [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) | skill | 660 | 🟢 | 🤖🧩 | Claude Code 做影片的 skill 合集：手繪動畫、動態文字短影音 |

<a id="task-motion-kinetic-type"></a>
#### 動態文字

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) | skill | 660 | 🟢 | 🤖🧩 | Claude Code 做影片的 skill 合集：手繪動畫、動態文字短影音 |

<a id="task-motion-explainer"></a>
#### 解說／數學動畫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | 框架 | 21.7k | 🟢 | 📚 | 用 TypeScript 寫解說動畫，附即時編輯器 |
| [stickman-video-director](https://github.com/doorlessai/stickman-video-director) | skill | 15.4k | 🟢 | 🤖 | 把腳本變成火柴人動畫影片的 agent skill，適合無露臉 YouTube 頻道 |
| [explainer-video](https://github.com/doorlessai/explainer-video) | skill | 7.2k | 🟢 | 🤖 | 一句 prompt 產出 1080p 解說影片的 skill，內含 132 個 Three.js／WebGL／Canvas 模板，仿 Vox、Kurzgesagt 等 100+ 頻道風格 |

<a id="task-motion-audio-reactive"></a>
#### 聲音驅動視覺

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [astrofox](https://github.com/astrofox-io/astrofox) | 應用程式 | 2.0k | 🟢 | — | 把音樂變成動態視覺的動態圖像軟體 |
| [modV](https://github.com/vcync/modV) | 應用程式 | 498 | 🟢 | — | 用 JavaScript 打造的模組化聲音視覺化工具 |

<a id="task-3d"></a>
### 3D

<a id="task-3d-web"></a>
#### 網頁 3D

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Three.js](https://github.com/mrdoob/three.js) | 函式庫 | 123.1k | 🟢 | 📚 | JavaScript 3D 函式庫（WebGL／WebGPU） |
| [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | 函式庫 | 34.7k | 🟢 | 📚 | Three.js 的 React 寫法 |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | 框架 | 26.8k | 🟢 | 🤖📚 | 開源網頁遊戲／3D 算圖引擎 |

<a id="task-3d-blender"></a>
#### Blender 自動化

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Blender MCP](https://github.com/ahujasid/mcp-for-blender) | MCP | 42.0k | 🟠 | 🔌🧩 | 讓任何 LLM 透過 MCP 操控 Blender 的社群外掛 |
| [blender-skills](https://github.com/EL4CTEO/blender-skills) | skill | 7.9k | 🟢 | 🤖 | 把 Blender 5.x 專業流程（建模、UV、PBR、烘焙、綁定、動畫、匯出、QA）打包成跨平台 Agent Skills |
| [Physika](https://github.com/voyager-so/physika) | 函式庫 | 732 | 🟠 | 🤖⌨️📚 | 給 AI agent 用的開源物理引擎，先從 Blender 開始：布料、軟體、剛體、破碎、煙、火、液體、粒子與毛髮；可在 Blender 烘焙或用 Python 撰寫 |
| [Opus 5.6 Blender Motion Graphics Skill](https://github.com/Hash-7777/Opus-5.6_blender_motion_graphics_skill) | skill | 87 | 🟢 | 🤖 | 把一句話變成 Blender 3D 動態圖像影片的 agent skill（發表影片、解說、預告、logo 動畫），附聲音複製與原創配樂 |
| [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) | skill | 50 | 🟢 | 🤖 | 一句 prompt 在 Blender 做黏土定格動畫的 Claude skill |
| [Video Editing as Coding (vecode)](https://github.com/nagara214/video-editing-as-coding) | skill | 28 | 🟢 | 🤖🔌⌨️🧩 | 把影片轉成可執行的 3D Blender 場景程式，讓 coding agent 透過程式修改鏡頭、物理、構圖與外觀；提供 skill、MCP 與 CLI |

<a id="task-3d-engine"></a>
#### 給 agent 用的無頭 3D／特效引擎

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [vork](https://github.com/voyager-so/vork) | 框架 | 2.9k | ⚪ | 📚 | 給 agent 用的無頭 3D、特效與動態圖像引擎（Rust、GPU） |

<a id="task-gen"></a>
### AI 生成

<a id="task-gen-text-to-video"></a>
#### 文字生影片

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 應用程式 | 153.5k | 🟡 | 📚 | 節點式的擴散模型 GUI／API，可串接圖片與影片生成 |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) 🏠 | 模型 | 21.1k | 🟢 | ⌨️ | 開源影片生成模型，Wan2.1 的大幅升級版 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 模型 | 13.0k | 🟠¹ | ⌨️ | 騰訊混元影片生成模型 |
| [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) 🏠 | 模型 | 10.8k | 🟢 | ⌨️📚 | LTX-2 影音生成模型的推論與 LoRA 訓練套件（含 LTX-2.5） |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | 應用程式 | 6.7k | 🟢 | — | 本機影片生成桌面 app，可跑 MiniMax H3 模型，最低 8GB VRAM＋16GB RAM 即可執行 |
| [FastVideo](https://github.com/hao-ai-lab/FastVideo) | 框架 | 4.9k | 🟢 | 📚 | 加速影片生成的統一推論與後訓練框架 |
| [SparkDiffusion](https://github.com/AlibabaResearch/SparkDiffusion) | 框架 | 551 | 🟢 | 📚 | 影片生成加速框架（Wan 最高加速 265 倍），另含串流影音生成的 SparkStreamer；社群提供 ComfyUI 節點 |

<a id="task-gen-image-to-video"></a>
#### 圖片生影片

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) 🏠 👀 | 模型 | 27.4k | 🟢 | 📚 | Stability AI 的 SDXL／SVD 參考程式 |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) 🏠 | 模型 | 21.1k | 🟢 | ⌨️ | 開源影片生成模型，Wan2.1 的大幅升級版 |
| [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) 🏠 | 模型 | 10.8k | 🟢 | ⌨️📚 | LTX-2 影音生成模型的推論與 LoRA 訓練套件（含 LTX-2.5） |

<a id="task-gen-avatar"></a>
#### 數位人／對嘴

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) | 應用程式 | 4.2k | 🟡 | — | 開源 WebGL2 Live2D 動畫與本地面捕工作台：用分層素材綁定角色，透過網路攝影機即時驅動 |
| [Ultralight-Digital-Human](https://github.com/anliyuan/Ultralight-Digital-Human) | 模型 | 2.7k | ⚪ | 📚 | 超輕量、可在手機上即時執行的數位人模型 |
| [LiveTalk](https://github.com/GAIR-NLP/LiveTalk) | 模型 | 358 | ⚪ | 📚 | 即時多模態互動影片擴散模型，可生成會即時回應的說話頭像（GAIR-NLP） |
| [OpenHeyGen](https://github.com/imagine-art/OpenHeyGen) | 應用程式 | 33 | 🟢 | — | 開源 HeyGen 替代品與主持人影片工作室：用腳本、主持人照片與聲音，在瀏覽器或透過本地模型外掛做出有字幕的說話影片 |

<a id="task-gen-workflow"></a>
#### 生成工作流（節點）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 應用程式 | 153.5k | 🟡 | 📚 | 節點式的擴散模型 GUI／API，可串接圖片與影片生成 |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) 🏠 | 應用程式 | 4.9k | 🟢 | — | 模組化生圖／生影片介面（ComfyUI 後端） |
| [H3 Motion Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) | 外掛 | 1.6k | 🟡 | — | ComfyUI 節點：串接 MiniMax H3 片段，讓動作與聲音在接縫處真正延續 |
| [Craft Flow](https://github.com/ZSeven-W/craft-flow) | 應用程式 | 483 | 🟢 | 🤖🔌 | 給 Google Antigravity 的 AI 原生創作工作室：用自己的 Google Flow 額度產圖和影片，再在本機編輯圖層、SVG 文字與時間軸 |

<a id="task-fx"></a>
### 特效與畫質

<a id="task-fx-upscale"></a>
#### 超解析／修復

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 👀 | 模型 | 38.4k | 🟢 | ⌨️📚 | 圖片／影片超解析與修復 |
| [video2x](https://github.com/k4yt3x/video2x) | 應用程式 | 23.3k | 🟡 | — | 以機器學習做影片超解析與補幀的框架 |

<a id="task-fx-interpolate"></a>
#### 補幀

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Practical-RIFE](https://github.com/hzwer/Practical-RIFE) | 模型 | 1.1k | 🟢 | 📚 | RIFE 補幀模型的實用版，持續更新，是開源補幀的事實標準 |

<a id="task-fx-matting"></a>
#### 去背

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [rembg](https://github.com/danielgatis/rembg) | CLI | 26.4k | 🟢 | ⌨️📚 | 一鍵去背（指令列、Python 套件、HTTP 服務） |
| [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) 🏠 | 模型 | 4.6k | 🟢 | 📚 | 高解析去背／二元分割模型 |

<a id="task-fx-face-swap"></a>
#### 換臉／臉部編修

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [facefusion](https://github.com/facefusion/facefusion) | 應用程式 | 31.3k | ⚪ | — | 業界常用的臉部編修平台（換臉、臉部強化） |

<a id="task-design"></a>
### 設計與質感

<a id="task-design-anti-slop"></a>
#### 去 AI 味

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Hallmark](https://github.com/Nutlope/hallmark) | skill | 73.3k | 🟢 | 🤖🧩 | 反「AI 味」設計 skill（Claude Code／Cursor／Codex） |
| [unslop](https://github.com/heydamir/unslop) | skill | 34.6k | 🟢 | 🤖🧩 | 把「一看就是 AI 做的」介面重新設計得像人做的 Claude skill |

<a id="task-design-motion-principles"></a>
#### 動態設計原則

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) 🏛 | skill | 5.2k | 🟢 | 🤖 | 給 AI agent 的動態設計原則（時機、緩動、編排、迪士尼動畫原則） |

<a id="task-design-workspace"></a>
#### AI 設計工作區

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Open Design](https://github.com/nexu-io/open-design) | 應用程式 | 113.8k | 🟢 | 🤖🧩 | 本機優先、開源的 AI 設計 agent 工作區，可做動態、原型、網站、簡報、圖片、影片 |

<a id="task-style"></a>
### 風格

<a id="task-style-library"></a>
#### 風格包／提示詞庫

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 風格包 | 34.0k | 🟠 | 🤖🧩 | Claude Code 用程式做片的風格工具箱：99 種風格（風格 prompt＋示範片），不用影片模型 |
| [papercraft](https://github.com/xikhar/papercraft) | skill | 5.4k | 🟢 | 🤖 | 做立體紙藝（pop-up）風格動畫、互動場景的 agent skill |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | 風格包 | 5.1k | 🟢 | — | 15 種動態設計風格範例：每支片都由 LLM 從一句 prompt 寫程式產生，附 prompt 與原始碼 |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | skill | 3.4k | 🟢 | 🤖🧩 | 用程式碼做插畫與動畫的 agent 外掛／skill（循環動畫、發表影片），每次算圖結果一致 |
| [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | 清單 | 3.3k | 🟢 | 🤖 | 630 種動畫風格與 15 部長片的範例庫，可找風格、研究鏡頭再改用 |
| [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) | skill | 50 | 🟢 | 🤖 | 一句 prompt 在 Blender 做黏土定格動畫的 Claude skill |

<a id="task-render"></a>
### 算圖與轉檔

<a id="task-render-html-to-video"></a>
#### HTML 轉影片

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 框架 | 115.2k | 🟢 | 🤖⌨️🧩 | HeyGen 開源的 AI 影片編輯框架：寫 HTML、算出 MP4，可搭 Claude Code／Codex 或 Studio App |
| [html-video](https://github.com/nexu-io/html-video) | 框架 | 5.1k | 🟢 | 📚 | 給寫程式 agent 的程式化影片：在筆電上把 HTML、CSS 與資料算成 MP4，可換算圖引擎，附 21 個範本 |

<a id="task-render-code-to-video"></a>
#### 程式框架算圖

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Remotion](https://github.com/remotion-dev/remotion) | 框架 | 82.0k | 🟠¹ | 🤖⌨️📚 | 用 React 寫程式做影片 |

<a id="task-render-encode"></a>
#### 編碼轉檔

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | CLI | 70.9k | 🟡 | ⌨️📚 | 影音轉檔、剪接、濾鏡的萬用工具 |
| [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | skill | 19.0k | 🟢 | 🤖🔌 | 給寫程式 agent 的本機剪輯器：42 個 FFmpeg 工具，附機器可讀規格與 MCP 伺服器 |

<a id="task-analysis"></a>
### 影片分析

<a id="task-analysis-scene-detect"></a>
#### 場景偵測

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Clipy](https://github.com/clipy-recorder/clipy) | 應用程式 | 6.1k | 🟢 | — | 開源 AI-native 螢幕錄影工具，讓 coding agent 看得懂錄下的畫面與口白，附 Claude Code watch 外掛 |
| [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) 🏠 | CLI | 5.9k | 🟢 | ⌨️📚 | 場景切換偵測（CLI＋Python 套件） |

<a id="task-pipeline"></a>
### 一條龍流程

<a id="task-pipeline-short-form"></a>
#### 短影音／口播自動化

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 應用程式 | 151.1k | 🟢 | — | 輸入主題或關鍵字，用 AI 自動化流程一鍵生成高畫質短影音 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) 🏠 | 框架 | 91.5k | 🟡 | 🤖⌨️ | Agent 驅動的影片製作系統：12 條製作流程、100+ 工具、700+ skill 與知識檔 |
| [brag](https://github.com/latent-spaces/brag) | skill | 25.0k | 🟢 | 🤖 | 一個指令把剛做好的專案變成可分享的發表短片 |
| [filming-software (ibelick)](https://github.com/ibelick/skills/tree/HEAD/skills/filming-software) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 把網站或 App 拍成產品影片：運鏡、硬切，逐格算成 MP4。支援 9:16、15–30 秒短影音，也能出 1080p 發表片。會搭配同一合集的 photographing-software 與 device-frames；需要無頭 Chrome 和 ffmpeg。 |
| [session-reels (ibelick)](https://github.com/ibelick/skills/tree/HEAD/skills/session-reels) 🎯 | skill | 3.9k | 🟢 | 🤖🧩 | 把過去的寫程式 agent 對話變成可滑動的短片牆（一次 session 一支），並可匯出 MP4。需要 Node 22.18+（或 23.6+）、Chrome 和 ffmpeg。全程本機，逐字稿不會上傳。 |

<a id="task-pipeline-film"></a>
#### Agent 化長片／影視製作流程

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | 應用程式 | 25.8k | 🟢 | 📚 | 短劇／漫劇製作平台：劇本、分鏡、角色場景資產、生圖生影片一條龍，可本地部署 |
| [waoowaoo](https://github.com/waooAI/waoowaoo) | 應用程式 | 15.1k | ⚪ | — | 工業級全流程 AI 影視製作平台，用 agent 控制從短片到真人風格的製作流程 |
| [ViMax](https://github.com/HKUDS/ViMax) | 框架 | 13.8k | 🟢 | 📚 | Agent 化影片生成：導演、編劇、製片與影片生成一次包辦 |
| [openfilm](https://github.com/openfilm/openfilm) | skill | 11.9k | 🟢 | 🤖 | 把任何 coding agent 變成影片 agent 的開源框架，附可手動修改的編輯器 |
| [Maestro](https://github.com/Blizaine/Maestro) | 應用程式 | 1.2k | ⚪ | — | 100% 本機的 AI 影片、圖片與音樂工作室；導演模式可從一句提示規劃整支 MV 或短片（基於 WanGP） |
| [ViralForge](https://github.com/fendouai/ViralForge) | 應用程式 | 611 | 🟢 | — | Agent 原生的爆款短影音工作室：拆解腳本、複製結構，輸出可編輯專案與不同成本的版本 |

<a id="task-asset"></a>
### 素材

<a id="task-asset-download"></a>
#### 影音下載

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) 🏠 | CLI | 219.0k | 🟢 | ⌨️📚 | 功能完整的影音下載指令工具 |
| [VidBee](https://github.com/nexmoe/VidBee) | 應用程式 | 11.4k | 🟢 | 🤖 | 從上千個網站下載影音，本機轉錄（含說話者標記）並摘要、翻譯 |
| [youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills) | skill | 43 | 🟢 | 🤖 | 抓 YouTube 逐字稿、搜尋影片、瀏覽頻道的 agent skill |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 清單 | 4.4k | 🟢 | — | 精選清單：180 個讓 coding agent 做影片的開源 skill，依類型分、附安全評級 |
| [Awesome-Blender-Seedance-Workflow-Usecases](https://github.com/Evolink-AI/Awesome-Blender-Seedance-Workflow-Usecases) | 清單 | 371 | ⚪ | 🔌 | Blender + Seedance 的 AI 拍片工作流精選：預視、運鏡控制、Blender MCP、參考影片與 agent 引導用法 |

<a id="by-stage"></a>
## 依製作階段

| 階段 | 工具 |
|---|---|
| 企劃分鏡 | [Excalidraw](https://github.com/excalidraw/excalidraw) · [Open Design](https://github.com/nexu-io/open-design) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| 製作素材／場景 | [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [Open Design](https://github.com/nexu-io/open-design) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) · [anidoodle](https://github.com/alexgreensh/anidoodle) · [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) |
| AI 生成 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) · [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) · [Wan 2.2](https://github.com/Wan-Video/Wan2.2) · [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · [LTX-2 / LTX-2.5](https://github.com/Lightricks/LTX-2) · [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) · [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) |
| 動畫 | [Three.js](https://github.com/mrdoob/three.js) · [Remotion](https://github.com/remotion-dev/remotion) · [anime.js](https://github.com/juliangarnier/anime) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Motion](https://github.com/motiondivision/motion) · [React Three Fiber](https://github.com/pmndrs/react-three-fiber) · [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) · [GSAP](https://github.com/greensock/GSAP) · [Babylon.js](https://github.com/BabylonJS/Babylon.js) · [Motion Canvas](https://github.com/motion-canvas/motion-canvas) · [GSAP skills](https://github.com/greensock/gsap-skills) · [Theatre.js](https://github.com/theatre-js/theatre) · [Remotion Agent Skills](https://github.com/remotion-dev/skills) · [papercraft](https://github.com/xikhar/papercraft) · [motion-design-skill](https://github.com/LottieFiles/motion-design-skill) · [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) · [anidoodle](https://github.com/alexgreensh/anidoodle) · [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) |
| 風格與質感 | [Hallmark](https://github.com/Nutlope/hallmark) · [unslop](https://github.com/heydamir/unslop) · [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| 修復與畫質 | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) · [rembg](https://github.com/danielgatis/rembg) · [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) |
| 聲音 | [VideoLingo](https://github.com/Huanshere/VideoLingo) · [earshot](https://github.com/Leonxlnx/earshot) · [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) · [Demucs](https://github.com/adefossez/demucs) · [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) |
| 字幕 | [Whisper](https://github.com/openai/whisper) · [faster-whisper](https://github.com/SYSTRAN/faster-whisper) · [WhisperX](https://github.com/m-bain/whisperX) · [Buzz](https://github.com/chidiwilliams/buzz) · [VideoLingo](https://github.com/Huanshere/VideoLingo) · [VideoCaptioner 卡卡字幕助手](https://github.com/WEIFENG2333/VideoCaptioner) · [Breeze ASR 25](https://huggingface.co/MediaTek-Research/Breeze-ASR-25) |
| 剪輯組裝 | [HyperFrames](https://github.com/heygen-com/hyperframes) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · [Remotion](https://github.com/remotion-dev/remotion) · [MoviePy](https://github.com/Zulko/moviepy) · [Remotion Agent Skills](https://github.com/remotion-dev/skills) · [AutoCut](https://github.com/mli/autocut) · [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) · [auto-editor](https://github.com/WyattBlue/auto-editor) · [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) |
| 算圖輸出 | [HyperFrames](https://github.com/heygen-com/hyperframes) · [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · [Remotion](https://github.com/remotion-dev/remotion) · [FFmpeg](https://github.com/FFmpeg/FFmpeg) · [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) · [Babylon.js](https://github.com/BabylonJS/Babylon.js) · [Motion Canvas](https://github.com/motion-canvas/motion-canvas) · [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) · [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) · [blender-claymation-skill](https://github.com/angrypenguinpng/blender-claymation-skill) |
| 發布 | [FFmpeg](https://github.com/FFmpeg/FFmpeg) · [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) |

<a id="watch"></a>
## 觀察中與已淘汰

| 工具 | 狀態 | 原因 |
|---|---|---|
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 861 days |
| [Lottie (lottie-web)](https://github.com/airbnb/lottie-web) | 👀 watch | no push for 483 days |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | ⛔ deprecated | superseded by ltx-2 → ltx-2 |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 👀 watch | no push for 874 days |
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) | 👀 watch | no push for 377 days |
| [Theatre.js](https://github.com/theatre-js/theatre) | 👀 watch | no push for 866 days |
| [Wan 2.1](https://github.com/Wan-Video/Wan2.1) | ⛔ deprecated | superseded by wan2-2 → wan2-2 |

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-video-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "plan.storyboard") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `video`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
