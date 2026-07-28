# Laboratorio 2 - ISR y Timers (ESP32)

## Universidad del Valle de Guatemala
**Curso:** Electrónica Digital 2  
**Estudiante:** Stephany Mejía

---

## Descripción

Este proyecto implementa dos contadores binarios de 4 bits en un ESP32 utilizando interrupciones externas, temporizadores e interrupciones por hardware. Además, incorpora un comparador con una alarma visual y un sensor capacitivo para reiniciar el contador automático.

---

## Objetivos

- Implementar un contador binario manual mediante interrupciones.
- Implementar un contador binario automático utilizando un temporizador.
- Comparar continuamente ambos contadores.
- Activar una alarma cuando ambos valores coincidan.
- Reiniciar el contador automático mediante un sensor capacitivo.

---

## Funcionalidades

### Parte 1 - Contador Manual

- Contador binario de 4 bits.
- Incremento con el botón **B1**.
- Decremento con el botón **B2**.
- Detección mediante interrupciones externas.
- Anti-rebote utilizando `millis()`.
- Comportamiento circular (0–15).

---

### Parte 2 - Contador Automático

- Contador binario de 4 bits.
- Incremento automático cada **250 ms**.
- Implementado mediante un temporizador del ESP32.
- Comportamiento circular (0–15).

---

### Parte 3 - Comparador y Alarma

- Compara continuamente ambos contadores.
- Cuando ambos valores coinciden:
  - Cambia el estado del LED de alarma.
  - Reinicia el contador automático.
- Evita múltiples detecciones de una misma coincidencia.

---

### Parte 4 - Reset Capacitivo

- Utiliza el sensor táctil **T0 (GPIO 4)**.
- Al detectar un toque:
  - Reinicia el contador automático.
- Evita múltiples reinicios mientras el sensor permanece presionado.

---

## Hardware utilizado

- ESP32
- 8 LEDs
- 2 pulsadores
- 1 LED de alarma
- Sensor capacitivo (GPIO 4)
- Resistencias para los LEDs
- Resistencias pull-down para los botones
- Protoboard y cables de conexión

---

## Distribución de pines

| Componente | GPIO |
|------------|-----:|
| LED Manual 0 | 32 |
| LED Manual 1 | 33 |
| LED Manual 2 | 25 |
| LED Manual 3 | 26 |
| LED Automático 0 | 27 |
| LED Automático 1 | 14 |
| LED Automático 2 | 12 |
| LED Automático 3 | 13 |
| Botón B1 | 34 |
| Botón B2 | 35 |
| LED Alarma | 19 |
| Sensor Capacitivo | 4 |

---

## Tecnologías utilizadas

- ESP32
- PlatformIO
- Visual Studio Code
- Arduino Framework (C++)

---

## Funcionamiento

1. El contador manual cambia mediante los botones B1 y B2.
2. El contador automático incrementa cada 250 ms.
3. Ambos contadores se comparan continuamente.
4. Cuando coinciden:
   - El LED de alarma cambia de estado.
   - El contador automático se reinicia.
5. El sensor capacitivo permite reiniciar el contador automático en cualquier momento.

---
