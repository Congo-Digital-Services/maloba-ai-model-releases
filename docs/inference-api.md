# Inference API on vLLM

This document defines how the three primary Lingala models are exposed through a vLLM deployment using the OpenAI-compatible API surface.

## Deployment targets

| Use case | Hugging Face repo | vLLM API |
| --- | --- | --- |
| Text generation | `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` | `/v1/chat/completions` |
| Vision-language inference | `Congo-digital-service/qwen-vl-lingala-qlora-vf` | `/v1/chat/completions` |
| Speech transcription | `Congo-digital-service/whisper-small-lingala-qlora-merged` | `/v1/audio/transcriptions` |

## Why these endpoints

According to the official vLLM documentation:

- the OpenAI-compatible server supports Chat Completions for text generation models
- the same Chat Completions API accepts multimodal inputs for supported vision-language models
- ASR models are exposed through the Transcriptions API

That maps directly to Llama, Qwen2-VL, and Whisper in this repository.

## Installation

For text and vision workloads:

```bash
pip install vllm
```

For Whisper transcription:

```bash
pip install "vllm[audio]"
```

## Common runtime settings

Use a reverse proxy or private network boundary in front of vLLM. The vLLM docs explicitly warn that `--api-key` does not secure every endpoint on the server by itself.

Recommended shared settings:

```bash
export VLLM_API_KEY="change-me"
export CUDA_VISIBLE_DEVICES=0
```

If you want vLLM defaults instead of any sampling defaults packaged in a model repository, add:

```bash
--generation-config vllm
```

## 1. Llama text generation

### Start the server

```bash
vllm serve Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2 \
  --host 0.0.0.0 \
  --port 8000 \
  --dtype auto \
  --api-key "$VLLM_API_KEY"
```

### Request example

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $VLLM_API_KEY" \
  -d '{
    "model": "Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2",
    "messages": [
      {"role": "system", "content": "You are a helpful Lingala assistant."},
      {"role": "user", "content": "Lobela ngai na Lingala na mokuse."}
    ],
    "temperature": 0.2
  }'
```

### Python example

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="change-me",
)

resp = client.chat.completions.create(
    model="Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2",
    messages=[
        {"role": "system", "content": "You are a helpful Lingala assistant."},
        {"role": "user", "content": "Lobela ngai na Lingala na mokuse."},
    ],
    temperature=0.2,
)

print(resp.choices[0].message.content)
```

## 2. Qwen-VL multimodal chat

### Start the server

```bash
vllm serve Congo-digital-service/qwen-vl-lingala-qlora-vf \
  --host 0.0.0.0 \
  --port 8001 \
  --dtype auto \
  --api-key "$VLLM_API_KEY" \
  --limit-mm-per-prompt.image 1
```

If you need local file paths in requests, also add:

```bash
--allowed-local-media-path /data/media
```

### Request example with remote image URL

```bash
curl http://localhost:8001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $VLLM_API_KEY" \
  -d '{
    "model": "Congo-digital-service/qwen-vl-lingala-qlora-vf",
    "messages": [
      {
        "role": "user",
        "content": [
          {"type": "text", "text": "Describe this image in Lingala."},
          {
            "type": "image_url",
            "image_url": {
              "url": "https://example.com/sample.jpg"
            }
          }
        ]
      }
    ],
    "temperature": 0.2
  }'
```

### Python example

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8001/v1",
    api_key="change-me",
)

resp = client.chat.completions.create(
    model="Congo-digital-service/qwen-vl-lingala-qlora-vf",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Read the text in this image and answer in Lingala."},
                {
                    "type": "image_url",
                    "image_url": {"url": "https://example.com/document.jpg"},
                },
            ],
        }
    ],
)

print(resp.choices[0].message.content)
```

### Notes

- vLLM requires a chat template for chat serving. Hugging Face-format models usually provide it in `tokenizer_config.json` or `chat_template.json`.
- For remote images, no local media path is required.
- For local images, vLLM requires `--allowed-local-media-path`.

## 3. Whisper transcription

### Start the server

```bash
export VLLM_MAX_AUDIO_CLIP_FILESIZE_MB=25

vllm serve Congo-digital-service/whisper-small-lingala-qlora-merged \
  --host 0.0.0.0 \
  --port 8002 \
  --dtype auto \
  --task transcription \
  --api-key "$VLLM_API_KEY"
```

### Request example

```bash
curl -X POST http://localhost:8002/v1/audio/transcriptions \
  -H "Authorization: Bearer $VLLM_API_KEY" \
  -F "file=@sample.wav" \
  -F "model=Congo-digital-service/whisper-small-lingala-qlora-merged" \
  -F "language=ln" \
  -F "response_format=verbose_json"
```

### Python example

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8002/v1",
    api_key="change-me",
)

with open("sample.wav", "rb") as audio_file:
    resp = client.audio.transcriptions.create(
        model="Congo-digital-service/whisper-small-lingala-qlora-merged",
        file=audio_file,
        language="ln",
        response_format="verbose_json",
    )

print(resp.text)
```

### Notes

- vLLM audio serving requires the `vllm[audio]` extra.
- The vLLM Transcriptions API accepts formats including FLAC, MP3, MP4, MPEG, MPGA, M4A, OGG, WAV, and WEBM.
- The default maximum accepted audio upload size is 25 MB and is controlled by `VLLM_MAX_AUDIO_CLIP_FILESIZE_MB`.

## Operations guidance

### Port layout

- `8000`: Llama text generation
- `8001`: Qwen-VL multimodal inference
- `8002`: Whisper transcription

### Health and client contract

- Standard OpenAI clients can be pointed at `base_url=http://<host>:<port>/v1`
- Keep the `model` field equal to the exact Hugging Face repo ID
- Use separate deployments per model family unless you have a scheduler or gateway layer in front

### Recommended production approach

- Put vLLM behind a reverse proxy
- Terminate TLS at the edge
- Enforce authentication and rate limiting outside vLLM
- Pin model revisions when moving from validation to production rollout

## References

- vLLM OpenAI-compatible server: https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/
- vLLM multimodal inputs: https://docs.vllm.ai/en/stable/features/multimodal_inputs/
- vLLM speech-to-text: https://docs.vllm.ai/en/latest/serving/online_serving/speech_to_text/
- vLLM supported models: https://docs.vllm.ai/en/latest/models/supported_models/
- Llama release: https://huggingface.co/Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2
- Qwen-VL release: https://huggingface.co/Congo-digital-service/qwen-vl-lingala-qlora-vf
- Whisper release: https://huggingface.co/Congo-digital-service/whisper-small-lingala-qlora-merged
