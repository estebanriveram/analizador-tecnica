# Analizador de técnica

Página para revisar la técnica de **curl de bíceps** y **sentadilla** con un video grabado de lado. Cuenta repeticiones, mide ángulos, rango y ritmo, y da una nota por repetición con correcciones en español.

La detección de postura usa [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) y corre en tu navegador: el video no se sube a ningún servidor.

- `index.html`: la página y el análisis.
- `mediapipe/`: el detector (paquete `@mediapipe/tasks-vision` 1.4.0 y los modelos `pose_landmarker_lite` y `pose_landmarker_full`), con su licencia Apache 2.0 en `mediapipe/LICENSE`.

Es una guía de entrenamiento, no un diagnóstico.
