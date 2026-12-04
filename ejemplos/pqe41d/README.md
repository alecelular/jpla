# Ejemplo real: PQE41D

Placa simple faz de aproximadamente 50 × 50 mm diseñada con JPLA, para un módulo **ESP32-C3 SuperMini**, con 4 entradas con optoacopladores, 1 salida por relé, 2 salidas por triac, pulsador, zumbador, LEDs indicadores y conectores de expansión.

**Archivo para abrir en el programa:** [pqe41d.jpla](pqe41d.jpla) (botón *Abrir*, y un clic para colocar la placa) · [Lista de conexiones](pqe41d_conexiones.txt)

## En el editor (capa Cobre)

![Cobre de PQE41D en el editor](cobre-editor.png)

La vista del editor es desde el lado de los componentes, como con rayos X; por eso los textos del cobre se ven espejados.

## Conexiones del ESP32-C3 SuperMini

Obtenidas de la lista de conexiones del diseño:

| GPIO | Función |
|---|---|
| 5 · 6 · 4 · 1 | Entradas E1 · E2 · E3 · E4 (optoacopladores OPT1 a OPT4) |
| 20 | Relé, bornes SAL1 (contacto común y normal abierto) |
| 0 | Optotriac y triac, bornes SAL2 |
| 2 | Optotriac y triac, bornes SAL3 |
| 21 | Zumbador |
| 9 | Pulsador |
| 8 | LED indicador |
| 10 · 7 | SDA · SCL (conectores CON2 y CON3) |
| 3 | DATO (conector CON2) |

## Armado

| | |
|---|---|
| ![Placa atacada y perforada](1-atacada.jpg) Atacada y perforada | ![Placa cortada](2-cortada.jpg) Cortada a la forma del gabinete |
| ![Armado en proceso](3-armado.jpg) Armado en proceso | ![Placa armada con el ESP32-C3](4-con-esp32.jpg) Armada, con el ESP32-C3 SuperMini |
| ![Lado de soldaduras](5-soldaduras.jpg) Lado de soldaduras, con LEDs y pulsadores | ![Placa en el gabinete](6-en-gabinete.jpg) En el gabinete |

## ⚠️ Atención

Si las salidas se usan con tensión de red (220 V), hay **riesgo de muerte por choque eléctrico y de incendio**. Este diseño se publica como ejemplo de uso del editor, sin certificación ni garantía. Las separaciones, la aislación, los fusibles y el gabinete tiene que verificarlos una persona capacitada antes de conectarlo.

Diseño y fotos: Alejandro F. Fernández (alecelular).
