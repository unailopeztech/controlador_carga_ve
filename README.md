# Controlador de carga para vehículo eléctrico (IEC 61851)

Prototipo simplificado del controlador de un punto de carga en modo 3 sobre una **NUCLEO-F411RE**. Genera la señal **Control Pilot (CP)**, detecta el estado del vehículo, limita la corriente ofrecida y gobierna un contactor. Proyecto final de la asignatura *Microcontroladores y diseño con microprocesadores* (Máster en Ingeniería de Sistemas Empotrados, UPV/EHU).

> El prototipo trabaja con señales escaladas a 0–3,3 V. El vehículo se simula con un potenciómetro y el contactor con un relé de baja potencia. **No está pensado para conectarse a la red ni a un vehículo real.**

## Funcionalidades

- **PWM del CP a 1 kHz** (TIM3_CH1). El duty codifica la corriente máxima según IEC 61851-1:
  - 6–51 A: `duty = I / 0,6`
  - 51–80 A: `duty = I / 2,5 + 64`
- **Estados A, B1, B2, C2, D2 y E.** El CP es continuo (sin PWM) en A, B1 y E. El PWM solo se activa cuando el cargador está autorizado (B2, C2, D2).
- **Medida del CP sincronizada con el PWM.** El ADC se dispara por hardware con TIM3_TRGO (OC2REF, canal 2 sin salida).
- **Filtrado por confirmación:** un cambio de estado del vehículo solo se acepta tras 5 muestras consecutivas en el mismo rango (5 ms), para que un pico de ruido no abra el contactor.
- **Contactor** cerrado solo en C2/D2. Se abre al detener la carga, al desconectar el vehículo o con la parada de emergencia, en este último caso desde la propia interrupción.
- **Parada de emergencia** con rearme: la seta tiene que estar liberada y el vehículo desconectado.
- **Reducción de corriente por temperatura** (sensor TMP36): a partir de 50 °C la corriente se limita a 6 A.
- **Interfaz UART**: telemetría cada 500 ms y consigna de corriente desde el PC.
- **Panel web de demostración** (`panel_cargador.html`) que lee la UART desde el navegador.

## Hardware

| Componente | Uso |
|---|---|
| NUCLEO-F411RE | Microcontrolador STM32F411RE a 84 MHz |
| Potenciómetro 10 kΩ | Simula la tensión del CP impuesta por el vehículo |
| TMP36 | Temperatura (alimentado a 3,3 V) |
| 2 pulsadores | Iniciar/detener y parada de emergencia (a GND, pull-up interno) |
| 3 LEDs + resistencias | Indicación de estado |
| Módulo de relé de 5 V (activo a nivel alto) | Simula el contactor (COM–NO) |

### Pines

| Señal | Pin | Arduino | Configuración |
|---|---|---|---|
| CP, salida PWM | PB4 | D5 | TIM3_CH1 (AF2) |
| CP, medida | PA0 | A0 | ADC1_IN0 |
| Temperatura | PA1 | A1 | ADC1_IN1 |
| Iniciar/detener | PA9 | D8 | EXTI9, pull-up, flanco de bajada |
| Parada de emergencia | PA8 | D7 | EXTI8, pull-up, flanco de bajada |
| Contactor (relé) | PA10 | D2 | Salida push-pull, nivel inicial bajo |
| LED verde | PA7 | D11 | Salida push-pull |
| LED azul | PA6 | D12 | Salida push-pull |
| LED rojo | PB6 | D10 | Salida push-pull |
| UART al PC | PA2 / PA3 | — | USART2, 115200 8N1 (puerto virtual del ST-LINK) |

### Periféricos

- **Reloj:** HSI 16 MHz → PLL → 84 MHz. APB1 a 42 MHz (temporizadores a 84 MHz).
- **TIM3:** PSC = 83, ARR = 999 → 1 kHz. Con ARR = 999, CCR1 está en tantos por mil del periodo. CCR1 = 1000 (> ARR) da salida continua. CH2 en modo PWM sin salida; TRGO = OC2REF.
- **ADC1:** 12 bits, disparo externo por TIM3_TRGO, conversión por interrupción. Cada segundo, una conversión se dedica al canal de temperatura.
- **USART2:** recepción byte a byte por interrupción y transmisión por interrupción.

## Estados

Umbrales de la tensión medida en PA0. La escala 3,3 V equivale a 12 V en un cargador real.

| Estado | Tensión del vehículo | Umbral en PA0 | CP | Contactor | LEDs |
|---|---|---|---|---|---|
| A | 12 V (sin vehículo) | > 2,89 V | continuo | abierto | verde |
| B1 | 9 V (conectado) | 2,06 – 2,89 V | continuo | abierto | azul intermitente |
| B2 | 9 V, autorizado | 2,06 – 2,89 V | PWM | abierto | azul intermitente |
| C2 | 6 V (pide carga) | 1,24 – 2,06 V | PWM | **cerrado** | azul fijo |
| D2 | 3 V (pide carga con ventilación) | 0,41 – 1,24 V | PWM | **cerrado** | azul fijo |
| E | emergencia / error | — | continuo | abierto | rojo |

La letra la impone el vehículo; el número (1/2) indica si el cargador ofrece energía. En el firmware son dos variables independientes: `estado` y `autorizado`.

## Interfaz UART

Conexión a 115200 baudios, 8N1. Cada 500 ms la placa envía una línea como esta:

```
I=16 A duty=26% V=1650 mV est=C2  T=22 C
```

Para cambiar la corriente máxima, escribe un número entre 6 y 80 seguido de Enter. Los valores fuera de rango se ignoran.

```bash
picocom -b 115200 --omap crlf /dev/ttyACM0
```

En Linux, el usuario tiene que pertenecer al grupo `dialout` (`sudo usermod -aG dialout $USER` y volver a iniciar sesión).

## Panel de demostración

`panel_cargador.html` muestra el diagrama de estados, la forma de la señal CP, las medidas y el tráfico UART, y permite enviar la consigna de corriente.

1. Ábrelo con **Google Chrome o Chromium**; Firefox no soporta Web Serial.
2. Cierra cualquier otro programa que tenga abierto el puerto.
3. Pulsa **Conectar placa** y elige el puerto del ST-LINK.

El botón **Modo demo** genera datos simulados sin necesidad de la placa.

## Compilación

El repositorio contiene la configuración de CubeMX y los fuentes de usuario, no el proyecto completo de STM32CubeIDE.

1. En STM32CubeIDE: **File → New → STM32 Project from an Existing STM32CubeMX Configuration File** y selecciona `final.ioc`.
2. Genera el código.
3. Sustituye `Core/Src/main.c` y `Core/Src/stm32f4xx_it.c` por los del repositorio, copia `leerADC.c` en `Core/Src/` y `leerADC.h` en `Core/Inc/`.
4. Compila y programa la placa.

## Limitaciones

- CP de 0–3,3 V en lugar de ±12 V: no se puede verificar el diodo del vehículo ni generar el estado F (−12 V).
- No hay detección de corriente de fuga, de soldadura del contactor ni de bloqueo del conector.
- No se miden el Proximity Pilot ni la corriente real.
- No hay comunicación digital (ISO 15118) ni con un sistema central (OCPP).
- La parada de emergencia depende del software; un equipo real la implementa por hardware.

## Referencias

- IEC 61851-1, *Electric vehicle conductive charging system – Part 1: General requirements*.
- STMicroelectronics, RM0383 – *STM32F411xC/E reference manual*.
- STMicroelectronics, UM1724 – *STM32 Nucleo-64 boards user manual*.
- Analog Devices, *TMP35/TMP36/TMP37 Low Voltage Temperature Sensors*, datasheet.

## Autores

Unai López y Ander Amigot · Máster en Ingeniería de Sistemas Empotrados, UPV/EHU, 2026.
