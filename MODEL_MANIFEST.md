# Model Manifest

This manifest records the publicly released Lingala model artifacts referenced by this repository and identifies which ones are intended to be deployed behind the vLLM inference API.

## Serving policy

- Primary production targets are merged checkpoints.
- Adapter repositories are retained for reproducibility, fine-tuning lineage, and alternative deployment workflows.
- `Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` is the current preferred Llama serving target.
- `Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-vf` is preserved as an older merged release.

## Primary vLLM targets

| Model family | Hugging Face repo | Deployment role | vLLM task | API endpoint | Main artifact | Checksum file |
| --- | --- | --- | --- | --- | --- | --- |
| Llama | `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` | Recommended production target | Text generation | `/v1/chat/completions` | `model.safetensors` | `checksums/llama.sha256` |
| Qwen-VL | `Congo-digital-service/qwen-vl-lingala-qlora-vf` | Recommended production target | Multimodal generation | `/v1/chat/completions` | `model.safetensors` | `checksums/qwen-vl.sha256` |
| Whisper | `Congo-digital-service/whisper-small-lingala-qlora-merged` | Recommended production target | Speech transcription | `/v1/audio/transcriptions` | `model.safetensors` | `checksums/whisper.sha256` |

## Release inventory

| Repo | Family | Variant | Base model | Architecture | Modality | Main artifact | Hugging Face commit | Last modified (UTC) | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` | Llama | Merged | `meta-llama/Llama-3.1-8B-Instruct` | `LlamaForCausalLM` | Text | `model.safetensors` | `55fd9104167537a6db6d637a812aab72b0a75882` | `2026-08-13T19:02:06Z` | Current recommended |
| `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-vf` | Llama | Merged | `meta-llama/Llama-3.1-8B-Instruct` | `LlamaForCausalLM` | Text | `model.safetensors` | `0fb5e4c5aaf8a065dc35cccd97c6e8713127a69a` | `2026-08-11T10:19:14Z` | Legacy merged release |
| `Congo-digital-service/Llama-3.1-8B-Instruct-Lingala-QLoRA-adapters` | Llama | Adapters | `meta-llama/Llama-3.1-8B-Instruct` | `LlamaForCausalLM` | Text | `adapter_model.safetensors` | `21a7f7eaf04434d06d24120b047aaa73dc98ee0b` | `2026-08-10T15:13:23Z` | Adapter distribution |
| `Congo-digital-service/qwen-vl-lingala-qlora-vf` | Qwen-VL | Merged | `Qwen/Qwen2-VL-2B-Instruct` | `Qwen2VLForConditionalGeneration` | Text + image + video | `model.safetensors` | `5d96232480e33d5075fe222ec7c264a07d44d871` | `2026-08-13T18:50:29Z` | Current recommended |
| `Congo-digital-service/qwen-vl-lingala-qlora` | Qwen-VL | Adapters | `Qwen/Qwen2-VL-2B-Instruct` | `Qwen2VLForConditionalGeneration` | Text + image + video | `adapter_model.safetensors` | `20e7906be0f49d814a30d4420f2b7cd5ede5b555` | `2026-08-11T22:57:38Z` | Adapter distribution |
| `Congo-digital-service/qwen-vl-lingala-qlora-adaptaters-vf` | Qwen-VL | Adapters | `Qwen/Qwen2-VL-2B-Instruct` | `Qwen2VLForConditionalGeneration` | Text + image + video | `adapter_model.safetensors` | `e2825e0a1ef07231d6f5f865e8518d700cdf2726` | `2026-08-13T09:22:47Z` | Adapter distribution |
| `Congo-digital-service/whisper-small-lingala-qlora-merged` | Whisper | Merged | `openai/whisper-small` | `WhisperForConditionalGeneration` | Audio to text | `model.safetensors` | `252e9fd85d2045c989584c64f4f2904b85133e02` | `2026-08-02T13:02:43Z` | Current recommended |
| `Congo-digital-service/whisper-small-lingala-qlora-adapters` | Whisper | Adapters | `openai/whisper-small` | `WhisperForConditionalGeneration` | Audio to text | `adapter_model.safetensors` | `7359eef689b78bb64453dd93c878ecb2bf3b6956` | `2026-08-02T13:17:16Z` | Adapter distribution |

## Checksums

Checksums are stored separately to keep this manifest readable:

- [checksums/llama.sha256](/home/clodlin/maloba-ai-model-releases/checksums/llama.sha256)
- [checksums/qwen-vl.sha256](/home/clodlin/maloba-ai-model-releases/checksums/qwen-vl.sha256)
- [checksums/whisper.sha256](/home/clodlin/maloba-ai-model-releases/checksums/whisper.sha256)

## API mapping

| Repo | Runtime | API shape | Notes |
| --- | --- | --- | --- |
| `Llama-3.1-8B-Instruct-Lingala-QLoRA-merged-v2` | vLLM | OpenAI-compatible chat | Best default for Lingala text assistants |
| `qwen-vl-lingala-qlora-vf` | vLLM | OpenAI-compatible multimodal chat | Use image URL or allowed local media path |
| `whisper-small-lingala-qlora-merged` | vLLM | OpenAI-compatible audio transcription | Requires `vllm[audio]` and `--task transcription` |
