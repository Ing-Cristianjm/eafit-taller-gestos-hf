# Reentrena un modelo para reconocer gestos

Cuaderno y datos del taller de cierre de EstudIA (IA Técnico Intermedio): transfer learning con un modelo de visión de Hugging Face (ConvNeXt-tiny), comparación con CLIP zero-shot, ajuste fino y demo con la cámara en Gradio.

- [Guía web del taller](https://claude.ai/artifact/1KbQAnz8cXc93dYXrk6zYQ)
- [Abrir el cuaderno en Google Colab](https://colab.research.google.com/github/Ing-Cristianjm/eafit-taller-gestos-hf/blob/main/Taller_Gestos_estudiante.ipynb)
- [Descargar el cuaderno (.ipynb)](https://github.com/Ing-Cristianjm/eafit-taller-gestos-hf/releases/latest/download/Taller_Gestos_estudiante.ipynb)
- [Descargar el PDF](https://github.com/Ing-Cristianjm/eafit-taller-gestos-hf/releases/latest/download/Taller_Gestos_estudiante.pdf)
- [Descargar las fotos (gestos.zip, 22 MB)](https://github.com/Ing-Cristianjm/eafit-taller-gestos-hf/releases/latest/download/gestos.zip)

## Datos

`gestos.zip` tiene 2 380 recortes de 224 x 224 píxeles de manos, tomados de [HaGRID](https://github.com/hukenovs/hagrid) (Kapitanov et al., 2022) a partir de la muestra pública `cj-mills/hagrid-sample-30k-384p`.

- 7 clases: ok, palma, paz, pulgar_abajo, pulgar_arriba, sin_gesto y uno.
- train: 240 por clase; validation: 40; test: 60.
- Partición por persona: ninguna persona aparece en dos particiones.
- Licencia de las fotos: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), la misma de HaGRID.
