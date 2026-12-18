# SD WebUI Multi-Launcher (Colab)

Repositorio basado en [gutris1/segsmaker](https://github.com/gutris1/segsmaker) para ejecutar múltiples WebUIs de Stable Diffusion en Google Colab con tus modelos, embeddings, LoRAs y VAEs ya precargados.

## Características
- **Selector de WebUI**: A1111, ReForge (`Panchovix`), Forge, Forge Classic y Forge Neo (`Haoming02`).
- **Civitai API Key**: descarga automática con soporte para `civitai.com` y `civitai.red`.
- **Zrok Tunnel**: exposición pública del puerto `7860` (con respaldo `--share` de Gradio).
- **Recursos precargados**:
  - 1 Checkpoint
  - 6 LoRAs
  - 2 VAEs
  - 18 Embeddings únicos
- **Extensiones**: ReActor, TagComplete, ADetailer y Images Browser.
- **Latent Modifier**: integrado nativamente en ReForge (`Classic UNet Tweaks`) y Forge/Neo.

## Uso en Google Colab
Sube este repositorio a GitHub y abre `colab/SD_WebUI_Multi.ipynb` usando:
https://colab.research.google.com/github/JonathanMartinezB/SDSS/blob/main/colab/SD_WebUI_Multi.ipynb
