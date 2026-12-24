# Awesome AI Video Ads

**64 open-source repos to make a video ad with AI. 3 that check whether it will sell.**

The repos below that make video have **1,673,963 GitHub stars** between them. The ones that check a video ad before you spend money on it have **127**.

Making a video ad is close to free now. Knowing which one will sell is not. This list maps the open-source stack for both, grouped by the job each tool does in an ad pipeline.

Stars and licenses: GitHub API, 24 Dec 2026, refreshed with `build.py`. Code licenses only: model weights often have their own license, so check it before you run an ad made with them.

## Contents

- [Agents that edit and assemble the video](#agents-that-edit-and-assemble-the-video) — 8 repos, 363.8K stars
- [Short-video and UGC factories](#short-video-and-ugc-factories) — 9 repos, 199.6K stars
- [Open video models](#open-video-models) — 12 repos, 294.2K stars
- [Voice: text-to-speech and cloning](#voice-text-to-speech-and-cloning) — 12 repos, 341.6K stars
- [Faces, avatars and lip-sync](#faces-avatars-and-lip-sync) — 8 repos, 91.1K stars
- [Translate and dub](#translate-and-dub) — 8 repos, 74.2K stars
- [Transcribe, cut and caption](#transcribe-cut-and-caption) — 7 repos, 309.4K stars
- [Check whether the ad will sell](#check-whether-the-ad-will-sell) — 3 repos, 127 stars
- [On Hugging Face](#on-hugging-face)

## Agents that edit and assemble the video

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 112.9K | HeyGen's HTML-to-video renderer built for agents | Apache-2.0 |
| [calesthio/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 90.7K | Agentic video production: script to finished cut with a coding agent | AGPL-3.0 |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | 81.2K | Make videos in React code; the base layer of many AI video agents. Own license: larger companies need a paid one | Not detected, see repo |
| [browser-use/video-use](https://github.com/browser-use/video-use) | 32.7K | Edit real footage with a coding agent | MIT |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 28.7K | Claude Code / Codex skill for product videos on Remotion | Apache-2.0 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 10.1K | Official Remotion skills for Claude Code and other agents | Not detected, see repo |
| [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) | 3.8K | Edit Reels and Shorts with Claude Code or Codex | Not detected, see repo |
| [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3.8K | Chat-driven video editor with a multi-track timeline | AGPL-3.0 |

## Short-video and UGC factories

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 150.5K | Topic or keyword in, finished short video out | MIT |
| [FujiwaraChoki/MoneyPrinter](https://github.com/FujiwaraChoki/MoneyPrinter) | 14.3K | The original automated YouTube Shorts maker | MIT |
| [mutonby/openshorts](https://github.com/mutonby/openshorts) | 10.8K | Long video in, 9:16 clips with face tracking out | MIT |
| [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) | 8.3K | Framework for automated Shorts and TikTok channels | MIT |
| [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | 6.9K | Long YouTube video to vertical clips | MIT |
| [YILS-LIN/short-video-factory](https://github.com/YILS-LIN/short-video-factory) | 6.5K | Batch product-marketing shorts, desktop app | AGPL-3.0 |
| [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) | 1.7K | One product photo to a selling short video | AGPL-3.0 |
| [Anil-matcha/Open-AI-UGC](https://github.com/Anil-matcha/Open-AI-UGC) | 517 | AI UGC-style videos with avatars | MIT |
| [AL-Global-Org/martllm](https://github.com/AL-Global-Org/martllm) | 1 | One product photo or prompt in, product images and 5-second product clips out, with a price quote before each call | MIT |

## Open video models

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 152.7K | The node editor most people run open video models in | GPL-3.0 |
| [hpcaitech/Open-Sora](https://github.com/hpcaitech/Open-Sora) | 30K | Open text- and image-to-video model | Apache-2.0 |
| [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | 20.7K | Alibaba's open video model family | Apache-2.0 |
| [lllyasviel/FramePack](https://github.com/lllyasviel/FramePack) | 17.6K | Long image-to-video on consumer GPUs | Apache-2.0 |
| [zai-org/CogVideo](https://github.com/zai-org/CogVideo) | 13.4K | CogVideoX text- and image-to-video | Apache-2.0 |
| [Tencent-Hunyuan/HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 13K | Tencent's open video model | Not detected, see repo |
| [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) | 12.9K | MiniMax's open video model (the Hailuo team) | Not detected, see repo |
| [Lightricks/LTX-2](https://github.com/Lightricks/LTX-2) | 10.8K | Audio + video in one model, with a LoRA trainer | Apache-2.0 |
| [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) | 10K | Meituan's long-video model | MIT |
| [SkyworkAI/SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2) | 7.9K | Long-form film generation | Not detected, see repo |
| [Tencent-Hunyuan/HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) | 4.6K | Lighter HunyuanVideo for smaller GPUs | Not detected, see repo |
| [NVlabs/GENMO](https://github.com/NVlabs/GENMO) | 552 | Genmo's open video model | Not detected, see repo |

## Voice: text-to-speech and cloning

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice) | 57.9K | Microsoft's open voice model, long multi-speaker audio | MIT |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | 44.6K | Multilingual TTS with voice design | Apache-2.0 |
| [2noise/ChatTTS](https://github.com/2noise/ChatTTS) | 40.1K | Conversational text-to-speech | AGPL-3.0 |
| [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice) | 38.5K | Instant voice cloning across languages | MIT |
| [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) | 34.3K | Multilingual TTS and cloning | Not detected, see repo |
| [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) | 29.2K | TTS with emotion control | MIT |
| [index-tts/index-tts](https://github.com/index-tts/index-tts) | 25.6K | Zero-shot TTS with duration control (handy for dubbing) | Not detected, see repo |
| [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | 24.9K | Multilingual voice generation from the Qwen team | Apache-2.0 |
| [nari-labs/dia](https://github.com/nari-labs/dia) | 19.4K | Two-speaker dialogue in one pass | Apache-2.0 |
| [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) | 15.8K | Fast zero-shot voice cloning | MIT |
| [hexgrad/kokoro](https://github.com/hexgrad/kokoro) | 11K | Tiny 82M TTS that runs anywhere | Apache-2.0 |
| [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | 318 | Clone a voice from about a minute of audio | MIT |

## Faces, avatars and lip-sync

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 19.9K | Animate a portrait from a driving video | Not detected, see repo |
| [duixcom/Duix-Avatar](https://github.com/duixcom/Duix-Avatar) | 16.9K | Offline avatar (digital human) video toolkit | Not detected, see repo |
| [OpenTalker/SadTalker](https://github.com/OpenTalker/SadTalker) | 14.3K | Talking head from one photo and audio | Not detected, see repo |
| [Rudrabha/Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | 13.3K | The classic lip-sync model | Not detected, see repo |
| [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | 8.6K | Unlimited-length talking video, image or video in | Apache-2.0 |
| [TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk) | 7.3K | Real-time lip-sync | MIT |
| [bytedance/LatentSync](https://github.com/bytedance/LatentSync) | 6.4K | ByteDance's diffusion lip-sync | Apache-2.0 |
| [antgroup/echomimic](https://github.com/antgroup/echomimic) | 4.3K | Audio-driven portrait animation | Apache-2.0 |

## Translate and dub

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [jianchang512/pyvideotrans](https://github.com/jianchang512/pyvideotrans) | 20.2K | Translate a video, add dubbing and subtitles | GPL-3.0 |
| [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo) | 19.8K | Subtitle cutting, translation, alignment and dubbing | Apache-2.0 |
| [krillinai/OpenCreator](https://github.com/krillinai/OpenCreator) | 15.2K | Video translation and dubbing (formerly KrillinAI) | Apache-2.0 |
| [buxuku/SmartSub](https://github.com/buxuku/SmartSub) | 6.4K | Desktop app: subtitles, translation, cloned-voice dubbing | MIT |
| [liuzhao1225/YouDub-webui](https://github.com/liuzhao1225/YouDub-Desktop) | 6K | Localize and dub videos end to end | Apache-2.0 |
| [Kedreamix/Linly-Dubbing](https://github.com/Kedreamix/Linly-Dubbing) | 3.4K | Multilingual AI dubbing | Apache-2.0 |
| [ThioJoe/Auto-Synced-Translated-Dubs](https://github.com/ThioJoe/Auto-Synced-Translated-Dubs) | 1.8K | Dubs synced to the original subtitle timing | AGPL-3.0 |
| [R3gm/SoniTranslate](https://github.com/R3gm/SoniTranslate) | 1.4K | Synchronized video translation | Apache-2.0 |

## Transcribe, cut and caption

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [openai/whisper](https://github.com/openai/whisper) | 115.4K | Speech recognition behind most auto-captions | MIT |
| [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | 70.3K | The engine under nearly every video pipeline | Not detected, see repo |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 56.4K | Whisper on a laptop CPU | MIT |
| [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 27.8K | Whisper, several times faster | MIT |
| [m-bain/whisperX](https://github.com/m-bain/whisperX) | 27.1K | Word-level timestamps for captions | BSD-2-Clause |
| [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | 6.6K | Cut silences and dead air automatically | Unlicense |
| [Breakthrough/PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | 5.9K | Find every cut and scene change | BSD-3-Clause |

## Check whether the ad will sell

| Repo | Stars | What it does for an ad | Code license |
|---|---:|---|---|
| [google-marketing-solutions/abcds-detector](https://github.com/google-marketing-solutions/abcds-detector) | 79 | Scores a video against YouTube's ABCD framework with Gemini (from Google Marketing Solutions; not an official Google product) | Apache-2.0 |
| [creatify-ai/ad-creative-evaluator](https://github.com/creatify-ai/ad-creative-evaluator) | 35 | Claude skill: three AI personas score an ad on 8 dimensions | MIT |
| [AdReadyAI/adready-ai](https://github.com/AdReadyAI/adready-ai) | 13 | Pre-launch ad scorecard; per its README, scoring isn't implemented yet | MIT |

Know another open-source tool that checks a video ad before launch? Open a pull request.

Want a check right now: [Quelta](https://quelta.ai/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-ai-video-ads) reviews a vertical video ad for a platform, country and audience age, scores it 0–100 and timecodes every mistake. Free, 5 reviews a day, no sign-up.

## On Hugging Face

| Model | Likes | Downloads, last 30 days |
|---|---:|---:|
| [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | 7.6K | 13.7M |
| [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) | 7.6K | 6.9M |
| [ResembleAI/chatterbox](https://huggingface.co/ResembleAI/chatterbox) | 2K | 4.4M |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | 17K | 3.6M |
| [microsoft/VibeVoice-1.5B](https://huggingface.co/microsoft/VibeVoice-1.5B) | 2.5K | 49.1K |
| [IndexTeam/IndexTTS-2](https://huggingface.co/IndexTeam/IndexTTS-2) | 789 | 25.9K |
| [Wan-AI/Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) | 1K | 10.1K |
| [tencent/HunyuanVideo-1.5](https://huggingface.co/tencent/HunyuanVideo-1.5) | 690 | 2.1K |

## Contributing

Pull requests welcome. Add the repo to the right section with one line on what it does for an ad. Repos that only do face swaps of real people are left out on purpose.

Maintained by [Quelta](https://quelta.ai/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-ai-video-ads).
