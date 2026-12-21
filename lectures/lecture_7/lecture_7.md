# Resumen: Raspberry Pi Pico Lecture 7 (2025) — Punto Fijo y UART

Resumen detallado de la **Clase 7** del curso de microcontroladores impartido por el profesor V. Hunter Adams. Esta lección aborda la **aritmética de punto fijo**, la **comunicación UART**, las estrategias de **depuración en tiempo real para rutinas de interrupción (ISR)** y los estándares de **documentación técnica**.

---

## 1. Estándares de Documentación e Informes de Laboratorio

* **Audiencia objetivo:** Los informes deben redactarse imaginando que la audiencia es **uno mismo dentro de dos años**. Debe contener el nivel de detalle necesario para recrear el proyecto completo y comprender el proceso de depuración sin recurrir a otras fuentes.
* **Selección del medio adecuado:** La documentación es parte integral del diseño. Las máquinas de estado no deben explicarse únicamente mediante bloques de texto largo, sino con **diagramas de estado explicativos**. De forma similar, las conexiones eléctricas deben ilustrarse mediante **esquemáticos de hardware**.
* **Ubicación del código:** El código fuente extenso y comentado debe incluirse en un **apéndice** al final del reporte.

---

## 2. Aritmética de Punto Fijo (*Fixed-Point Arithmetic*)

### El Problema en el RP2040
El microcontrolador RP2040 (basado en ARM Cortex-M0+) **no incluye una Unidad de Punto Flotante (FPU) por hardware**. Realizar operaciones con tipos de datos `float` requiere emulación por software, lo que consume valiosos ciclos de reloj de la CPU.

### Concepto y Representación `fix15`
* **Definición de tipo:** Bajo el capó, un número en punto fijo es simplemente un entero signado de 32 bits (`signed int`).
* **Formato `fix15`:** Se reposiciona la coma decimal imaginaria reservando **15 bits fraccionarios** y **16 bits enteros** (más el bit de signo).
* **Intercambio (*Trade-off*):** Se sacrifica rango numérico (el entero máximo pasa de $2^{31}-1$ a $2^{15}-1$) a cambio de ganar resolución fraccionaria de hasta $2^{-15}$.

### Operaciones Matemáticas en Punto Fijo
* **Suma y Resta:** Operan directamente mediante el complemento a dos habitual de los enteros (`a + b`), sin requerir ajustes de bits.
* **Multiplicación:** 
  1. Se extienden ambos operandos a enteros de 64 bits (`long long`) para evitar desbordamientos intermedios.
  2. Se realiza la multiplicación binaria.
  3. Se desplaza el resultado **15 bits a la derecha (`>> 15`)** para descartar el infraflujo (*underflow*) fraccionario excedente.
  4. Se convierte el resultado de vuelta a `fix15` (`int32_t`) para descartar el *overflow* superior.
* **Conversión de Tipos:**
  * **Entero a `fix15`:** Desplazamiento a la izquierda de 15 bits (`i << 15`), ejecutado en 1 o 2 ciclos de reloj.
  * **`fix15` a Entero:** Desplazamiento a la derecha de 15 bits (`f >> 15`).
  * **Float a `fix15` / `fix15` a Float:** Requiere multiplicar o dividir por $32768$ ($2^{15}$), lo que involucra operaciones de punto flotante costosas que **deben evitarse dentro de la ISR**.

### Generación de Números Aleatorios y Distribución Gaussiana
* Se pueden generar bits aleatorios usando `rand()` y aplicando máscaras de bits.
* **Teorema del Límite Central:** Sumar múltiples variables aleatorias independientes de cualquier distribución (como la uniforme de `rand()`) da como resultado una variable con **distribución Gaussiana**, técnica clave para el Laboratorio 2 (*Galton Board*).

### Rendimiento Práctico
En la demostración de renderizado del conjunto de Mandelbrot en el RP2040, el núcleo que ejecutó el código en **punto fijo fue aproximadamente 5 veces más rápido** que el núcleo que operó en punto flotante.

---

## 3. Optimizaciones para la ISR de Audio (Laboratorio 1)

* **Límite de tiempo estricto:** A una tasa de muestreo de $50\text{ kHz}$, la rutina de interrupción (ISR) debe completarse en menos de **20 microsegundos** ($\frac{1}{50\,000\text{ s}}$).
* **Precálculo de constantes:**
  * Operaciones como $\frac{2^{32}}{F_s}$ no deben dividirse dentro de la ISR 50,000 veces por segundo. Se deben precalcular una sola vez fuera de la interrupción o asignarse a una variable constante.
  * **Atención a las macros:** Definir `#define MI_CONSTANTE (2^32 / FS)` no elimina la división en tiempo de ejecución, ya que el preprocesador realiza la sustitución de texto simple. Se debe usar una variable instanciada.
* **Generación del *Swoop*:** La función `sin()` de la librería `math.h` excede el límite de $20\,\mu\text{s}$. Se debe utilizar un **segundo sintetizador DDS (acumulador e incremento de fase)** para generar la onda moduladora de frecuencia en lugar de evaluar funciones trigonométricas en C.

---

## 4. Comunicación UART y el Impacto de `printf`

### Protocolo Serie Asíncrono (UART)
* **Conexiones:** Requiere líneas cruzadas $TX \rightarrow RX$, $RX \rightarrow TX$ y una tierra común ($GND$), sin línea de reloj compartida.
* **Estructura de la Trama:** Para enviar 1 carácter ASCII (8 bits de datos), la línea física transmite **10 bits en total**: 1 bit de inicio (*start bit* en BAJO), 8 bits de datos y 1 bit de parada (*stop bit* en ALTO).

### Latencia de Imprimir Texto
* A la velocidad estándar de **115,200 baudios**, la transmisión de un único bit requiere aproximadamente $\frac{1}{115\,200}\text{ s}$.
* Enviar un solo carácter (10 bits) tarda **$86.8\,\mu\text{s}$**.
* **Consecuencia:** Colocar un solo `printf` dentro de una ISR de $50\text{ kHz}$ provoca que el sistema **pierda inmediatamente su límite de tiempo de $20\,\mu\text{s}$**.

### Hardware UART en el RP2040 y Registro de Errores
El RP2040 incluye una memoria **FIFO de recepción de 12 bits de ancho por 32 posiciones de profundidad**. Los 8 bits inferiores contienen el dato y los 4 bits superiores indican estados de error:
1. **Framing Error:** Falta del bit de parada al final de la trama.
2. **Parity Error:** Incoherencia en el bit de paridad de verificación.
3. **Overrun Error:** La FIFO se desborda al recibir datos más rápido de lo que la CPU los procesa.
4. **Break Condition:** La línea $TX$ se mantiene en nivel BAJO por más tiempo del equivalente a un carácter.

### Técnicas de Depuración en Tiempo Real
Para depurar dentro de una ISR sin interrumpir su temporización:
* **Conmutación de pines GPIO (*Toggling*):** Cambiar el estado de un pin GPIO al entrar/salir de la ISR y medir el pulso con un osciloscopio.
* **Depurador por Hardware (SWD):** Inspeccionar variables directamente vía SWD.

---

## 5. Depuración en el Mundo Físico

* **Acoplamiento Capacitivo:** En las *breadboards*, las filas adyacentes pueden actuar como pequeños capacitores. Un acoplamiento capacitivo entre líneas de la *breadboard* puede provocar que el audio se escuche muy suave en el parlante incluso si el cable del DAC está conectado en la fila de al lado sin contacto directo.
