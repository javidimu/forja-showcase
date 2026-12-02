# FORJA: estudio de producción de vídeo asistido por IA

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Plataforma](https://img.shields.io/badge/Windows-Electron-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Aplicación de escritorio que cubre el ciclo completo de producción de un vídeo divulgativo: guion, locución, material de archivo, montaje, animaciones generadas en código y paquete de publicación.

![Editor de FORJA](assets/editor.jpg)

## Problema

Producir un vídeo técnico de electrónica, como la lectura de un sensor DHT22 con un ESP32, exige trabajar con cinco o seis herramientas distintas: guion, grabación de voz, búsqueda de material con licencia, edición, animación y miniaturas. Cada cambio de herramienta supone tiempo y pérdida de contexto.

FORJA reúne todo el proceso en un único proyecto `.forja` y aplica IA donde reduce trabajo de forma medible: propuesta de guion, búsqueda y verificación de material, primer montaje automático y generación de animaciones a medida.

## Demostración

| Animación a medida generada con IA | Despiece 3D de un modelo |
|---|---|
| ![Crear con IA](assets/animacion_ia.jpg) | ![Despiece 3D](assets/despiece_3d.jpg) |

| Montaje automático | Material de archivo con control de licencias |
|---|---|
| ![Montaje automático](assets/montaje_auto.jpg) | ![Material de archivo](assets/stock.jpg) |

| Estudio de animaciones | Paquete de publicación |
|---|---|
| ![Estudio](assets/estudio.jpg) | ![Publicación](assets/publicar.jpg) |

## Funcionalidades

- **Asistente de creación en 8 pasos**: idea, guion, material, orden, sonido, efectos, revisión y exportación.
- **Editor completo**: línea de tiempo multipista, inspector (imagen en imagen, recorte, color), subtítulos editables, deshacer/rehacer y paleta de comandos (Ctrl+K).
- **Locución**: teleprompter, gestión de tomas, limpieza de audio y eliminación de silencios y muletillas editando la transcripción.
- **Animaciones generadas por IA**: Claude decide si basta una plantilla o si debe escribir una animación a medida en código (Remotion, incluido 3D con three.js). Los errores de compilación se muestran y se corrigen en un bucle controlado. Las animaciones aprobadas pasan a una biblioteca compartida entre proyectos.
- **Modelos 3D**: importación de STEP/IGES, STL y GLB, y generación de despieces animados para explicar hardware.
- **Material con licencia**: Pexels, Pixabay, YouTube CC, Archive.org, NASA y Wikimedia, con una clasificación del riesgo de licencia (verde, amarillo o rojo) en cada clip. Un módulo de búsqueda por subtítulos localiza en YouTube el fragmento exacto y descarga solo ese tramo.
- **Revisión y publicación**: comprobaciones previas a la exportación, salida de 720p a 4K, versión vertical 9:16, y título, descripción con créditos y etiquetas generados automáticamente.

## Arquitectura

```mermaid
flowchart LR
    subgraph Escritorio["Aplicación de escritorio (Electron)"]
        UI["Interfaz React 19 + Zustand<br/>timeline · inspector · chat"]
        PL["Remotion Player<br/>vista previa en vivo"]
    end
    subgraph Motor["Motor local (Python · FastAPI)"]
        API["131 rutas REST"]
        Q["Cola de tareas<br/>pausa · reanudación · GPU"]
        MED["Medios: indexado, escenas,<br/>transcripción (faster-whisper)"]
        STK["Material de archivo<br/>clasificación de licencias"]
        AN["Animaciones IA<br/>plantilla o código"]
        RND["Render: Remotion + ffmpeg"]
    end
    subgraph IA["Proveedores de IA"]
        CL["Claude (Agent SDK)"]
        NV["NVIDIA Build (respaldo)"]
        FL["Florence-2 / YuNet (local, GPU)"]
    end
    UI <--> API
    PL --> UI
    API --> Q --> MED & STK & AN & RND
    AN --> CL
    AN -.sin cuota disponible.-> NV
    MED --> FL
    STK --> YT[(YouTube · Pexels · Pixabay · NASA · Archive.org · Wikimedia)]
    RND --> OUT[/MP4 720p–4K · 9:16/]
```

El motor se ejecuta como proceso hijo de Electron sobre **taller**, un núcleo propio compartido con [LIENZO](https://github.com/javidimu/lienzo-showcase). Taller proporciona el servidor FastAPI, la cola de tareas, el almacenamiento de claves en el Administrador de credenciales de Windows y la supervisión de la GPU.

## Stack

| Capa | Tecnologías |
|---|---|
| Escritorio | Electron 45, React 19, Vite, Zustand, lucide |
| Vídeo y animación | Remotion 4, three.js / React Three Fiber, ffmpeg, occt-import-js (STEP) |
| Motor | Python, FastAPI, uvicorn, pydantic, watchdog |
| IA y visión | Claude Agent SDK, NVIDIA Build (API compatible con OpenAI), faster-whisper, transformers (Florence-2), PySceneDetect, librosa |
| Fuentes de material | yt-dlp, APIs de Pexels, Pixabay, Freesound, Jamendo, NASA y Archive.org |
| Pruebas | pytest, Playwright (E2E sobre la aplicación real) |

## Resultados medidos

- Unas **26.000 líneas** de código propio (JS/JSX, Python y CSS) en **48 commits**.
- **131 rutas** en el motor, documentadas en un mapa generado a partir del código.
- Superados los **272 tests del motor**, las **15 pruebas E2E** (12,8 min) y las **10 pruebas de GPU**.
- Recorrido automático de la interfaz completa: **31 pantallas sin errores de consola**.
- Una animación a medida generada por Claude (difracción de una señal LoRa sobre una colina) compiló correctamente al primer intento, con un coste aproximado de **9.500 tokens**.
- Generación de miniaturas al importar: de **unos 11 s por archivo a inmediata**.
- Migración del formato `.forja` de v1 a v2 validada con 3 proyectos reales, **sin pérdida de datos**.

## Proyectos integrados

- **SmartEditor** (septiembre de 2026): mi primer editor de vídeo asistido por IA, desarrollado con PySide6, moviepy, faster-whisper y edge-tts. Sus funciones principales (transcripción editable, voz sintética y montaje asistido) se reimplementaron dentro de FORJA, donde quedó integrado.
- **ClipHunter**, desarrollado por **matanGON**. FORJA analizó su versión 2.31 e integró varias de sus piezas, adaptadas a contenido de electrónica: búsqueda por subtítulos, fuentes Archive.org, NASA y Wikimedia, clasificación del riesgo de licencias, gestión de música y nichos, versión vertical y limpieza de biblioteca. La autoría se reconoce en la propia aplicación (Ajustes → Acerca de).

## Conclusiones técnicas

- **Separar interfaz y motor** (Electron y FastAPI) permite probar cada parte de forma independiente y reutilizar el motor en otra aplicación, como LIENZO.
- Cuando la IA genera código, el factor decisivo no es el modelo sino el **bucle de verificación**: compilar, devolver el error y permitir la corrección con un número limitado de intentos.
- Mantener **una única fuente de verdad** para las rutas de disco y otra para los tokens de diseño elimina buena parte de los errores difíciles de diagnosticar.
- Las pruebas E2E sobre la **aplicación real**, con captura de cada pantalla, detectan fallos que las pruebas unitarias no cubren: pestañas ocultas, desbordamientos de maquetación o diálogos que no responden a Escape.

## Estado

**En desarrollo activo.** La última auditoría completa es del 1 de diciembre de 2026. El siguiente paso es un nuevo instalador y su validación sobre la aplicación instalada.

## ¿Por qué no está el código?

El código fuente de este proyecto es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
