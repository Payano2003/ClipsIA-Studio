# Licencias de terceros

ClipsIA Studio usa estos componentes. Cada uno conserva su autor y su licencia; el texto de la LGPL 3 está en [LGPL-3.0.txt](LGPL-3.0.txt) y todos los textos completos están donde está instalado el programa, en «_internal\legal\licencias».

- **Qt 6 y PySide6** · LGPL 3 · The Qt Company · código en https://download.qt.io
- **FFmpeg** (compilación LGPL, sin componentes GPL) · LGPL 3 · versión n9.1-68-g08fe207199 · código en https://github.com/FFmpeg/FFmpeg/commit/08fe207199 y https://github.com/BtbN/FFmpeg-Builds
- **faster-whisper** · MIT · SYSTRAN
- **CTranslate2** · MIT · OpenNMT
- **Modelos Whisper** · MIT · OpenAI (se bajan aparte)
- **ONNX Runtime** · MIT · Microsoft
- **Silero VAD** · MIT · Silero Team
- **NumPy** · BSD de 3 cláusulas
- **Pillow** · MIT-CMU
- **Pydantic** · MIT
- **Tokenizers, huggingface_hub y hf-xet** · Apache 2.0 · Hugging Face
- **cryptography** · Apache 2.0 o BSD
- **Python** · licencia PSF
- **Librerías CUDA de NVIDIA** · licencia de NVIDIA (opcionales, se bajan aparte)

Puedes reemplazar las bibliotecas LGPL (Qt, PySide6 y FFmpeg) por tus propias versiones compatibles: están como archivos separados en la carpeta del programa. Los términos de uso no te impiden modificarlas ni hacer la ingeniería inversa necesaria para probar esos cambios.
