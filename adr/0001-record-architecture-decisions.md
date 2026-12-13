# ADR-0001 · Registramos las decisiones de arquitectura con ADR

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-12-12 |
| Equipo · célula | Engineering Lead |
| Autores | Engineering Lead |
| Relacionado | Criterios transversales de ingeniería del programa |

## 1. Contexto

Quantum y Vertex van a construir el mismo banco durante quince meses, con personas que entran y salen de las células. Muchas decisiones se toman en una llamada o en un chat y después nadie recuerda por qué. El programa exige que las decisiones de arquitectura relevantes queden registradas y que al final se defiendan.

## 2. Opciones consideradas

### Opción A · No escribirlas

- **A favor:** no cuesta tiempo.
- **En contra:** la razón de cada decisión se pierde y se discute otra vez cada vez que alguien nuevo pregunta.

### Opción B · Un documento único de arquitectura

- **A favor:** todo en un solo lugar.
- **En contra:** crece sin orden, se edita encima de lo anterior y no deja ver qué cambió ni cuándo.

### Opción C · Un ADR por decisión, en el repositorio

- **A favor:** cada decisión es corta, tiene su historia y se discute por pull request como cualquier cambio.
- **En contra:** hay que escribir uno cada vez y mantener el índice.

## 3. Decisión

Elegimos C. Cada decisión de arquitectura relevante se escribe como un ADR en `adr/`, con la plantilla [`_template.md`](_template.md), y entra por pull request. Las decisiones que aplican a los dos equipos van numeradas en `adr/` (0001, 0002…). Las de cada equipo van en `adr/quantum/` o `adr/vertex/`. Un ADR aceptado no se edita: si la decisión cambia, se escribe uno nuevo que lo reemplaza.

## 4. Consecuencias

- **+** Cualquiera puede reconstruir por qué el banco está construido así.
- **+** Las decisiones se discuten antes de programar, no después.
- **−** Escribir un ADR toma entre 30 y 60 minutos.
- **−** Hay que decidir qué merece un ADR. Regla: hay opciones reales, cuesta deshacerla y afecta a más de una persona.

## 5. Preguntas abiertas

- Ninguna.

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión, sesión F0·3 | Engineering Lead |
