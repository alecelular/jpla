# JPLA v1 · Editor de circuitos impresos

*[English version](README.en.md)*

Editor de placas de circuito impreso (PCB) en **un solo archivo HTML**. No se instala nada, no necesita servidor y funciona sin conexión en un navegador moderno, también en celulares y tabletas.

![JPLA v1](docs/captura.png)

## Ejemplo real: de la pantalla a la placa

| Diseño | Placa armada |
|---|---|
| ![Cobre en el editor](ejemplos/pqe41d/cobre-editor.png) | ![Placa armada](ejemplos/pqe41d/4-con-esp32.jpg) |

**[Ver el ejemplo PQE41D](ejemplos/pqe41d/README.md)**: archivo `.jpla`, conexiones y fotos del armado.

## Cómo usarlo

1. Descargá [`jpla-v1.html`](jpla-v1.html) (botón **Download raw file** en GitHub).
2. Abrilo con tu navegador.
3. Presioná **F1** para ver la ayuda.

## Características

- Capas de cobre inferior, cobre superior y serigrafía, con grilla en milímetros y pulgadas.
- Islas pasantes y SMD, encapsulados DIP, pistas a 45° o libres y textos en cobre.
- Biblioteca de módulos y componentes (Arduino, ESP8266/ESP32, Z80, borneras, relés y más), ampliable con los tuyos.
- Ruta automática de pistas (tecla **R**) y recorte de aislamiento.
- **Antipista**: un trazo que quita cobre donde pasa.
- Exporta **Gerber RS-274X + Excellon**, **SVG**, impresión 1:1, **KiCad** y lista de conexiones.
- Abre Gerber + taladros, `.kicad_pcb` de dos capas y, de forma experimental, diseños antiguos de DOS (`.PLA` / `.PCB`).

## Tus datos

El diseño se guarda en el almacenamiento local del navegador, que puede borrarse. **Usá el botón Guardar** para conservar tus placas en archivos `.jpla`.

## Antes de fabricar

Revisá siempre los Gerber en un visor independiente y compará una impresión 1:1 con tus componentes. El programa se entrega sin garantías.

## Apoyá el proyecto ☕

JPLA está disponible sin restricciones de funciones, pero **no se publica como software libre**. Si te sirve, se pide un aporte:

| Uso | Aporte |
|---|---|
| Particular | como mínimo **1 cafecito** |
| Comercial | **10 cafecitos** |

**[☕ Invitar un cafecito](https://cafecito.app/alecelular)**

## Autor

**Alejandro F. Fernández (alecelular)**, de Buenos Aires, Argentina.
Consultas a: [nanoosciloscopio@gmail.com](mailto:nanoosciloscopio@gmail.com)

## Licencia

Copyright © 2026 Alejandro F. Fernández. Ver [LICENSE](LICENSE).
