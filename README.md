# TabTab Model Releases

Public model weight hosting and Privacy Policy for the **TabTab** browser extension (user-driven real-time web accessibility assistant).

- **Privacy Policy**: [PRIVACY_POLICY.md](./PRIVACY_POLICY.md)
- **Contact**: `lackoy09@gmail.com`

## TabTab-Nano (`v0.1.0-nano`, version `91cfee60101d`)

`TabTab-Nano` is a fine-tuned, 4-bit quantized (`q4f16` ONNX, ~199MB) derivative model based on **Google Gemma 3 270M**, specialized for Korean/web unnamed UI button intent classification inside browser Offscreen WebGPU.

### Gemma Terms of Use & Modification Notice

Gemma is provided under and subject to the **Gemma Terms of Use** found at [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms).

- **Modifications**: Fine-tuned via LoRA SFT on web accessibility button context data, merged (`merge_and_unload()`), and quantized to `q4f16` ONNX format for on-device WebGPU inference.
- **Prohibited Use**: Use of this model is subject to the Gemma Prohibited Use Policy ([ai.google.dev/gemma/prohibited_use_policy](https://ai.google.dev/gemma/prohibited_use_policy)).
