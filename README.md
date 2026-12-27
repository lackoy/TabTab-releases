<p align="center">
  <img src="icon.png" alt="TabTab icon" width="72" height="72" />
</p>

<h1 align="center">TabTab Model Releases</h1>

Public model weight hosting and Privacy Policy for the **TabTab** browser extension (user-driven real-time web accessibility assistant).

- **Privacy Policy**: [PRIVACY_POLICY.md](./PRIVACY_POLICY.md)
- **Contact**: `lackoy09@gmail.com`

## License & Usage Restriction

- **Proprietary Weights Notice**: The fine-tuned `TabTab-Nano` weights and manifest files hosted in this repository are provided **exclusively for use within the official TabTab browser extension**. Unauthorized redistribution, repackaging, or commercial exploitation outside the official TabTab extension is strictly prohibited without prior written permission from the author (`lackoy09@gmail.com`).
- **사용 제한 안내**: 이 저장소에서 배포되는 `TabTab-Nano` 파인튜닝 가중치 및 매니페스트 파일은 **공식 TabTab 확장 프로그램 전용**입니다. 작성자의 사전 서면 동의 없는 무단 재배포, 재패키징 및 상업적 도용을 금지합니다.

## TabTab-Nano (`v0.1.0-nano`, version `91cfee60101d`)

`TabTab-Nano` is a fine-tuned, 4-bit quantized (`q4f16` ONNX, ~199MB) derivative model based on **Google Gemma 3 270M**, specialized for web unnamed UI button intent classification inside browser Offscreen WebGPU.

### Gemma Terms of Use & Modification Notice

Gemma is provided under and subject to the **Gemma Terms of Use** found at [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms).

- **Modifications**: Fine-tuned via LoRA SFT on web accessibility button context data, merged (`merge_and_unload()`), and quantized to `q4f16` ONNX format for on-device WebGPU inference.
- **Prohibited Use**: Use of this model is subject to the Gemma Prohibited Use Policy ([ai.google.dev/gemma/prohibited_use_policy](https://ai.google.dev/gemma/prohibited_use_policy)).
