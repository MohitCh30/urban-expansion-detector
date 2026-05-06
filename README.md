# Urban Expansion Detector

Fine-tuned Qwen2.5-VL-72B on AMD MI300X for satellite urban expansion detection.

## Live Demo
[HuggingFace Space](https://huggingface.co/spaces/lablab-ai-amd-developer-hackathon/urban-expansion-detector)

## Model
[MohitML10/urban-expansion-detector-72b-v3](https://huggingface.co/MohitML10/urban-expansion-detector-72b-v3)

## Stack
- Base model: Qwen2.5-VL-72B-Instruct
- Fine-tuning: LoRA (r=16) on AMD MI300X via ROCm
- Dataset: NuTonic/sat-bbox-metadata-sft-v1
- Serving: FastAPI + Gradio
- Training data: 8,000 Sentinel-2 satellite tiles

## Files
- `serve.py` — FastAPI inference server (see HuggingFace model repo)
- `app.py` — Gradio Space frontend (see HuggingFace Space)
