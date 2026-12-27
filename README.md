# JPLA v2 · Editor de circuitos impresos

*[English version](README.en.md)* · [Ayuda completa](AYUDA.md) · [Cambios](CAMBIOS.md)

Editor de placas de circuito impreso (PCB) en **un solo archivo HTML**. No hace falta instalar nada, no necesita servidor y funciona sin conexión en un navegador moderno, también en celulares y tabletas. Para Linux hay además una **AppImage**.

![JPLA v2](docs/captura.png)

## Ejemplo real: de la pantalla a la placa

| Diseño | Placa armada |
|---|---|
| ![Cobre en el editor](ejemplos/pqe41d/cobre-editor.png) | ![Placa armada](ejemplos/pqe41d/4-con-esp32.jpg) |

**[Ver el ejemplo PQE41D](ejemplos/pqe41d/README.md)**: archivo `.jpla`, conexiones y fotos del armado.

## Otro ejemplo: la placa de la Alarma Microbio

Es la de la captura de arriba: **[MICRO17](ejemplos/micro17/README.md)**, con archivo `.jpla`, Gerber y conexiones. El proyecto completo está en [AlarmaMicrobio](https://github.com/alecelular/AlarmaMicrobio).

## Cómo usarlo

### En el navegador (cualquier sistema)

1. Descargá [`jpla-v2.html`](jpla-v2.html) (botón **Download raw file** en GitHub).
2. Abrilo con tu navegador.
3. Presioná **F1** para ver la ayuda.

### Como aplicación en Linux (AppImage)

La AppImage trae todavía la **v1**; para la v2 usá el archivo HTML.

Para PC de 64 bits (x86_64). **Requiere tener Google Chrome instalado.** Probada en Ubuntu 20.04.

1. Descargá **[JPLA-v1-x86_64.AppImage](https://github.com/alecelular/jpla/releases/download/v1.0.3/JPLA-v1-x86_64.AppImage)** (también está en [Releases](https://github.com/alecelular/jpla/releases/tag/v1.0.3)).
2. Dale permiso de ejecución: clic derecho → **Propiedades** → **Permisos** → permitir ejecutar como programa. O desde la terminal:

   ```bash
   chmod +x JPLA-v1-x86_64.AppImage
   ```

3. Abrila con doble clic o con `./JPLA-v1-x86_64.AppImage`.

Si en una distribución más nueva no arranca y el mensaje menciona **FUSE**, instalá `libfuse2` (en Ubuntu 22.04: `sudo apt install libfuse2`; en 24.04: `sudo apt install libfuse2t64`).

## Características

- **Plano de masa** y **DRC** (control de separaciones).
- Interfaz y ayuda en español e inglés.
- Capas de cobre inferior, cobre superior y serigrafía, con grilla en milímetros y pulgadas.
- Islas pasantes y SMD, encapsulados DIP, pistas a 45° o libres y textos en cobre.
- Biblioteca de módulos y componentes (Arduino, ESP8266/ESP32, Z80, borneras, relés y más), ampliable con los tuyos.
- Ruta automática de pistas (tecla **R**) y recorte de aislamiento.
- **Antipista**: un trazo que quita cobre donde pasa.
- Exporta **Gerber RS-274X + Excellon**, **SVG**, impresión 1:1, **KiCad** y lista de conexiones.
- Abre Gerber + taladros, `.kicad_pcb` de dos capas y, de forma experimental, diseños antiguos de DOS (`.PLA` / `.PCB`).

## Tus datos

El programa arranca siempre con la hoja vacía. **Usá el botón Guardar** para conservar tus placas en archivos `.jpla`; el navegador solo recuerda la biblioteca cargada y las preferencias.

## Antes de fabricar

Revisá siempre los Gerber en un visor independiente y compará una impresión 1:1 con tus componentes. El programa se entrega sin garantías.

## Apoyá el proyecto ☕

JPLA está disponible sin restricciones de funciones, pero **no se publica como software libre**. Si te sirve, se pide un aporte:

| Uso | Aporte |
|---|---|
| Particular | como mínimo **1 cafecito** |
| Comercial | **10 cafecitos** |

**[☕ Invitar un cafecito](https://cafecito.app/rsp148)**

## Autor

**Alejandro F. Fernández (alecelular)**, de Buenos Aires, Argentina.
Consultas a: [nanoosciloscopio@gmail.com](mailto:nanoosciloscopio@gmail.com)

## Licencia

Copyright © 2026 Alejandro F. Fernández. Ver [LICENSE](LICENSE).
