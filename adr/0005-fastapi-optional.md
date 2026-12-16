# ADR-0005 · FastAPI queda fuera del alcance obligatorio

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-12-12 |
| Equipo · célula | Engineering Lead |
| Autores | Engineering Lead |
| Relacionado | Documento de requerimientos de Nexus Global |

## 1. Contexto

Los requerimientos originales mencionan FastAPI. El programa no lo incluye: el stack obligatorio es Java con Spring Boot, Angular, Node.js y PostgreSQL. Agregar un tercer lenguaje de backend al alcance obligatorio quita tiempo a lo que sí se evalúa.

## 2. Opciones consideradas

### Opción A · FastAPI obligatorio

- **A favor:** cumple los requerimientos originales al pie de la letra.
- **En contra:** suma un lenguaje y un framework que el programa no enseña.

### Opción B · FastAPI opcional desde la V1.5

- **A favor:** el alcance obligatorio coincide con lo que se enseña; quien quiera, lo explora más adelante.
- **En contra:** el producto no cubre literalmente lo que decían los requerimientos originales.

## 3. Decisión

Elegimos B. FastAPI no es parte del alcance obligatorio. Desde la V1.5 queda como una capacidad opcional.

## 4. Consecuencias

- **+** El tiempo se concentra en el stack que se enseña y se evalúa.
- **−** Quien quiera usar FastAPI lo hace como trabajo adicional y con su propio ADR.

## 5. Preguntas abiertas

- Ninguna.

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión | Engineering Lead |
