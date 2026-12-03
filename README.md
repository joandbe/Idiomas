# Idiomas

# El Sonido de los Idiomas

Una aplicación web interactiva y ligera diseñada para entrenar el oído y poner a prueba la capacidad de reconocimiento de diferentes lenguas mediante muestras de audio en tiempo real.

## Demo

[![El Sonido de los Idiomas en uso: modo entrenamiento y modo desafío](demo/demo.gif)](demo/demo.mp4)

[Ver el video completo (MP4)](demo/demo.mp4)

---

## Tecnologías Utilizadas

- **HTML5 & CSS3:** Interfaz moderna, accesible y totalmente responsiva (Mobile-First) con soporte nativo de SVG Data-URIs.
- **JavaScript (ES6+):** Lógica del juego, manejo de temporizadores dinámicos e interacción con la API nativa de Audio (`HTMLAudioElement`).
- **GitHub Pages:** Despliegue estático de alta velocidad.

---

## ¿Cómo Funciona la Web?

La aplicación cuenta con dos modos de interacción principales:

1. **Modo Entrenamiento:** Permite explorar libremente el panel de idiomas. Al hacer clic en la tarjeta de cualquier país/región, se reproduce su correspondiente muestra de audio local en formato `.wav`.
2. **Modo Desafío:** 
   - El sistema selecciona aleatoriamente un idioma y reproduce su audio sin revelar el origen.
   - Se activa un **temporizador dinámico de 10 segundos** visualizado mediante una barra de progreso.
   - El usuario debe seleccionar la bandera correspondiente antes de que el tiempo se agote.
   - Otorga retroalimentación visual inmediata (tarjetas verdes/rojas) y un contador de puntuación acumulativa.

---

## Estructura del Proyecto

```text
.
├── index.html        # Estructura, estilos CSS y lógica de JavaScript
└── sonidos/          # Muestras de audio locales en formato .wav
    ├── aleman.wav
    ├── castellano.wav
    ├── catalan.wav
    ├── chino.wav
    ├── frances.wav
    ├── italiano.wav
    ├── portugues.wav
    └── vasco.wav
