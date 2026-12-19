# WinXR

Sistema operativo web estilo Windows que funciona tanto en **PC de escritorio (2D)** como en **gafas de realidad virtual / WebXR (3D)**, con un detector automático y un modo emulador para probarlo sin visor.

## Demo en vivo
- **GitHub Pages:** https://anyelo888ra-ux.github.io/WinXR/

## Estructura del proyecto
```text
WinXR/
├── index.html     # Detector automático de WebXR (redirige o deja elegir)
├── normal.html    # Escritorio 2D tipo Windows con ventanas movibles
├── webxr.html     # Habitación 3D WebXR (Meta Quest y emulador PC)
├── LICENSE        # Licencia MIT
└── README.md

```

## Características

* **Detector automático (`index.html`):** comprueba si el navegador soporta WebXR (`immersive-vr`) y permite entrar a `normal.html` o `webxr.html`.
* **Escritorio 2D (`normal.html`):**
* Ventanas movibles, redimensionables y cerrables.
* Barra de tareas con reloj y menú Inicio.
* Botón para cambiar al modo WebXR.


* **Habitación 3D WebXR (`webxr.html`):**
* Escena 3D hecha con **A-Frame**.
* Funciona en modo real (Meta Quest) o con ratón/teclado en PC.
* Botón para volver al escritorio 2D.


* **Apps incluidas:**
* **Minecraft:** iframe de WebSim (`https://websim.com/@Champion/minecraft-2`).
* **Roblox:** botón con protocolo oficial (`roblox-player:1`) para abrir Roblox en PC o ir a la web oficial.
* **Navegador:** barra de direcciones con Google (`https://www.google.com/?igu=1`).
* **Mapas:** mapa interactivo de OpenStreetMap.
* **Tienda de Apps, Bloc de notas y Calculadora.**



## Cómo usarlo

1. Entra a la web en GitHub Pages o abre `index.html` en un servidor local.
2. Si tienes gafas VR (como Meta Quest), el navegador debe usar **HTTPS** (GitHub Pages ya lo incluye).
3. Elige **Modo Desktop** o **Modo WebXR / Emulador**.

## Licencia

Este proyecto está bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
