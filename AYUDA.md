<img src="img/jpla.png" width="96" align="right" alt="JPLA">

# Ayuda de JPLA 2.0

Es la misma ayuda que trae el programa (tecla <kbd>F1</kbd>). [Volver a la presentación](README.md) · [English](HELP.en.md)

## Temas

1. [¿De qué se trata?](#about)
2. [Cómo empezar](#start)
3. [Islas, pistas y texto](#draw)
4. [Biblioteca](#lib)
5. [Editar y seleccionar](#edit)
6. [Capas y pantalla](#view)
7. [Plano de masa y DRC](#drc)
8. [Archivos](#files)
9. [Fabricar](#fab)
10. [Atajos](#keys)
11. [Crear componentes](#jlib)

<a id="about"></a>

## ¿De qué se trata?

**JPLA** sirve para diseñar placas de circuito impreso (PCB) y sacarlas listas para hacer en casa o mandar a fabricar.

Es un solo archivo HTML: no se instala, no necesita internet y funciona en cualquier navegador.

### Qué podés hacer

- Dibujar islas, pistas y textos en tres capas: cobre, componentes y serigrafía, con grilla en milímetros.
- Colocar componentes ya armados desde la biblioteca, o crear los tuyos.
- Rellenar con plano de masa y revisar separaciones con el DRC.
- Imprimir a escala 1:1 o exportar a SVG, PNG, Gerber y KiCad.
- Abrir diseños de KiCad, Gerber y de algunos programas viejos de DOS.

Autoría, versión, el porqué de JPLA y cómo apoyar el proyecto: botón **☕ Acerca de** de la barra.

### Condiciones de uso

JPLA está disponible sin restricciones de funciones, pero **no se publica como software libre**. Si te sirve, se pide un aporte: uso particular, como mínimo 1 cafecito; uso comercial, 10 cafecitos.


<a id="start"></a>

## Cómo empezar

Tu primera placa, paso a paso. Si te equivocás, <kbd>Ctrl</kbd>+<kbd>Z</kbd> deshace.

**Crear la placa**

Apretá **Nuevo**, elegí la forma y las medidas, y ubicá el contorno en la hoja.

**Poner los componentes**

Con <kbd>G</kbd> (Biblio) elegís un componente de la lista y hacés clic donde va. También podés poner islas sueltas con <kbd>I</kbd> o un integrado con <kbd>D</kbd> (DIP).

**Trazar las pistas**

Elegí la capa **Cobre** (<kbd>B</kbd>), apretá <kbd>P</kbd> y hacé clic en cada punto del recorrido. <kbd>Esc</kbd> o clic derecho termina la pista.

**Agregar textos**

Con <kbd>L</kbd> escribís referencias en el cobre o en la serigrafía.

**Revisar**

Apretá **DRC** y después **Verificar**. Cada renglón del resultado te lleva al problema.

**Guardar**

**Guardar** deja un archivo `.jpla` que después volvés a abrir.

**Fabricar**

En **Fabricar** imprimís a escala 1:1 o generás los archivos Gerber.

### Tamaño de la placa y velocidad

No hay un tamaño máximo fijo: en las pruebas el navegador no llegó a colapsar, lo que crece es la demora. Medido repitiendo una placa en mosaico, en una máquina de prueba (en otra PC los tiempos cambian).

| **Placa (mm)** | **Islas** | **Tramos** | **Redibujar con Recorte** | **Redibujar sin Recorte** | **DRC con Recorte** |
|---|---|---|---|---|---|
| 55 × 55 | 178 | 482 | 0,04 s | 0,02 s | 0,2 s |
| 165 × 165 | 1.602 | 4.338 | 0,9 s | 0,06 s | 3 s |
| 275 × 275 | 4.450 | 12.050 | 6 s | 0,13 s | 22 s |
| 440 × 440 | 11.392 | 30.848 | 41 s | no medido | 2 min 26 s |

- El **Recorte** es lo que más pesa. Con Recorte se estima cómodo hasta unos 10 × 10 cm; más grande, conviene destildarlo al editar y volver a tildarlo antes de verificar y fabricar.
- El PNG a 1200 dpi llega hasta unos 29 × 29 cm; más grande, el programa baja la densidad y avisa.


<a id="draw"></a>

## Islas, pistas y texto

### <kbd>I</kbd> Isla (Pad pasante o SMD)

Coloca islas. Presionar <kbd>I</kbd> nuevamente recorre las formas: **redonda** → **cuadrada** → **ovalada** → **alargada** (rectangular) y vuelve a la redonda. En ovalada y alargada el campo **Alto** se completa solo con una medida de omisión (70 % del ancho) y nunca queda menor que el agujero más 0,20 mm de cobre por lado, para que la isla no se parta.

Permite definir diámetro exterior (`⌀`) y diámetro de agujero (`Aguj.`) en mm.

- **Cómo poner una isla SMD (sin agujero):** elegí primero la capa donde irá el componente (<kbd>B</kbd> Cobre inferior o <kbd>T</kbd> Componentes superior), poné `Aguj. = 0` en la barra superior (o seleccioná **Isla / Pad SMD** / **SMD 0805** en **Biblio** <kbd>G</kbd>), presioná <kbd>I</kbd> si querés alternar entre cuadrada/redonda y hacé clic para colocarla. También podés convertir cualquier isla ya colocada en SMD pasando el cursor encima y presionando <kbd>O</kbd>.

### Islas ovaladas y rectangulares

El campo **Alto** (junto a ⌀) da una isla de Ancho × Alto: ovalada o alargada (rectangular); se eligen con <kbd>I</kbd>, que completa el Alto con la medida de omisión. El Alto no puede quedar menor que el agujero más el anillo de cobre (0,20 mm por lado); <kbd>Shift</kbd>+<kbd>J</kbd> tampoco agranda el agujero más allá de eso.

<kbd>R</kbd> la gira 90° con la herramienta Isla, antes de colocarla. Una isla ya colocada se gira poniendo el cursor encima y tocando <kbd>R</kbd> con otra herramienta activa, por ejemplo Área (<kbd>S</kbd>). En .jlib: campos `d2` (alto) y `ds2` (alto en modo SMD). Gerber las exporta con aperturas O/R y KiCad como oval/rect.

### <kbd>D</kbd> DIP

Inserta encapsulados DIP de 4 a 40 pines (paso 2,54 mm entre pines de una misma fila y `Sep. filas` ajustable en pasos de 1,27 mm; ej. 7,62 mm o 15,24 mm para integrados anchos de 40 pines tipo Z80) con pin 1 cuadrado y numeración automática: al colocarlo se pregunta el nombre base (ej. `CI1`; vacío = pines sin nombre) y si algún nombre ya existe no se coloca y se avisa. Presionar <kbd>D</kbd> o <kbd>R</kbd> gira el encapsulado 90°.

### <kbd>P</kbd> Pista

Traza pistas haciendo clic en cada vértice (<kbd>Esc</kbd> o clic derecho finaliza el tramo). Incluye restricción opcional a **45°** y recorte automático de aislamiento alrededor de islas cercanas de otra red.

### <kbd>R</kbd> Ruta automática

(con una pista o antipista en curso): traza el camino desde el último punto fijado hasta el cursor (si está sobre una isla, hasta su centro), en la capa activa [B] o [T], con el ancho y la separación configurados y respetando la casilla **45°**.

Esquiva islas, pistas, textos y antipistas ajenas; las redes que tocan la partida o la llegada se consideran propias. Con **Recorte** activo puede pasar entre dos islas recortándolas, siempre que a cada isla pasante le quede al menos `0,10 mm` de anillo alrededor del agujero (prefiere rodear si el desvío es corto); sin Recorte solo pasa si las islas quedan enteras.

Una antipista ruteada no corta cobre, salvo en el entorno de sus extremos si arrancan o terminan sobre él. Si no hay camino, no dibuja nada y lo informa en la barra inferior; si falta muy poco (hasta `0,10 mm`), indica cuánto y dónde, y lo marca con un círculo durante unos segundos.

Con **Recorte** activo, si lo que estorba es un **refuerzo de isla** (tirita que une islas, pegada a una pista más ancha), lo afina hasta `0,10 mm` del lado de la ruta para pasar cumpliendo `Sep.`, y lo informa en la barra.

Se puede seguir trazando desde el destino, y <kbd>Ctrl</kbd>+<kbd>Z</kbd> deshace la ruta completa.

### <kbd>W</kbd> Antipista

(tilde **Antipista (W)** junto a las opciones de pista): se traza igual que una pista (clics, 45°, anchos <kbd>1</kbd>–<kbd>0</kbd>, <kbd>Marco</kbd>), pero se ve en un color alterado (naranja en Cobre, celeste en Comp.) con eje punteado y **jamás sale** en Gerber, SVG ni impresión.

Donde pasa **no hay cobre**: recorta las islas (también entre dos islas cercanas), las pistas normales y los textos de esa capa que pisa, aunque sea solo de costado. Por omisión el vacío es exactamente del ancho de la antipista (control fino).

Con el tilde **Rec. antipista** (junto a `Sep.`) el vacío pasa a ser ancho + 2×`Sep.`: la antipista deja además esa separación a cada lado, igual que el recorte de las pistas, pero la antipista se sigue viendo con su ancho dibujado: el recorte extra se nota solo en el cobre de alrededor (islas, pistas y textos), como si fuera una pista pasante que cambia su entorno.

El tilde es de toda la placa y se aplica al exportar (se guarda con <kbd>Shift</kbd>+<kbd>P</kbd>). <kbd>Shift</kbd>+<kbd>A</kbd> sobre una antipista la ensancha 0,1 mm sin restricciones. Se copia, mueve, guarda y selecciona como cualquier pista.

Solo en Cobre [B] y Comp. [T]. En Gerber se exporta con polaridad clara (`%LPC*%`); en SVG/impresión se pinta fondo blanco sobre el cobre que pisa.

### <kbd>L</kbd> Texto en cobre o serigrafía

Escribe inscripciones vectoriales con escala y grosor de trazo configurables, opción de escritura espejada, mayúsculas, minúsculas, acentos, `ñ` y signos. Presionar <kbd>L</kbd> nuevamente o <kbd>R</kbd> rota el texto 90° antes de colocarlo.

### <kbd>N</kbd> Nombre de isla

Asigna nombres únicos a las islas (solo visibles en pantalla como referencia; nunca se imprimen ni exportan al cobre).

### <kbd>Shift</kbd>+<kbd>N</kbd> Renombrar grupo

Cambia el nombre de todos los elementos que se llaman igual y conserva el argumento: `3_4_ENT A0`, `3_4_ENT A1`… pasan a `ENT A0`, `ENT A1`. Sirve para sacar los prefijos que quedan al copiar o importar. Con el cursor sobre una de las islas, los campos ya vienen completos. Si el nombre nuevo ya lo usa algún elemento, no se cambia nada. También está el botón **Renom.**.

### <kbd>Shift</kbd>+<kbd>U</kbd> Unir pistas

El botón **Unir** repasa todo el diseño: los tramos en la misma recta, de igual ancho y capa, que se superponen o se continúan pasan a ser uno solo, y los que no sobresalen de otra pista igual o más ancha se borran, igual que los restos que quedan enteros dentro de una isla. No cambia las conexiones. <kbd>Ctrl</kbd>+<kbd>Z</kbd> lo deshace.


<a id="lib"></a>

## Biblioteca

### <kbd>G</kbd> Colocar un componente

Elegí el componente en la lista de **Biblio** y hacé clic donde va. Antes de fijarlo se pregunta su nombre (ej. `CI1`) y los pines quedan como `CI1 D0`. Si algún pin ya existe en la placa, no se coloca nada y se avisa.

El contorno se dibuja en **Serigrafía** con muesca. El componente siempre arranca sin giro, sin espejo y con patas pasantes.

### Girar, espejar y normalizar

- <kbd>G</kbd> o <kbd>R</kbd>: gira 90°.
- <kbd>F</kbd>: espeja las hileras.
- <kbd>J</kbd>: vuelve a la posición predeterminada.

La barra de estado muestra siempre el giro y el espejo actuales.

### Patas pasantes o SMD

En los componentes de la lista fija, <kbd>U</kbd> (o la casilla **SMD**) alterna entre patas pasantes y pads cuadrados sin agujero, en la capa activa. También alterna al completar los 360° de giro. Así el **ESP32-C3 SuperMini** y el **ESP-12F** pueden montarse con pines o soldarse directo (los 6 pads inferiores del ESP-12F solo existen en modo SMD).

Los SMD se ven desde arriba a través de la placa: en **Cobre [B]** quedan espejados respecto de la hoja de datos y en **Comp. [T]** quedan normales.

### Qué trae

- **Módulos:** Wemos D1 mini, ESP32-C3 SuperMini, LOLIN S2 mini, Arduino Nano, Arduino Pro Mini, ESP-12F, ESP-01.
- **Integrados y semiconductores:** Z80, ATtiny85, ATmega328P, reguladores y TRIAC TO-220, AMS1117 SOT-223, optotriac MOC3021/3041, diodo 1N4007, LED de 3 y 5 mm.
- **Pasivos y SMD:** resistencias (10,16 / 7,62 / 2,54 mm), capacitores cerámicos y electrolíticos, cristal HC-49S, SMD 0805 / 1206, isla / pad SMD.
- **Electromecánicos:** pulsador táctil, miniswitch 2P1/2P2 de 6 patas, relé SPDT de 5 pines.
- **Conectores de 1 a 24 pines:** Molex KK (2,54 mm), bornera a tornillo (5,08 mm) y borneras enchufables rectas y a 90° (3,81 mm). Con el componente en mano, <kbd>Shift</kbd>+<kbd>A</kbd> suma un pin y <kbd>A</kbd> lo resta.

### Variantes (⇄)

Los marcados con **⇄** tienen variantes, por ejemplo otro orden de patas en un TO-92. Con el componente en mano, <kbd>Shift</kbd>+<kbd>A</kbd> pasa a la siguiente y <kbd>A</kbd> a la anterior.

### Agujero de montaje

<kbd>Shift</kbd>+<kbd>A</kbd> / <kbd>A</kbd> cambian su diámetro de 2 a 10 mm, de a 0,5 mm. Se coloca sin pedir nombre. Dibuja un círculo, un centro chico y 4 brazos en serigrafía y en cobre (con el ancho del campo **Trazo** del texto), sin islas, para guiar la mecha.

Se comporta como un texto: <kbd>Supr</kbd> lo borra entero, <kbd>M</kbd> lo mueve y se puede marcar, copiar y cortar desde cualquier capa. En el Gerber sale como taladro no metalizado (`-NPTH.drl`).

### Componentes propios

**A biblio** convierte un bloque marcado (<kbd>S</kbd> o <kbd>Z</kbd>) en un componente nuevo y descarga `jpla_lib.jlib`. **Cargar biblio** carga un archivo `.jlib` o `.json`. Estos componentes solo giran o se espejan. Más detalle en **Crear componentes**.


<a id="edit"></a>

## Editar y seleccionar

### <kbd>.</kbd> Elegir entre elementos superpuestos

Con el cursor donde hay varios elementos, cada toque de <kbd>.</kbd> elige uno: se resalta en amarillo, la barra de estado dice cuál es y su red (todo lo conectado a él, en ambas caras) queda con un atenuado amarillo. La primera vez muestra el que ya tenía prioridad.

Mientras esté resaltado, <kbd>A</kbd> y <kbd>J</kbd> (con o sin <kbd>Shift</kbd>), <kbd>C</kbd>, <kbd>X</kbd> y <kbd>Supr</kbd> actúan sobre él. El resaltado se quita al mover el mouse, hacer clic en la placa o usar otra tecla.

### <kbd>R</kbd> Marcar redes

Con la herramienta Pista y sin estar trazando, <kbd>R</kbd> sobre una pista o isla marca su red con un tono claro, y de nuevo la desmarca. Se pueden marcar varias redes y quedan así aunque cambies de herramienta. <kbd>Shift</kbd>+<kbd>R</kbd> quita todas las marcas.

### <kbd>,</kbd> Marcar componentes

Con el cursor sobre una isla, <kbd>,</kbd> (coma) resalta en celeste todas las islas de ese componente: en `R1 A` marca también `R1 B`; en `CI1 1`, todos los pines de `CI1`. De nuevo lo desmarca. Se pueden marcar varios y <kbd>Shift</kbd>+<kbd>,</kbd> quita todos.

### Marcar un área con el mouse

En cualquier herramienta podés apretar el botón, arrastrar más de unos pocos píxeles y soltar, como si antes hubieras apretado <kbd>S</kbd> (un clic simple sigue funcionando igual; **Borrar** y **Elegir** quedan afuera). <kbd>Shift</kbd>+arrastrar hace lo mismo en todas las herramientas.

### <kbd>S</kbd> Área

Arrastrá el cursor para encerrar un bloque rectangular de elementos. Con un área marcada podés usar <kbd>C</kbd> (**Copiar**), <kbd>M</kbd> (**Mover**), <kbd>E</kbd> (**Marco** perimetral), **Guardar área** (exporta el bloque como `.jarea` reutilizable) o <kbd>Retroceso</kbd> (borrar selección). Durante la colocación, <kbd>R</kbd> gira 90° y <kbd>F</kbd> espeja.

### <kbd>Z</kbd> Elegir elementos individuales

Activa el modo de selección múltiple libre (o marca/desmarca directamente el elemento bajo el cursor). Podés ir sumando o quitando islas, pistas y textos de cualquier parte de la placa con clic, <kbd>Espacio</kbd> o <kbd>Z</kbd>, y luego usar <kbd>C</kbd> (**Copiar**), <kbd>M</kbd> (**Mover**), **Guardar área** o <kbd>Retroceso</kbd> exactamente igual que con Área (<kbd>Esc</kbd> limpia la selección).

### Copiar / Mover elemento individual (sin área marcada)

Posicioná el cursor sobre una isla, pista o texto y presioná <kbd>C</kbd> para copiarlo o <kbd>X</kbd> para retirarlo (cortar; si no hay ningún elemento bajo el cursor ni selección, <kbd>X</kbd> activa el modo Suprimir); luego mové el cursor y presioná <kbd>V</kbd> (o hacé clic) para pegarlo.

<kbd>Ctrl</kbd>+<kbd>Z</kbd> con el elemento "en mano" lo descarta (y, si lo habías retirado con <kbd>X</kbd>, lo devuelve a su lugar).

### Suprimir

(botón en barra o tecla <kbd>Supr</kbd>): elimina la isla, pista o texto bajo el cursor. Si hay **más de un elemento** justo debajo (por ejemplo una isla y la pista que llega a ella), aparece un popup para elegir cuál borrar: clic, teclas <kbd>1</kbd>–<kbd>9</kbd>, o <kbd>↑</kbd>/<kbd>↓</kbd> + <kbd>Enter</kbd>; el elemento resaltado se marca en pantalla. También permite **Borrar todos**; <kbd>Esc</kbd> cancela.

### Pantallas táctiles (celular o tableta)

Mantené presionado un elemento durante más de **3 segundos** para levantarlo, arrastralo con el dedo y soltalo para pegarlo en la nueva posición. Con dos dedos podés hacer zoom (pellizco).


<a id="view"></a>

## Capas y pantalla

### <kbd>B</kbd> Cobre (Bottom)

Pistas de soldadura en color rojo (se espeja al exportar/imprimir por defecto).

### <kbd>T</kbd> Componentes (Top)

Pistas del lado superior en azul.

### <kbd>K</kbd> Serigrafía (Silkscreen)

Textos y referencias en amarillo oro.

### Transp

Casilla junto a los botones de capa. Cuando está marcada, muestra las capas inactivas como referencia en color **violeta**; si se desmarca, oculta por completo las demás capas.

### Buscar (<kbd>Ctrl+B</kbd> o botón Buscar)

Escribí parte de un nombre de isla (sin distinguir mayúsculas; `CI1` encuentra todos los pines de ese chip) y Enter. Todo el dibujo pasa a gris y solo las islas halladas quedan con su color, con un aro y su nombre; si están fuera de pantalla, la vista se centra.

Con el cursor sobre una resaltada: <kbd>Supr</kbd> borra solo su nombre (la isla queda), <kbd>Enter</kbd> la renombra (o le asigna nombre si no tenía), <kbd>Tab</kbd>/<kbd>F3</kbd> salta a la siguiente. Clic o <kbd>Espacio</kbd> sobre una resaltada, o <kbd>Esc</kbd>, vuelve a la vista normal. Con la búsqueda vacía muestra las islas **sin nombre**.

### Nombres sueltos

Al importar diseños de un antiguo programa de DOS, pueden quedar nombres que no pertenecen a ninguna isla; con **Ver nombres** se muestran en **naranja** (los de islas, en amarillo). Para quitarlos: <kbd>Supr</kbd> con el cursor sobre el nombre (o el modo Suprimir), **Borrar área** sobre un área marcada, o el atajo oculto <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> para borrar todos de una vez (pide confirmación; Ctrl+Z lo recupera).

### Cursor del mouse

Al usar el teclado el puntero del mouse se oculta sobre la hoja (queda el cursor de la app); reaparece apenas movés o hacés clic con el mouse.

### Idioma y separador decimal

JPLA arranca en español si el idioma del navegador es español y en inglés en cualquier otro caso. El botón **ES/EN** de la barra cambia el idioma al instante (y lo recuerda). Solo cambian los textos: los atajos de teclado son los mismos.

Los números con decimales (mensajes, inspector, coordenadas) usan coma o punto según la configuración regional del navegador; los campos numéricos de la barra también siguen esa configuración.

Los archivos exportados (Gerber, KiCad, SVG) siempre usan punto decimal, como exigen esos formatos.


<a id="drc"></a>

## Plano de masa y DRC

### Plano de masa

Tildá **Plano B** / **Plano T**. Rellena de cobre todo el espacio libre de esa cara, uniéndolo a las islas cuyo nombre contenga alguna de las palabras del campo (por omisión `GND`; varias con `|`) y a las pistas conectadas a ellas.

Todo lo demás (otras redes y textos) queda aislado por la separación del plano: la casilla propia (vacía = usa la **Sep.** general). **Sin islotes** quita las zonas del plano que quedan sin conexión a ninguna masa.

**Térmico** une las islas de masa con 4 brazos (ancho en el campo siguiente) en vez de rellenarlas de lleno; un brazo que se acercaría a algo ajeno (menos que la separación) no se coloca, y si ninguno sale limpio la isla se une de lleno al plano.

**Área del plano**: con un área marcada con <kbd>S</kbd>, al tildar **Plano B** / **Plano T** el relleno se crea solo dentro de ese rectángulo (se dibuja con trazos verdes); tildando con otras áreas se suman, y sin área marcada el plano cubre todo el diseño.

**Plano completo** quita las áreas de la cara activa. Se guardan con la placa y Ctrl+Z las deshace. **Zona libre** (con un área marcada con <kbd>S</kbd>) excluye el relleno en esa cara, por ejemplo bajo la antena de un ESP; **Quitar zonas** las borra.

Sale en SVG, Imprimir y Gerber (no en KiCad). Para la toma de masa a ambos lados usá islas pasantes: unen las dos caras. Con planos grandes la placa cobra más tiempo de ataque químico.

### DRC

El botón abre un panel; verifica pistas finas, separación entre redes distintas (pista-pista, pista-isla, isla-isla), superposiciones, anillo de cobre de las islas y, opcionalmente, islas sin pista.

Un clic en cada fila centra la vista y destaca un momento esa marca (anillo amarillo que late, las demás se atenúan); los problemas se marcan con círculos rojos. Cerrar el panel quita las marcas.

Con **Recorte** tildado el DRC tiene en cuenta que las islas se tallan alrededor de pistas e islas ajenas cercanas: esas cercanías no se marcan como contacto (quedan a la Sep.) y se resumen en una línea informativa; con Recorte destildado se juzgan las islas enteras.

Los valores del cuadro (pista mín., separación, anillo mín. y el tilde de islas sin pista) se recuerdan al volver a abrirlo y se guardan con la placa y en las preferencias (<kbd>Shift</kbd>+<kbd>P</kbd>). También se tienen en cuenta las **antipistas**: si cortan el cobre entre dos redes ajenas lo suficiente para dejarlas a la Sep. (con **Rec. antipista**, su ancho más 2×Sep.), esa cercanía o contacto no se marca y se resume en otra línea informativa.


<a id="files"></a>

## Archivos

**Diseños de programas de DOS:** antes de colocar la placa se preguntan el ancho de las pistas finas y de las gruesas, el diámetro del agujero y, si querés, otro tamaño de islas.

### Guardar / Abrir

Guarda el diseño completo como `.jpla` (las áreas se guardan como `.jarea`, las preferencias como `.jpref` y la biblioteca como `.jlib`). Son JSON con otra extensión para distinguirlos; los `.json` que ya tenías se siguen abriendo.

Al abrir un diseño, se suma al proyecto actual en la posición del cursor (marcando en rojo cualquier superposición) y antepone prefijos (`2_`, `3_`…) si hay nombres de islas repetidos.

### Placa nueva, nombres al colocar

El botón **Nuevo** abre un cuadro para elegir la forma (rectangular o cuadrada, con esquinas redondeadas, circular, elíptica u octogonal) y sus medidas; esas medidas son la superficie interna de la placa y el contorno (pista de 0,1 mm en Serigrafía) se dibuja por fuera.

Se arrastra y se fija con clic o Espacio, como al cargar una placa, y se pueden crear varias en la misma hoja. DIP y Biblioteca preguntan el nombre al hacer clic (si un nombre ya existe, aunque sea en un solo pin, no se coloca nada y se avisa).

La isla se coloca sin nombre con clic o Espacio; con <kbd>N</kbd> (herramienta Isla activa) se coloca en el cursor y pregunta el nombre. Para asignar nombres a islas ya colocadas, el botón **Nombre (N)** sigue disponible.

### Colocar una placa abierta

Al abrir un archivo con **Abrir**, la placa acompaña al cursor antes de depositarla: <kbd>R</kbd> la gira 90° y <kbd>F</kbd> la espeja (se pueden combinar); con un clic o <kbd>Espacio</kbd> queda colocada y <kbd>Esc</kbd> cancela.

### Nombre base

Al abrir una placa (con la hoja vacía) o al guardarla, su nombre se usa como base para Guardar, Gerber, KiCad, SVG y Conexiones (por ejemplo `pqe41.kicad_pcb`, `pqe41_gerber.zip`). <kbd>Ctrl</kbd>+<kbd>S</kbd> guarda (aparece el nombre; Enter confirma) y <kbd>Ctrl</kbd>+<kbd>O</kbd> abre.

### Dónde se guarda

Al guardar o exportar (placa, áreas, SVG, Gerber, KiCad, conexiones, preferencias y biblioteca), en **Chrome y Edge** se abre la ventana "Guardar como" del sistema para que elijas carpeta y nombre; el navegador recuerda la última carpeta usada para cada tipo de archivo.

En **Firefox, Safari y otros navegadores** esa ventana no existe: el archivo se descarga directamente y **puede quedar en un lugar distinto** (generalmente la carpeta Descargas, o la que indique la configuración del navegador, que a veces pregunta cada vez).

Hay que tenerlo en cuenta y buscar el archivo ahí. Si cerrás la ventana sin guardar, no se guarda nada.

### Abrir Gerber

Con el botón **Abrir** elegí a la vez los archivos de una placa (o un .zip): cobre (.gbl/.gtl o "B_Cu/F_Cu"), contorno, serigrafía superior y taladros .drl. Cada taladro pasa a ser una isla pasante con ese agujero; el resto de los flashes, islas SMD; los trazos, pistas; las zonas de cobre rellenas se aproximan con pistas finas y los pads ovalados/rectangulares conservan su forma.

Un contorno rectangular ajusta el Margen. Al terminar, un informe indica qué se aproximó. Es exacto con los Gerber que exporta esta misma app.

### Abrir un archivo de KiCad

El botón **Abrir** (o <kbd>Ctrl</kbd>+<kbd>O</kbd>) también lee un `.kicad_pcb` de dos capas: pads (nombrados "REF PIN" con la referencia del componente y el número de pin), pistas de cobre, vías (como islas), serigrafía, textos y el contorno (se traduce al Margen).

Los pads ovalados o rectangulares se importan con su forma si están a 0°/90°; con otro ángulo se aproximan como isla + pista gruesa. No se importan rellenos de cobre ni capas internas. Los archivos que exportó esta misma app recuperan además sus antipistas. Después se coloca como cualquier bloque (movelo y clic).

### Compatibilidad heredada

El botón **Abrir** también permite intentar importar algunos diseños antiguos provenientes de programas de edición de PCB bajo DOS, a modo experimental y sin garantía de fidelidad total.

### Arranque limpio y biblioteca

Al abrir el programa la hoja siempre empieza vacía: se carga una con **Abrir** o se empieza de cero. Al elegir un componente de la lista de la biblioteca queda activo el modo biblioteca, igual que con <kbd>G</kbd>; con <kbd>R</kbd> se gira y con un clic se coloca, así que <kbd>G</kbd> pasa a ser opcional.

### Preferencias dentro de la placa

Al guardar una placa (.jpla) se graban también los valores que tenías en ese momento (diámetro de isla y agujero, ancho de pista, separación, cuadrícula, margen, etc.). Al abrirla con la hoja vacía y colocarla, esos valores pasan a ser los activos, así retomás con los últimos que usaste.

El archivo `jpla_prefs.jpref` (Shift+P) sigue valiendo para arrancar de cero. Si abrís un bloque sobre una hoja que ya tiene cosas, los valores no se tocan; los bloques guardados con "área" no llevan preferencias.

### Preferencias ocultas

- <kbd>Shift</kbd> + <kbd>P</kbd> (o doble clic sobre el texto `Capa:` en la barra): guarda tus valores actuales (diámetro de isla, agujero, pines DIP, ancho de pista, separación, grilla, escala/trazo de texto y opciones) tanto en el navegador como descargando el archivo `jpla_prefs.jpref` en tu carpeta local.
- <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>: permite cargar manualmente un archivo `jpla_prefs.jpref` (o un `.json` anterior) guardado previamente. Si no hay preferencias guardadas, el programa inicia con sus valores por omisión (grilla en 1,27 mm).

Si cerrás o recargás la página con cambios sin guardar en un `.jpla`, el navegador pide confirmación.

### Lista de componentes

El botón **Componentes** muestra lo que hay colocado, agrupado por nombre: `R1 A` y `R1 B` cuentan como el componente `R1`. La misma lista va al final del archivo de **Conexiones**. No indica valores, solo qué está puesto.


<a id="fab"></a>

## Fabricar

### Fabricar

El botón **Fabricar** abre un panel con todo lo necesario para sacar la placa. A la izquierda muestra una **vista previa** en miniatura de lo que se va a fabricar, con el tamaño de salida, que se actualiza al cambiar la capa, **Espejar**, el margen, las reglas o la escala.

A la izquierda las opciones: **Espejar**, capa a exportar, **Margen**, **Reglas**, **Escala X** y **Escala Y** (50 a 250 %; corrigen el estiramiento de la impresora en cada eje por separado, midiendo la regla impresa; valen para Imprimir, SVG y PNG, no para Gerber ni KiCad) y **Densidad** (dpi, para el PNG).

A la derecha los botones **Imprimir**, **SVG**, **PNG** (imagen en blanco y negro a la densidad elegida, con el tamaño físico guardado en el archivo; el SVG es vectorial y no tiene densidad), **Gerber**, **KiCad** y **Conexiones**. Esc cierra el panel.

### SVG / Gerber / Imprimir

Genera archivos vectoriales limpios en milímetros exactos, exporta el paquete industrial estándar **Gerber RS-274X + Excellon (.drl)** (cobre inferior/superior, máscara antisoldante inferior/superior, serigrafía, contorno y taladros) listo para fabricantes de PCB, o imprime directamente a escala real 1:1.

El campo **Margen** (0 a 10 mm, por omisión 2 mm) define el borde libre alrededor de la placa en **Gerber, SVG e Imprimir**.

### Exportar a KiCad

El botón **KiCad** (junto a Gerber) genera `placa.kicad_pcb`. Los pads con nombre "REF PIN" se agrupan en un componente REF; las redes se deducen de pistas y pads (los pasantes unen ambas caras); la antipista pasa a ser una zona de exclusión (keepout) de cobre, no un recorte.

La separación (Sep.) se define en KiCad en Reglas de diseño.

### Conexiones

El botón **Conexiones** (junto a KiCad) guarda `placa_conexiones.txt` con las redes deducidas del cobre: qué pines están unidos entre sí, ordenados por red y por componente (`REF PIN → Red n`), y los pads sin conexión.

Sirve para dibujar el esquemático a partir de la placa o comprobar que coinciden.

### Reglas / Escala

El tilde **Reglas** imprime, junto al diseño (**Imprimir** y **SVG**, nunca en Gerber), una regla en X arriba y otra en Y a la izquierda, con el cero en la esquina superior izquierda del diseño; si la placa es redonda u otra forma, el cero está en la esquina del cuadrado que la encierra.

Tienen marcas cada 1, 5 y 10 mm, y una marca más gruesa donde termina el diseño. Miden 1 cm más que la placa (se supone A4 o carta; en Imprimir, si las reglas no caben pero el diseño sí, se imprime sin ellas y la barra lo avisa).

Imprimí al 100 % (sin ajustar a la página) y medí la regla con una regla buena: **Escala** (%) nueva = actual × medida nominal ÷ medida real. Esa escala se aplica a Imprimir. Con la capa Cobre espejada, las reglas quedan en la imagen ya espejada y los números se leen normal.


<a id="keys"></a>

## Atajos

Las teclas se escriben como en el teclado: <kbd>A</kbd> es la tecla sola y <kbd>Shift</kbd>+<kbd>A</kbd>, la misma con Shift. Decide la tecla <kbd>Shift</kbd>, no el Bloq Mayús.

### Las teclas principales

|  |  |
|---|---|
| <kbd>I</kbd> | Isla |
| <kbd>D</kbd> | DIP |
| <kbd>G</kbd> | Biblioteca (otra vez: gira) |
| <kbd>P</kbd> | Pista |
| <kbd>W</kbd> | Antipista |
| <kbd>L</kbd> | Texto |
| <kbd>N</kbd> | Nombre de isla |
| <kbd>S</kbd> | Marcar un área |
| <kbd>Z</kbd> | Elegir elementos sueltos |
| <kbd>C</kbd> | Copiar |
| <kbd>M</kbd> | Mover |
| <kbd>B</kbd> <kbd>T</kbd> <kbd>K</kbd> | Capa: cobre, componentes, serigrafía |
| <kbd>.</kbd> | Elegir entre elementos superpuestos (o resaltar el que está bajo el cursor y su red) |
| <kbd>R</kbd> | Con Pista sin trazar: marcar o desmarcar la red (<kbd>Shift</kbd>+<kbd>R</kbd> quita todas) |
| <kbd>Shift</kbd>+<kbd>N</kbd> | Renombrar un grupo (conserva el argumento) |
| <kbd>,</kbd> | Marcar o desmarcar las islas de un componente (<kbd>Shift</kbd>+<kbd>,</kbd> quita todas) |
| <kbd>Shift</kbd>+<kbd>U</kbd> | Unir pistas y quitar tramos sobrantes |
| <kbd>Supr</kbd> | Borrar lo que está bajo el cursor |
| <kbd>Inicio</kbd> | Centrar el diseño en pantalla |
| <kbd>Shift</kbd>+<kbd>A</kbd> / <kbd>A</kbd> | Engordar / adelgazar lo que está bajo el cursor |
| <kbd>Shift</kbd>+<kbd>J</kbd> / <kbd>J</kbd> | Agrandar / achicar el agujero de la isla |
| <kbd>Y</kbd> | Mismo ancho de pista en toda la red |
| <kbd>Shift</kbd>+<kbd>G</kbd> | Alinear la placa a la grilla de 2,54 mm |
| <kbd>Shift</kbd>+<kbd>I</kbd> | Marcar las islas fuera de grilla |
| <kbd>F1</kbd> | Ayuda |

### Otros atajos útiles

<kbd>Ctrl</kbd>+<kbd>Z</kbd> Deshacer · <kbd>Ctrl</kbd>+<kbd>Y</kbd> Rehacer · <kbd>H</kbd> Ocultar/mostrar barra superior · <kbd>Flechas</kbd> Mover cursor por paso de grilla (<kbd>Shift</kbd>+Flechas ×5, <kbd>RePág</kbd>/<kbd>AvPág</kbd> ×10 arriba/abajo, con <kbd>Shift</kbd> izquierda/derecha) · <kbd>Espacio</kbd> Clic · Rueda o <kbd>+</kbd>/<kbd>−</kbd> Zoom · <kbd>Inicio</kbd> centra el diseño en pantalla y ajusta el zoom para verlo entero.

### Atajos rápidos de ancho de pista (valen en cualquier momento; con una pista en curso cierran el tramo y siguen con el nuevo ancho, y repetir la misma tecla la finaliza)

<kbd>1</kbd> 0,1 mm · <kbd>2</kbd> 0,2 mm · <kbd>3</kbd> 0,3 mm · <kbd>4</kbd> 0,4 mm · <kbd>5</kbd> 0,5 mm · <kbd>6</kbd> 0,8 mm · <kbd>7</kbd> 1,0 mm · <kbd>8</kbd> 1,3 mm · <kbd>9</kbd> 1,5 mm · <kbd>0</kbd> 2,0 mm.

### Atajos de agujero de isla (cuando el cursor ESTÁ sobre una isla colocada)

<kbd>O</kbd> fija el diámetro de agujero en **0 mm** (SMD en la capa activa). Presionar <kbd>!</kbd> sobre una isla con agujero copia ese diámetro interno a todas las demás islas pasantes donde entre sin romper el borde (no modifica islas SMD de agujero 0 ni propaga agujero cero).

### <kbd>Y</kbd> Mismo ancho en toda la red

Con el cursor sobre una pista, <kbd>Y</kbd> pone ese ancho en todas las pistas de su red (en las dos caras). Los tramos que al engrosar quedarían a menos de la **Sep.** de otra red no se tocan y se marcan unos segundos. <kbd>Ctrl</kbd>+<kbd>Z</kbd> lo deshace.

### <kbd>Shift</kbd>+<kbd>G</kbd> Alinear a la grilla de 2,54 mm

Corre toda la placa para que el punto donde está el cursor (el centro de la isla, si está sobre una) sea un punto de la grilla de 2,54 mm, y elige esa grilla. <kbd>Ctrl</kbd>+<kbd>Z</kbd> lo deshace.

### <kbd>Shift</kbd>+<kbd>I</kbd> Islas fuera de grilla

Marca en violeta las islas cuyo centro no cae en la grilla elegida; otra vez las desmarca. Si cambiás de grilla, las marcas se actualizan.

### <kbd>A</kbd> Adelgazar (−0,1 mm)

Reduce en 0,1 mm el grosor de la pista (mínimo 0,1 mm), el trazo de un texto (mínimo 0,1 mm) o el diámetro de la isla (mínimo 0,5 mm; si tiene agujero, nunca menos que el agujero + 0,2 mm para que quede anillo de cobre), bajo el cursor.

### <kbd>Shift</kbd>+<kbd>A</kbd> Engordar (+0,1 mm)

Aumenta en 0,1 mm el grosor de la pista, isla o texto bajo el cursor respetando siempre la separación mínima configurada (`Sep.`). Si la pista tiene un lado obstruido pero el otro libre, queda como **una sola pista más ancha, corrida hacia el lado libre**, y los tramos unidos a sus puntas la siguen. Si no se puede hacer sin desarmar las uniones, no engorda.

### <kbd>Shift</kbd>+<kbd>J</kbd> / <kbd>J</kbd> Ajustar agujero de isla (±0,05 mm, atajo oculto)

Posicionando el cursor sobre una isla, si tiene agujero 0 (SMD) creará un agujero inicial de `0,30 mm`; si ya tiene agujero, <kbd>Shift</kbd>+<kbd>J</kbd> lo agranda en `+0,05 mm` y <kbd>J</kbd> lo achica en `−0,05 mm`, con mínimo de `0,30 mm` (para agujero 0 usar <kbd>O</kbd>) y máximo que conserva al menos `0,20 mm` de anillo de cobre por lado sin romper la parte externa de la isla.

### <kbd>Q</kbd> Inspeccionar elemento

Además de mostrarse permanentemente en el panel central de la barra inferior al pasar el cursor, presionar <kbd>Q</kbd> muestra las propiedades detalladas (tipo, nombre, dimensiones, capa y coordenadas) en el mensaje principal de estado.


<a id="jlib"></a>

## Crear componentes

Un archivo `.jlib` es un texto (formato JSON) con uno o más componentes. Se carga con **Cargar biblio** y los componentes quedan en la lista de **Biblio** (el navegador los recuerda). Hay tres maneras de crearlos, y se pueden combinar:

### Dibujándolo en el programa

Armá el componente (islas con nombre y contorno en Serigrafía), marcalo con <kbd>S</kbd> o <kbd>Z</kbd> y presioná **A biblio**. Pide el nombre, lo suma a la lista y descarga el `.jlib` con tus componentes agregados. El punto `(0,0)` del componente es la esquina superior izquierda del bloque marcado.

### Escribiéndolo a mano

En cualquier editor de texto, con el formato de abajo. No hace falta dibujarlo antes ni usar bloques.

### Mixto

Crearlo con **A biblio** y después abrir el `.jlib` en el editor de texto para corregir medidas o nombres y agregar variantes. Al cargarlo de nuevo, reemplaza al componente que tenga la misma clave.

### Formato de un componente

```
{
 "mi_componente": {
  "title": "Nombre que se ve en la lista (descripción · medidas)",
  "pads": [
   { "x": 0,    "y": 0, "sq": true, "name": "A", "d": 1.8, "h": 0.8 },
   { "x": 2.54, "y": 0, "name": "B", "d": 1.8, "h": 0.8 }
  ],
  "tracks": [
   { "x1": -1.5, "y1": 1.4, "x2": 4.0, "y2": 1.4, "w": 0.1, "l": "S" }
  ]
 }
}
```

### Clave

(`"mi_componente"`): identificador único, sin espacios. Si repetís una clave, el componente nuevo reemplaza al anterior. Los que vienen con el programa no se pueden reemplazar.

### Coordenadas

En mm. `(0,0)` es el punto que queda en el cursor al colocarlo (por convención, el centro del primer pin). `x` crece hacia la derecha e `y` hacia abajo (`y` negativo = arriba). Los números van con punto decimal.

### Pads

`sq` cuadrado (`true`/`false`), `name` nombre del pin (al colocar se le antepone el nombre del componente), `d` diámetro de la isla y `h` diámetro del agujero (`0` = SMD). Conviene indicar siempre `d` y `h`.

### Tracks (pistas)

`w` ancho (por omisión 0,1), `l` capa: `"S"` serigrafía, `"B"` cobre, `"T"` componentes; `cap`: `"round"`, `"square"` o `"butt"`. El contorno se arma con pistas de 0,1 mm en `"S"`.

### Opcionales

`title_en` (título en inglés). Cualquier campo que empiece con `_` (por ejemplo `"_nota"`) se ignora, así que sirve de comentario, que JSON no admite.

### Variantes (Shift+A / A)

Para que un mismo componente tenga configuraciones alternativas (por ejemplo la pata central de un TO-92 en línea o desplazada, o distinto orden de patas) agregá la lista `variants`. La configuración original es la 1 y cada elemento de la lista es la siguiente. Una variante describe solo lo que cambia:

```
"to92_ejemplo": {
 "title": "TO-92 (3 patas · 2,54 mm)",
 "baseLabel": "En línea · C B E",
 "pads": [ ...3 pads C, B, E con y = 0... ],
 "tracks": [ ...contorno... ],
 "variants": [
  { "label": "Triángulo · C B E",
    "label_en": "Triangle · C B E",
    "pads": { "2": { "y": -2.54 } } },
  { "label": "En línea · E B C",
    "names": ["E", "B", "C"] }
 ]
}
```

`pads` como objeto { }: cambia campos de pads de la configuración original. La clave es el nombre del pad (`"B"`) o su posición contando desde 1 (`"2"` = el segundo). Como lista [ ] reemplaza todos los pads.

`names`: lista con los nombres nuevos de los pines en orden (`null` deja el nombre como está).

`tracks` reemplaza todo el contorno; `addTracks` y `addPads` agregan elementos sin tocar el resto.

`label` / `label_en`: texto que se muestra en la barra de estado al cambiar de variante. `baseLabel` / `baseLabel_en` hacen lo mismo con la configuración original.

En la lista de **Biblio** el componente aparece con **⇄**. Con el componente en mano, <kbd>Shift</kbd>+<kbd>A</kbd> pasa a la variante siguiente y <kbd>A</kbd> a la anterior (da la vuelta). Con la herramienta Biblio activa y un componente con variantes, <kbd>A</kbd>, con o sin <kbd>Shift</kbd>, no engorda ni adelgaza otros elementos.

### Avisos al cargar

Si el archivo tiene un error de sintaxis (una coma de más, una llave sin cerrar), el programa indica la línea y columna aproximadas y no carga nada. Si el archivo es válido pero le falta algo (coordenadas, capa inexistente, nombres de pad repetidos, un campo mal escrito en una variante, un pad que no existe), carga lo que puede y lista los avisos.

Como punto de partida podés copiar `plantilla_componente.jlib`, que trae un componente de ejemplo con una variante. Los pines de ejemplo de los TO-92 son orientativos: verificá siempre el orden en la hoja de datos de tu fabricante.

