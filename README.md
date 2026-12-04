# Sistema bidireccional de conversión entre texto digital y Braille en FPGA

Proyecto final del Laboratorio de Sistemas Embebidos, Universidad de las Américas Puebla (UDLAP).

Sistema que convierte texto digital a Braille y Braille a texto digital con la FPGA DE10-Lite. Todo está descrito en Verilog y tiene dos partes principales: una celda Braille hecha con seis microservomotores SG90 que levanta los puntos de la letra que llega de la computadora, y un teclado de seis botones en donde el usuario forma una letra en Braille para mandarla a la computadora. La comunicación es por UART a 9600 baudios (8N1) a través de un módulo adaptador USB a serial TTL FT232RL, y del lado de la computadora hay una interfaz gráfica en MATLAB.

El modo de operación se escoge con los interruptores de la tarjeta: reposo, lectura (texto a Braille), escritura (Braille a texto) y práctica, en donde la FPGA propone letras al azar, revisa si el usuario contesta bien y lleva la cuenta de aciertos y errores.

En resumen:

- 13 módulos de Verilog, con un controlador principal basado en una máquina de 7 estados.
- 7 bancos de prueba en Active-HDL, todos con resultado PASS.
- Flujo completo de OpenLane con el PDK SKY130 a 50 MHz: 0 violaciones de DRC, LVS limpio y sin violaciones de setup ni de hold.
- Prototipo físico funcionando, presentado al profesor.

![Prototipo armado](docs/prototipo/prototipo.jpg)

## Contenido

- [Demostración](#demostración)
- [Objetivos](#objetivos)
- [Modos de operación](#modos-de-operación)
- [Arquitectura](#arquitectura)
- [Hardware y conexiones](#hardware-y-conexiones)
- [Convención de la celda y conversión](#convención-de-la-celda-y-conversión)
- [Protocolo de comunicación](#protocolo-de-comunicación)
- [Cálculos de diseño](#cálculos-de-diseño)
- [Máquina de estados de control](#máquina-de-estados-de-control)
- [Interfaz de MATLAB](#interfaz-de-matlab)
- [Cómo usarlo](#cómo-usarlo)
- [Simulaciones](#simulaciones)
- [Síntesis física con OpenLane (SKY130)](#síntesis-física-con-openlane-sky130)
- [Análisis de costos](#análisis-de-costos)
- [Limitaciones y trabajo futuro](#limitaciones-y-trabajo-futuro)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Autores](#autores)

## Demostración

[![Demostración del proyecto funcionando](https://img.youtube.com/vi/xQsqjvTO-Os/hqdefault.jpg)](https://youtu.be/xQsqjvTO-Os)

Video del prototipo funcionando: https://youtu.be/xQsqjvTO-Os

## Objetivos

Diseñar e implementar en Verilog, sobre la FPGA DE10-Lite, un sistema que convierta texto digital a Braille físico y Braille introducido con botones a texto digital, dentro de una sola arquitectura modular. Objetivos específicos:

- Construir una celda Braille de un carácter con seis microservomotores SG90, controlados por seis señales PWM de 50 Hz generadas en la FPGA.
- Capturar con seis botones la combinación de puntos de una letra, filtrando los rebotes y entregando la letra completa cuando se sueltan los botones, y decodificarla a ASCII.
- Comunicar la FPGA con la computadora por UART a 9600 baudios (8N1) mediante un módulo FT232RL y una interfaz gráfica en MATLAB.
- Hacer un modo de práctica en el que la FPGA escoja letras al azar, compare lo que contesta el usuario y cuente aciertos y errores.
- Verificar cada módulo y el sistema completo en Active-HDL, y pasar el diseño por el flujo RTL a GDSII con OpenLane y SKY130 para evaluar su viabilidad física.

En nuestra revisión no encontramos ninguna propuesta con FPGA que junte en la misma arquitectura la entrada física de seis puntos, la conversión en los dos sentidos, la salida táctil y la comunicación con una computadora. El estado del arte completo está en el reporte.

## Modos de operación

La FPGA es la única que procesa. La computadora solo manda texto y muestra lo que la FPGA le reporta. El modo se escoge únicamente con los interruptores SW1 y SW0:

| SW1 SW0 | Modo | Comportamiento |
|---|---|---|
| 00 | Reposo | La celda queda en posición neutra |
| 01 | Lectura | La computadora manda una palabra de 1 a 16 letras; los servos muestran una letra a la vez y NEXT (KEY1) pasa a la siguiente. Al terminar, la celda regresa a neutro |
| 10 | Escritura | Los seis botones representan los puntos 1 a 6. La FPGA captura la combinación, la decodifica y manda el carácter. NEXT manda un espacio y una combinación inválida manda `?` |
| 11 | Práctica | La FPGA escoge una letra de la a a la z sin repetir la anterior, compara lo que teclea el usuario, muestra el patrón correcto durante 2 s y cuenta aciertos y errores |

En práctica:

- Con SW2 en 1 se muestra una pista: la celda forma la letra que hay que teclear.
- NEXT salta una letra sin contarla como intento y, cuando la sesión terminó, empieza otra.
- Las letras por sesión se configuran desde la computadora (10 por defecto, 0 = sin límite).
- En reposo, en lectura y durante la retroalimentación, los acordes se ignoran.

Controles y salidas de la tarjeta:

| Elemento | Función |
|---|---|
| KEY0 | Reset (activo en bajo) |
| KEY1 | NEXT |
| SW1, SW0 | Modo |
| SW2 | Pista en práctica |
| LEDR[5:0] | Patrón de la celda; en escritura, los botones presionados o el último acorde |
| LEDR[7:6] | Modo en binario |
| LEDR[8] | NEXT presionado |
| LEDR[9] | Transmisión UART en curso |
| HEX5 | Modo (0, 1, 2 o 3) |
| HEX3 y HEX2 | Aciertos (hexadecimal) |
| HEX1 y HEX0 | Errores (hexadecimal) |

## Arquitectura

La computadora se conecta por USB al módulo FT232RL y este por UART con la FPGA. De la FPGA salen seis señales PWM hacia la celda de servos y entran seis señales digitales de los botones. Los servos se alimentan con una fuente externa de 5 V y 1 A, cuya tierra se une con la de la FPGA.

```mermaid
flowchart LR
    PC["Computadora: MATLAB"] <-->|USB| FT["Módulo FT232RL"]
    FT <-->|"UART 9600 8N1"| FPGA
    subgraph FPGA["FPGA DE10-Lite: braille_top"]
        RX["uart_rx"] --> LINE["line_rx"] --> BUF["char_buffer 16×8"]
        LINE --> CTRL["braille_controller<br/>FSM de 7 estados<br/>ascii_to_braille / braille_to_ascii"]
        BUF --> CTRL
        BTN["button_conditioner<br/>antirrebote 10 ms"] --> CHORD["chord_capture"] --> CTRL
        CTRL --> SERV["servo_controller<br/>PWM 50 Hz"]
        CTRL --> MSG["msg_tx + uart_tx"]
        CTRL --> HEX["hex7seg"]
    end
    BOT["Seis botones<br/>DOT_N[5:0]"] --> BTN
    SERV -->|"SERVO[5:0]"| CELDA["Celda: seis servos SG90"]
    FUENTE["Fuente externa 5 V"] --> CELDA
```

- Texto a Braille: `uart_rx` → `line_rx` → `char_buffer` → controlador (tabla ASCII a Braille) → `servo_controller`.
- Braille a texto: `button_conditioner` → `chord_capture` → controlador (tabla Braille a ASCII) → `msg_tx`.

### Módulos

| Archivo | Función |
|---|---|
| `braille_top.v` | Módulo superior. Conecta todos los módulos, asigna las entradas y salidas de la tarjeta, sincroniza los interruptores con dos flip-flops y decide qué se muestra en LED y displays |
| `braille_controller.v` | Controlador principal. Su FSM atiende comandos, cambios de modo, acordes y NEXT. Contiene las tablas de conversión, el generador aleatorio, la comparación de la práctica y los contadores |
| `uart_rx.v` | Receptor UART. Sincroniza la entrada, detecta el bit de inicio, lo revisa a la mitad, lee los ocho bits y, si el bit de paro es 1, entrega el byte con un pulso de un ciclo |
| `uart_tx.v` | Transmisor UART. Arma la trama de diez bits y saca un bit cada 5208 ciclos |
| `line_rx.v` | Junta los bytes en una línea de comando. El primer byte es el comando y, si es R o L, guarda los datos en el buffer. Con más de 16 letras marca desbordamiento |
| `char_buffer.v` | Memoria de 16 caracteres para la palabra a mostrar |
| `msg_tx.v` | Manda mensajes de 1 a 6 caracteres y agrega el salto de línea. Copia el mensaje al empezar para que el controlador prepare el siguiente |
| `ascii_to_braille.v` | Tabla de ASCII a patrón de seis puntos |
| `braille_to_ascii.v` | Tabla inversa; regresa `?` si el patrón no es una letra |
| `button_conditioner.v` | Sincroniza y quita rebotes de los siete botones (seis puntos y NEXT). Entrega el nivel limpio y un pulso por cada presión |
| `chord_capture.v` | Acumula con una OR los puntos presionados y, cuando se sueltan todos, entrega el patrón con un pulso de un ciclo |
| `servo_controller.v` | Un contador de 20 ms compartido y seis comparadores que generan el PWM de cada servo |
| `hex7seg.v` | Decodificador hexadecimal a display de siete segmentos |
| `matlab` | Interfaz gráfica `braille_gui` |

## Hardware y conexiones

### Materiales

- Tarjeta de desarrollo Terasic DE10-Lite (FPGA MAX 10, 10M50DAF484C7G, oscilador de 50 MHz).
- Seis microservomotores SG90.
- Módulo adaptador USB a serial TTL FT232RL con su cable USB.
- Seis botones pulsadores con resistencias de pull-up de 10 kΩ, en protoboard.
- Fuente externa de 5 V y 1 A para los servos.
- Caja de madera cortada con láser para la celda.
- Cables de conexión y una computadora con MATLAB y Quartus Prime Lite.

### Asignación de pines

Todas las señales externas usan los primeros 16 pines del conector de expansión GPIO de 40 pines de la DE10-Lite (3.3 V).

| Señal | Pin de la FPGA | Pin del conector | Conectado a |
|---|---|---|---|
| `UART_RX` | PIN_V10 | 1 (GPIO_0) | TX del módulo FT232RL |
| `UART_TX` | PIN_W10 | 2 (GPIO_1) | RX del módulo FT232RL |
| `SERVO[0]` a `SERVO[5]` | PIN_V9, W9, V8, W8, V7, W7 | 3 a 8 (GPIO_2 a GPIO_7) | Señal de los servos de los puntos 1 a 6 |
| `DOT_N[0]` a `DOT_N[2]` | PIN_W6, V5, W5 | 9, 10 y 13 (GPIO_8 a GPIO_10) | Botones de los puntos 1, 2 y 3 |
| `DOT_N[3]` a `DOT_N[5]` | PIN_AA15, AA14, W13 | 14, 15 y 16 (GPIO_11 a GPIO_13) | Botones de los puntos 4, 5 y 6 |
| `CLOCK_50` | PIN_P11 | Oscilador de la tarjeta | Reloj de 50 MHz |

El reloj, los KEY, los interruptores, los LED y los displays usan los pines de la propia tarjeta. Las capturas del Pin Planner con la asignación completa están en [`docs/quartus`](docs/quartus).

Notas de conexión:

- El UART va cruzado: TX del módulo a `UART_RX` y RX del módulo a `UART_TX`, con tierras unidas. El módulo FT232RL se configura a 3.3 V para ser compatible con la tarjeta.
- Cada botón tiene su pull-up: sin presionar la entrada está en alto y al presionar baja a cero.
- Los servos se alimentan de la fuente externa, no de la tarjeta. La tierra de la fuente se une con la de la FPGA para que el PWM tenga la misma referencia.

### Celda Braille

La celda está dentro de una caja de madera cortada con láser de 120 × 80 × 24 mm, hecha con 12 piezas que se ensamblan con uniones de dientes. Tiene seis compartimentos en dos columnas de tres, y en cada uno va un SG90 acostado con el brazo hacia arriba, que es el que levanta el punto. La columna izquierda corresponde a los puntos 1, 2 y 3 y la derecha a los puntos 4, 5 y 6. Los servos de cada columna quedan volteados uno respecto al otro, por eso giran en sentido contrario y tienen anchos de pulso diferentes.

| Diseño de la caja | Caja armada con los servos |
|---|---|
| ![Diseño de la caja para corte láser](docs/prototipo/caja_diseno.jpg) | ![Celda con seis servos SG90](docs/prototipo/celda_servos.jpg) |

### Teclado Braille

Por espacio, los seis botones están en una sola fila vertical separada en dos grupos. De arriba hacia abajo: puntos 1, 2 y 3 (columna izquierda) y luego puntos 4, 5 y 6 (columna derecha).

| Teclado de seis botones | DE10-Lite en modo práctica |
|---|---|
| ![Teclado Braille](docs/prototipo/teclado_braille.jpg) | ![DE10-Lite en modo práctica](docs/prototipo/de10lite_practica.jpg) |

En la segunda foto la tarjeta está en modo práctica: HEX5 muestra 3, HEX3 y HEX2 marcan cero aciertos, HEX1 y HEX0 un error, y LEDR7 y LEDR6 están encendidos (modo 11). El módulo FT232RL es la tarjeta roja de la derecha.

## Convención de la celda y conversión

Se usa la numeración estándar y el bit i del patrón es el punto i+1, el servo i y el botón i. Así el patrón de seis bits pasa sin cambios desde la tabla de conversión hasta los servos, y desde los botones hasta la tabla inversa.

```
punto 1  o o  punto 4      bit 0   bit 3
punto 2  o o  punto 5      bit 1   bit 4
punto 3  o o  punto 6      bit 2   bit 5

a = 000001 (punto 1)      k = 000101 (puntos 1 y 3)
```

Las tablas son lógica combinacional:

- `ascii_to_braille` reconoce de la a a la z en minúsculas y mayúsculas, la ñ (puntos 1, 2, 4, 5 y 6, patrón `111011`) y el espacio (celda vacía).
- `braille_to_ascii` siempre regresa minúsculas. De las 2⁶ = 64 combinaciones solo reconoce 27 (26 letras y la ñ); las demás regresan `?`. El patrón vacío no es espacio en escritura, porque para eso está NEXT.

| Letra | Puntos | Letra | Puntos | Letra | Puntos |
|---|---|---|---|---|---|
| a | 1 | j | 2 4 5 | s | 2 3 4 |
| b | 1 2 | k | 1 3 | t | 2 3 4 5 |
| c | 1 4 | l | 1 2 3 | u | 1 3 6 |
| d | 1 4 5 | m | 1 3 4 | v | 1 2 3 6 |
| e | 1 5 | n | 1 3 4 5 | w | 2 4 5 6 |
| f | 1 2 4 | o | 1 3 5 | x | 1 3 4 6 |
| g | 1 2 4 5 | p | 1 2 3 4 | y | 1 3 4 5 6 |
| h | 1 2 5 | q | 1 2 3 4 5 | z | 1 3 5 6 |
| i | 2 4 | r | 1 2 3 5 | ñ | 1 2 4 5 6 |

## Protocolo de comunicación

UART a 9600 baudios, 8 bits, sin paridad, 1 bit de paro. El primer carácter de cada línea indica el comando o el tipo de mensaje y lo demás son los datos. Todas las líneas terminan en `\n`; el receptor también acepta `\r` y se salta las líneas vacías. La computadora espera la respuesta de cada comando antes de mandar el siguiente: mientras el controlador no atiende una línea, los bytes nuevos se descartan, así que el receptor no necesita guardar más de un comando.

Comandos de la computadora a la FPGA:

| Comando | Significado |
|---|---|
| `R`texto | Carga una palabra de 1 a 16 letras y muestra la primera. Solo en modo lectura; en otro modo la FPGA responde `!M` |
| `L`n | Letras por sesión de práctica, de 0 a 99 (0 = sin límite). Responde `L` más el valor en hexadecimal |
| `Q` | Pregunta el modo actual |
| `S` | Pregunta el marcador |
| `C` | Borra el marcador |
| `N` | Equivale a presionar NEXT |

Mensajes de la FPGA a la computadora:

| Mensaje | Significado |
|---|---|
| `M`m | Modo actual: `I` reposo, `R` lectura, `W` escritura, `P` práctica. Se manda al mover los interruptores y como respuesta a `Q` |
| `D`c | Lectura: letra que se está mostrando |
| `E` | Lectura: terminó la palabra y la celda regresa a neutro |
| `K`c | Escritura: carácter tecleado (`?` si el patrón no es válido, espacio si fue NEXT) |
| `T`c | Práctica: nueva letra objetivo |
| `O`c`hh``mm` | Práctica: acierto; c es la letra tecleada, hh y mm son aciertos y errores en hexadecimal |
| `X`c`hh``mm` | Práctica: error, mismo formato |
| `F``hh``mm` | Práctica: terminó la sesión, con el resultado final |
| `L``hh` | Letras por sesión configuradas |
| `S``hh``mm` | Marcador, como respuesta a `S` o `C` |
| `!L`, `!U`, `!M` | Errores: palabra demasiado larga, comando no soportado, tarjeta fuera del modo lectura |

Ejemplo de lectura de la palabra "hola":

```
PC   -> FPGA   Rhola
FPGA -> PC     Dh            la celda muestra la h
     [NEXT]    Do
     [NEXT]    Dl
     [NEXT]    Da
     [NEXT]    E             fin de palabra, celda neutra
```

## Cálculos de diseño

Con un reloj de 50 MHz (T = 20 ns):

| Parámetro | Cálculo | Valor | Ancho del contador |
|---|---|---|---|
| `CLKS_PER_BIT` | 50 000 000 / 9600 | 5208 ciclos (T_bit = 104.16 µs) | — |
| `HALF_BIT` | 5208 / 2 | 2604 ciclos | — |
| `DEBOUNCE_COUNT` | 10 ms / 20 ns | 500 000 ciclos | 19 bits (2¹⁹ = 524 288) |
| `SERVO_PERIOD` | 20 ms / 20 ns | 1 000 000 ciclos (50 Hz) | 20 bits (2²⁰ = 1 048 576) |
| `FEEDBACK_DELAY` | 2 s × 50 MHz | 100 000 000 ciclos | 27 bits (2²⁷ = 134 217 728) |

Tiempos de comunicación:

- Un byte en 8N1 tarda unos 1.0416 ms.
- Una palabra de 16 letras (18 bytes: la R, las letras y el salto de línea) tarda unos 18.75 ms.
- El mensaje más largo de la FPGA (`Ochhmm` más el salto de línea) tarda unos 7.29 ms.

Antirrebote: se eligieron 10 ms para quedar arriba de los rebotes medidos por Ganssle (1.5 ms en promedio, 6.2 ms en el peor caso).

### Anchos de pulso de los servos

1 ms equivale a 50 000 cuentas. Suponiendo unos 180° entre 1 y 2 ms, un grado son unas 278 cuentas. Los valores se calibraron a prueba y error con un diseño auxiliar:

| Columna y posición | Parámetro | Cuentas | Ancho de pulso |
|---|---|---|---|
| Izquierda, punto abajo (reposo) | `PULSE_DOWN_L` | 70 000 | 1.40 ms |
| Izquierda, punto arriba | `PULSE_UP_L` | 58 000 | 1.16 ms |
| Derecha, punto abajo (reposo) | `PULSE_DOWN_R` | 80 000 | 1.60 ms |
| Derecha, punto arriba | `PULSE_UP_R` | 100 000 | 2.00 ms |

- Los pulsos de reposo son simétricos respecto al centro de 1.5 ms (70 000 + 80 000 = 150 000).
- Para levantar un punto, el servo gira 12 000 cuentas en la columna izquierda (unos 43°) y 20 000 en la derecha (unos 72°), en sentidos contrarios.
- El patrón se registra al inicio de cada periodo, así ningún pulso sale cortado. Un cambio de letra llega a los servos en máximo 20 ms.

### Generación aleatoria

Las letras de práctica salen de un LFSR de 16 bits con semilla `0xACE1` que corre todo el tiempo. Se toman sus cinco bits menos significativos y, si el valor es 26 o más, se le restan 26. Si sale la misma letra que la anterior se toma la siguiente del alfabeto (después de la z sigue la a). Lo aleatorio viene de que el momento en que se pide una letra depende de cuánto tarda el usuario en contestar.

### Tamaños de datos

- El buffer guarda 16 caracteres de 8 bits (128 bits) y se direcciona con 4 bits.
- Los contadores de aciertos y errores son de 8 bits y se mandan como dos dígitos hexadecimales cada uno.

## Máquina de estados de control

`braille_controller` tiene una máquina de 7 estados codificados con 3 bits. En `ST_IDLE` atiende los eventos por prioridad:

1. Comando de la computadora.
2. Cambio de modo en los interruptores.
3. Resultado final de una sesión de práctica.
4. Nueva letra de práctica.
5. Acorde capturado.
6. Botón NEXT.

Los acordes y NEXT se guardan aunque la máquina esté ocupada, así que no se pierden si llegan mientras se manda un mensaje.

| Código | Estado | Acción | Siguiente estado |
|---|---|---|---|
| 0 | `ST_IDLE` | Espera eventos y los atiende por prioridad | `ST_CMD`, `ST_SHOW`, `ST_TARGET` o `ST_SEND` |
| 1 | `ST_CMD` | Ejecuta el comando (R, L, Q, S, C, N) y prepara la respuesta | `ST_SHOW`, `ST_LDIG2`, `ST_SEND` o `ST_IDLE` (con N) |
| 2 | `ST_SHOW` | Convierte el carácter actual del buffer, lo pone en la celda y prepara el mensaje D | `ST_SEND` |
| 3 | `ST_TARGET` | Marca la letra de práctica como pendiente y prepara el mensaje T | `ST_SEND` |
| 4 | `ST_SEND` | Si `msg_tx` está libre, da el pulso para transmitir | `ST_GAP` |
| 5 | `ST_GAP` | Espera un ciclo para que `msg_busy` se active | `ST_IDLE` |
| 6 | `ST_LDIG2` | Lee el segundo dígito de `L`n y fija las letras por sesión | `ST_SEND` |

```mermaid
stateDiagram-v2
    [*] --> ST_IDLE : KEY0
    ST_IDLE --> ST_CMD : line_ready
    ST_IDLE --> ST_SHOW : NEXT en lectura
    ST_IDLE --> ST_TARGET : need_target
    ST_IDLE --> ST_SEND : cambio de modo, acorde, NEXT, resultado final
    ST_CMD --> ST_SHOW : R válido
    ST_CMD --> ST_LDIG2 : Lnn
    ST_CMD --> ST_SEND : respuesta
    ST_CMD --> ST_IDLE : comando N
    ST_LDIG2 --> ST_SEND
    ST_SHOW --> ST_SEND
    ST_TARGET --> ST_SEND
    ST_SEND --> ST_GAP : !msg_busy
    ST_GAP --> ST_IDLE
```

Los modos no son estados de la máquina: se guardan en el registro `mode`, que se actualiza al detectar un cambio en SW1 y SW0. Al cambiar de modo, la celda se apaga, se descarta cualquier palabra o intento pendiente y se manda `M`m. Si el nuevo modo es práctica, también se borra el marcador y se escoge la primera letra; en ese momento la interfaz de MATLAB le manda a la FPGA el número de letras por sesión.

## Interfaz de MATLAB

El archivo `matlab` contiene la función `braille_gui`. Es una ventana en donde se escoge el puerto y se conecta, con un panel para cada modo que cambia solo según lo que reporta la FPGA:

- Lectura: se escribe la palabra a mostrar y se ve la letra actual.
- Escritura: se va armando el texto que llega de la tarjeta.
- Práctica: se escogen las letras por sesión y se grafica la precisión acumulada de cada intento.

También tiene un registro de mensajes con hora y puede leer en voz alta letras y palabras con el sintetizador de voz de Windows. Requiere MATLAB R2019b o más reciente, sin toolboxes adicionales.

| Reposo | Lectura |
|---|---|
| ![Interfaz en reposo](docs/matlab/gui_reposo.png) | ![Interfaz en lectura](docs/matlab/gui_lectura.png) |
| **Escritura** | **Práctica** |
| ![Interfaz en escritura](docs/matlab/gui_escritura.png) | ![Interfaz en práctica](docs/matlab/gui_practica.png) |

En las capturas:

- Lectura: se mandó la palabra "hola" y la celda muestra la H.
- Escritura: se tecleó "al".
- Práctica: sesión de 4 letras con un error y tres aciertos, que termina con 75 % de precisión.

## Cómo usarlo

1. Crear un proyecto en Quartus Prime Lite para el MAX 10 de la DE10-Lite (10M50DAF484C7G), agregar todos los `.v` y poner `braille_top` como entidad superior.
2. Asignar los pines con el Pin Planner según la [tabla de pines](#asignación-de-pines), compilar y programar la FPGA con el USB Blaster integrado.
3. Conectar el módulo FT232RL (configurado a 3.3 V) con el UART cruzado y tierra común, los seis botones con sus pull-up y las señales PWM a los servos, alimentados con la fuente externa de 5 V.
4. Conectar el FT232RL a la computadora por USB y revisar qué puerto COM le asignó Windows.
5. Guardar el archivo `matlab` como `braille_gui.m`, ejecutar `braille_gui`, elegir el puerto y presionar Conectar (9600 baudios).
6. Elegir el modo con SW1 y SW0:
   - Lectura (01): enviar una palabra y avanzar con KEY1.
   - Escritura (10): formar letras con los botones; KEY1 agrega un espacio.
   - Práctica (11): formar la letra que pide la FPGA, con SW2 en 1 si se quiere la pista.

## Simulaciones

El diseño se verificó en Active-HDL Student Edition con siete bancos de prueba. Para ver las formas de onda completas se redujeron los parámetros de tiempo:

- UART: 16 ciclos por bit en lugar de 5208.
- Antirrebote: 20 ciclos.
- Servos: periodo de 2000 ciclos, con pulsos de 140, 116, 160 y 200 ciclos (los valores reales divididos entre 500).
- Retroalimentación de práctica: 3000 ciclos.

Son exactamente los mismos módulos del diseño real, solo cambian los parámetros.

| Banco de prueba | Módulo verificado | Qué se comprueba | Resultado |
|---|---|---|---|
| `tb_uart_loopback` | `uart_tx` y `uart_rx` en lazo | Se transmiten 0x48, 0x55 y 0xA3 y el receptor los recupera iguales | PASS |
| `tb_msg_tx` | `msg_tx` | Se manda `Da` y luego `Oa0100`, cada uno terminado en 0x0A | PASS |
| `tb_line_rx` | `line_rx` y `char_buffer` | Se recibe `Rhola`; un `Q` que llega con la línea pendiente se descarta; 17 letras activan el desbordamiento; la línea vacía de un `\r\n` se ignora | PASS |
| `tb_buttons_chord` | `button_conditioner` y `chord_capture` | Puntos 1 y 3 presionados y soltados en distinto momento, con rebotes; sale un solo acorde (000101, k). NEXT genera su propio pulso | PASS |
| `tb_braille_tables` | `ascii_to_braille` y `braille_to_ascii` | De la a a la z ida y vuelta; también A, ñ, espacio, `#` y patrones que no son letra | PASS |
| `tb_servo_controller` | `servo_controller` | Patrones 000000, a, k y w; pulsos de 140/116 ciclos a la izquierda y 160/200 a la derecha | PASS |
| `tb_braille_top` | Sistema completo | Una computadora simulada pasa por todos los modos: lectura de "ab", escritura, práctica con un acierto y un error, práctica con pista y regreso a reposo | PASS |

La simulación del sistema completo termina a los 405.77 µs de tiempo simulado.

### UART en lazo

![Simulación UART](docs/simulaciones/tb_uart_loopack.png)

### Transmisor de mensajes

![Simulación msg_tx](docs/simulaciones/tb_msg.png)

### Receptor de líneas y buffer

![Simulación line_rx](docs/simulaciones/tb_line.png)

### Antirrebote y captura de acorde

![Simulación de botones y acorde](docs/simulaciones/tb_buttones.png)

### Tablas de conversión

![Simulación de las tablas](docs/simulaciones/tb_braille.png)

### Controlador de servos

![Simulación de los servos](docs/simulaciones/tb_servo_controller.png)

### Sistema completo

![Simulación del sistema completo](docs/simulaciones/tb_braille_top.png)

## Síntesis física con OpenLane (SKY130)

El módulo superior `braille_top`, con los 13 módulos, se procesó con OpenLane 1.1.1 y el PDK SkyWater SKY130 (celdas `sky130_fd_sc_hd`), en un contenedor de Docker dentro de una máquina virtual con Ubuntu. El flujo tiene 44 pasos: síntesis, planeación de área, colocación, árbol de reloj, ruteo, generación del GDSII y verificaciones finales (XOR entre KLayout y Magic, DRC, LVS y antenas). La síntesis física se hizo solo para evaluar la viabilidad, no como propuesta de fabricación.

Configuración (`docs/openlane/reportes/config.json`):

```json
{
    "DESIGN_NAME": "braille_top",
    "VERILOG_FILES": "dir::src/*",
    "CLOCK_PORT": "CLOCK_50",
    "CLOCK_PERIOD": 20,
    "FP_SIZING": "relative",
    "FP_CORE_UTIL": 35,
    "PL_TARGET_DENSITY": 0.45
}
```

| Verificación o métrica | Resultado |
|---|---|
| Flujo | Completo (44 pasos) |
| DRC con Magic | 0 violaciones |
| DRC con KLayout | 0 violaciones |
| XOR entre KLayout y Magic | Sin diferencias |
| LVS | Limpio (4126 nets) |
| Antenas | 2 violaciones de pin y 2 de net |
| Setup y hold | Sin violaciones (WNS = 0, TNS = 0) |
| Periodo de reloj | 20 ns (50 MHz) |
| Área del dado | 0.1185 mm² |
| Área del núcleo | 106 902.5 µm² |
| Utilización final | 41.86 % |
| Celdas después de la síntesis | 3299 |
| Celdas totales (con relleno, decap y tap) | 13 320 |
| Longitud de cable | 98 308 µm |
| Vías | 26 250 |

De las 13 320 celdas, solo 3299 son de la lógica; el resto son celdas de relleno, desacoplo y tap. La utilización final (41.86 %) queda un poco arriba del 35 % pedido porque la herramienta agrega celdas durante la optimización y el árbol de reloj.

Para una fabricación real faltaría:

- Corregir las violaciones de antena, con diodos o cambiando el ruteo.
- Revisar la advertencia de máximo fanout en la esquina típica.
- Usar un archivo de restricciones de tiempo propio, porque el de OpenLane por defecto no considera los retardos de entradas y salidas.

| Layout en Magic | Acercamiento |
|---|---|
| ![Layout completo](docs/openlane/layout_completo.jpeg) | ![Layout con zoom](docs/openlane/layout_zoom.jpeg) |

Final del flujo (XOR, LVS, DRC y antenas):

![Flujo completo](docs/openlane/flujo_completo.jpeg)

Reporte de manufacturabilidad y métricas:

![Reporte de manufacturabilidad](docs/openlane/reporte_manufacturalidad.jpeg)

![Métricas](docs/openlane/metricas.jpeg)

Otras evidencias:

- Configuración del diseño en OpenLane: [`docs/openlane/config.json.png`](docs/openlane/config.json.png).
- Archivos fuente dentro del contenedor: [`docs/openlane/src_archivos.png`](docs/openlane/src_archivos.png).
- Entorno de trabajo: [`docs/openlane/vm_ubuntu.png`](docs/openlane/vm_ubuntu.png).
- Reportes originales: [`docs/openlane/reportes/`](docs/openlane/reportes).

## Análisis de costos

Precios tomados de fabricantes y distribuidores autorizados, convertidos con el tipo de cambio FIX de Banxico del 3 de diciembre de 2026 (19.6772 pesos por dólar).

| Componente | Cantidad | Precio unitario (USD) | Subtotal (MXN) |
|---|---|---|---|
| Tarjeta DE10-Lite (precio académico) | 1 | 55.00 | 1 082.25 |
| Microservomotor TowerPro de 9 g | 6 | 5.95 | 702.48 |
| Módulo USB a serial FT232RL | 1 | 22.95 | 451.59 |
| Botones táctiles de 12 mm (paquete de 15) | 1 | 5.95 | 117.08 |
| Resistencias de 10 kΩ, 1/4 W | 10 | 0.02 | 3.94 |
| Protoboard de 830 puntos | 1 | 5.95 | 117.08 |
| Cables de conexión (paquete de 40) | 2 | 3.95 | 155.45 |
| **Total del hardware** | | | **2 629.86** |

Notas sobre el costo:

- La DE10-Lite representa casi el 41 % del costo y los servos el 27 %.
- Quartus Prime Lite, Active-HDL Student Edition, OpenLane y SKY130 son gratuitos.
- MATLAB (Student Suite) cuesta 119 dólares al año, unos 2 341.59 pesos; con la licencia el total llega a unos 4 971 pesos, aunque la UDLAP la provee a sus alumnos.
- No se incluyen la fuente de 5 V (del laboratorio), la computadora, el envío ni los impuestos de importación.

## Limitaciones y trabajo futuro

Limitaciones:

- La celda es mucho más grande que una celda Braille estándar: sirve para practicar y demostrar, pero no para leer con la yema de un solo dedo.
- Solo se muestra una letra a la vez.
- El sistema depende de MATLAB y de una fuente externa.
- No se hicieron pruebas con personas que lean Braille.
- Las tablas solo incluyen letras, ñ y espacio.

Trabajo futuro:

- Rediseñar la celda con actuadores más pequeños o un mecanismo que respete la separación estándar de los puntos, y agregar más celdas.
- Pasar la interfaz a Python, que es gratuito, por ejemplo con pyserial.
- Hacer el sistema portátil con baterías recargables y una conexión inalámbrica como Bluetooth.
- Probar con usuarios reales.
- Ampliar las tablas con números y signos.

## Estructura del repositorio

```
.
├── README.md
├── *.v                     Módulos Verilog del diseño (13)
├── matlab                  Interfaz gráfica de MATLAB (braille_gui)
└── docs
    ├── prototipo           Fotos del prototipo, la celda y el teclado
    ├── quartus             Capturas del Pin Planner
    ├── matlab              Capturas de la interfaz en cada modo
    ├── simulaciones        Capturas de las simulaciones en Active-HDL
    └── openlane            Evidencia del flujo de OpenLane
        └── reportes        config.json, manufacturability.rpt, metrics.csv
```

## Autores

- Karla Abigaíl Hernández Rodríguez ([@KarlaAHer](https://github.com/KarlaAHer))
- Jorge Alberto Rocher Reyes

Universidad de las Américas Puebla (UDLAP), Laboratorio de Sistemas Embebidos, 30 de noviembre de 2026.
