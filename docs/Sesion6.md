---
titulo: Vision 101
fecha: 2-10-2026
autor: "David"
estado: completa
---

# Sesión 7 — Control PID

## Qué debía lograr hoy

1. Objetivos de la Sesión 
Entender los fundamentos de que es control, controlar significa hacer que algo se comporte como tú quieres, aunque haya cambios y disturbios.

Ejemplos muy cotidianos:

El cruise control de un coche que mantiene la velocidad.
Un climatizador que mantiene la temperatura de un cuarto.
Un robot seguidor de línea que se mantiene sobre la línea

En la actividad se tomo un apunte:

![sesion 6](recursos/imgs/Sesion_6.png)

## 1. Conceptos Fundamentales de Control

- **Error ($e(t)$):** Se define como la diferencia en función del tiempo entre el valor deseado (referencia) y el valor medido en la realidad:
  $$\text{Error}(t) = \text{Referencia} - \text{Real}$$

---

## 2. Componentes del Controlador PID en la Práctica

- **$K_p$ (Acción Proporcional):** 
  - Relacionado con la **aceleración** o la respuesta inmediata ante la magnitud actual del error.
  - Entre mayor sea el error, mayor será el impulso inicial del actuador.

- **$K_d$ (Acción Derivativa):** 
  - Funciona como el **freno** del sistema.
  - Evalúa la velocidad de cambio del error para anticiparse y evitar rebotes o sobreimpulsos bruscos.

- **$K_i$ (Acción Integral):** 
  - Representa la **acumulación de error** a lo largo del tiempo.
  - Sirve para verificar si el sistema ya logró llegar a la meta establecida o si mantiene un desfase persistente para empujarlo a cero.

---

## 3. conclusión

En esta sesión aprendí qué es el control y para qué sirve y el por qué es fundamental en la Mecatrónica y la Robótica. Me di cuenta de que se utiliza matemáticas bastante avanzadas —como las acciones proporcional, integral y la parte derivativa ($K_d$), que actúa como freno y anticipación ante los cambios del error—, y creo que es muy bueno tener una idea clara de estos temas. Fue una sesión bastante teórica; aunque realmente no hicimos una actividad o algo dinámico, estuvo bastante interesante y aprendí mucho de la clase.
