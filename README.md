# Lingala AI Model Releases

This repository tracks published Lingala model artifacts from `Congo-digital-service`, their release metadata, and the deployment contract used to expose the main models through a vLLM-based inference API.

## Scope

The repository covers three model families:

- `Llama 3.1 8B Instruct` for Lingala text generation
- `Qwen2-VL` for Lingala vision-language inference
- `Whisper Small` for Lingala speech transcription

It also records both merged checkpoints and adapter-only variants where they are publicly released on Hugging Face.

## Primary deployment targets

The recommended vLLM serving targets in this repository are:

| Family | Recommended model | Inference endpoint | Purpose |
| --- | --- | --- | --- |
| Llama | `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` | `/v1/chat/completions` | Lingala text generation and instruction following |
| Qwen-VL | `Congo-digital-service/qwen-vl-lingala-qlora-vf` | `/v1/chat/completions` | OCR, image understanding, and multimodal chat |
| Whisper | `Congo-digital-service/whisper-small-lingala-qlora-merged` | `/v1/audio/transcriptions` | Lingala speech-to-text |

These three targets are the simplest to operate on vLLM because they are merged checkpoints and do not require a separate LoRA attachment workflow at serving time.

## Repository layout

```text
.
├── README.md
├── MODEL_MANIFEST.md
├── checksums/
│   ├── llama.sha256
│   ├── qwen-vl.sha256
│   └── whisper.sha256
└── docs/
    └── inference-api.md
```

## Files

- `MODEL_MANIFEST.md`: release inventory, deployment role, source repo, and model-level metadata
- `checksums/*.sha256`: SHA-256 checksums for published large artifacts pulled from Hugging Face LFS metadata
- `docs/inference-api.md`: vLLM deployment and request examples for the three primary served models

## Hugging Face release inventory

### Llama

- `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2`
- `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-vf`
- `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-adapters`

### Qwen-VL

- `Congo-digital-service/qwen-vl-lingala-qlora-vf`
- `Congo-digital-service/qwen-vl-lingala-qlora`
- `Congo-digital-service/qwen-vl-lingala-qlora-adaptaters-vf`

### Whisper

- `Congo-digital-service/whisper-small-lingala-qlora-merged`
- `Congo-digital-service/whisper-small-lingala-qlora-adapters`

## Source references

- Hugging Face model pages under `https://huggingface.co/Congo-digital-service/*`
- vLLM OpenAI-compatible server docs: `https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/`
- vLLM multimodal inputs docs: `https://docs.vllm.ai/en/stable/features/multimodal_inputs/`
- vLLM speech-to-text docs: `https://docs.vllm.ai/en/latest/serving/online_serving/speech_to_text/`
- vLLM supported models docs: `https://docs.vllm.ai/en/latest/models/supported_models/`
# maloba-ai-model-releases
