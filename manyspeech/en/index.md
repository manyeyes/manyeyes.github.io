# MANYSPEECH / LOCAL SPEECH TOOLKIT

Keep the voice local.<br/>Turn it into usable text.

> Offline file transcription, live microphone recognition, subtitle export and punctuation restoration — one ONNX pipeline on your machine. No GPU, no cloud account, no audio leaving your device.

[Quick start](/en/cli/getting-started/) | [Choose a model](/en/cli/models/selection-guide/)

## Features

- **Offline file transcription**: VAD segmentation plus ASR, with long-audio chunking and text, JSON, SRT or VTT output.
- **Microphone, live**: Online streaming and 2pass refinement: see text as you speak, then let an offline model polish the result.
- **Models that fit**: Local inference with ONNX Runtime: Whisper, Paraformer, Fun-ASR, Parakeet, Moonshine and Zipformer families.
- **Download once, run offline**: Name a model with --model, download and cache it on first use, then keep every recording on your machine.
- **VAD and punctuation**: FSMN-VAD, Silero-VAD and CT-Transformer punctuation are built in, and can also be called through the vad and punc commands.
- **Cross-platform, zero setup**: Start on Windows or Linux without a GPU or cloud account. C# components are available for .NET applications.
