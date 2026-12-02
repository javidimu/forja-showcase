# FORJA · estudio de producción de vídeo con IA

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Plataforma](https://img.shields.io/badge/Windows-Electron-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

> De una idea a un vídeo de YouTube montado, subtitulado y con animaciones propias en una sola aplicación de escritorio.

![Editor de FORJA](assets/editor.jpg)

## El problema

Hacer un vídeo divulgativo de electrónica (por ejemplo, "leo un DHT22 con un ESP32") obliga a saltar entre cinco o seis herramientas:
guion, grabación de voz, búsqueda de material con licencia, editor, animaciones y miniaturas. Cada salto cuesta tiempo y se pierde el contexto.

FORJA lo junta todo en un mismo proyecto `.forja` y añade IA donde de verdad ahorra trabajo:
propone el guion, busca y comprueba el material, monta un primer corte y genera animaciones a medida en código.

## Demo

| Animación a medida con IA | Despiece 3D de un modelo |
|---|---|
| ![Crear con IA](assets/animacion_ia.jpg) | ![Despiece 3D](assets/despiece_3d.jpg) |

| Montaje automático | Stock con semáforo de licencias |
|---|---|
| ![Montaje automático](assets/montaje_auto.jpg) | ![Stock](assets/stock.jpg) |

| Estudio de animaciones | Paquete de publicación |
|---|---|
| ![Estudio](assets/estudio.jpg) | ![Publicar](assets/publicar.jpg) |

> 🎬 Vídeo de demostración: *próximamente*.

## Qué hace

- **Asistente "Crear vídeo"** en 8 pasos: idea → guion → material → orden → sonido → efectos → revisión → exportar.
- **Editor completo**: timeline multipista, inspector (imagen en imagen, recorte, color), subtítulos editables, deshacer y rehacer, y una paleta de comandos (Ctrl+K).
- **Voz**: teleprompter, tomas, limpieza de audio, y quitar silencios y muletillas editando la transcripción.
- **Animaciones con IA**: Claude decide si basta una plantilla o escribe una animación a medida en código (Remotion, también 3D con three.js). Si el código falla, se ve el error y se arregla con un clic. Las aprobadas pasan a una biblioteca común a todos los proyectos.
- **Modelos 3D**: importa STEP/IGES, STL y GLB, y hace despieces animados para explicar hardware.
- **Material con licencia**: Pexels, Pixabay, YouTube CC, Archive.org, NASA y Wikimedia, con un **semáforo verde/amarillo/rojo** de riesgo de licencia en cada clip. Incluye un "Cazador de momentos" que lee los subtítulos de YouTube y baja solo el tramo exacto.
- **Comprobar y publicar**: revisión antes de exportar, export de 720p a 4K, versión vertical 9:16, y títulos, descripción con créditos y etiquetas listos para copiar.

## Arquitectura

```mermaid
flowchart LR
    subgraph Escritorio["App de escritorio (Electron)"]
        UI["Interfaz React 19 + Zustand<br/>timeline · inspector · chat"]
        PL["Remotion Player<br/>vista previa en vivo"]
    end
    subgraph Motor["Motor local (Python · FastAPI)"]
        API["131 rutas REST"]
        Q["Cola de tareas<br/>pausar · reanudar · GPU"]
        MED["Media: indexado, escenas,<br/>transcripción (faster-whisper)"]
        STK["Stock + Cazador<br/>semáforo de licencias"]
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
    AN -.si no hay cuota.-> NV
    MED --> FL
    STK --> YT[(YouTube · Pexels · Pixabay · NASA · Archive.org · Wikimedia)]
    RND --> OUT[/MP4 720p–4K · 9:16/]
```

El motor corre como proceso hijo de Electron sobre **taller**, un núcleo propio que comparte con [LIENZO](https://github.com/javidimu/lienzo-showcase): proceso FastAPI, cola de tareas, claves en el Administrador de credenciales de Windows y vigilancia de la GPU.

## Stack

| Capa | Tecnologías |
|---|---|
| Escritorio | Electron 45, React 19, Vite, Zustand, lucide |
| Vídeo y animación | Remotion 4, three.js / React Three Fiber, ffmpeg, occt-import-js (STEP) |
| Motor | Python, FastAPI, uvicorn, pydantic, watchdog |
| IA y visión | Claude Agent SDK, NVIDIA Build (API compatible con OpenAI), faster-whisper, transformers (Florence-2), PySceneDetect, librosa |
| Fuentes | yt-dlp, APIs de Pexels, Pixabay, Freesound, Jamendo, NASA y Archive.org |
| Pruebas | pytest, Playwright (E2E sobre la app real) |

## Resultados (medidos)

- **~26.000 líneas** de código propio (JS/JSX, Python y CSS), en **48 commits**.
- **131 rutas** en el motor, documentadas en un mapa que se genera desde el código.
- **272 tests del motor** en verde, **15/15 E2E** en verde (12,8 min) y **10/10 pruebas lentas de GPU** en verde.
- Recorrido automático de toda la interfaz: **31 pantallas y 0 errores de consola**.
- Una animación a medida generada por Claude ("difracción LoRa en una colina") salió bien a la primera y costó **~9.500 tokens**.
- Las miniaturas pasaron de **~11 s cada una a instantáneas** al importar.
- Migración del formato de proyecto `.forja` v1 → v2 probada con 3 proyectos reales, **sin pérdidas**.

## Proyectos que FORJA ha absorbido

- **SmartEditor** (septiembre de 2026): mi primer editor de vídeo asistido por IA, en PySide6, moviepy, faster-whisper y edge-tts. Sus ideas (transcripción editable, voz sintética, montaje asistido) se rehicieron dentro de FORJA, y SmartEditor quedó **integrado en FORJA**.
- **ClipHunter**, creado por **matanGON** 🙌: FORJA estudió su versión 2.31 y **integró** sus mejores piezas, adaptadas al canal de electrónica: el Cazador de momentos, las fuentes Archive.org, NASA y Wikimedia, el semáforo de riesgo, las canciones y nichos, la versión vertical y la limpieza de biblioteca. El crédito aparece en la propia app (Ajustes → Acerca de).

## Qué aprendí

- **Separar interfaz y motor** (Electron ↔ FastAPI) permite probar cada parte por separado y reutilizar el motor en otra app (LIENZO).
- Cuando la IA escribe código, lo importante no es el modelo: es el **bucle de verificación**. Hay que compilar, enseñar el error y dejar que lo arregle, siempre con un límite de intentos.
- Una **única fuente de verdad** para las rutas de disco y otra para los tokens de diseño evita la mitad de los bugs raros.
- Las pruebas E2E sobre la **app real**, con capturas de cada pantalla, encuentran fallos que los tests unitarios no ven: pestañas escondidas, barras que desbordan, ventanas que no se cierran con Escape.

## Estado actual

🟢 **En desarrollo activo.** La última auditoría completa es del 1 de diciembre de 2026. Siguiente paso: nuevo instalador y pruebas sobre la app instalada.

## ¿Por qué no está el código?

Es un proyecto propio, en desarrollo o con posibilidades comerciales, así que el repositorio de código es privado.
Este repo es solo un **escaparate**: qué hace, cómo está construido y qué resultados ha dado.

Estoy abierto a **colaborar, licenciarlo o hacer una demo en directo**.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
