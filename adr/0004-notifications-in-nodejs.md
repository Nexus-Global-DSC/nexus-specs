# ADR-0004 · Las notificaciones las envía un servicio en Node.js

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-12-12 |
| Equipo · célula | Engineering Lead |
| Autores | Engineering Lead |
| Relacionado | Versión V0.9 del release map |

## 1. Contexto

El core del banco se construye en Java con Spring Boot. El programa incorpora Node.js en la versión V0.9 dentro del mismo producto, no como un proyecto aparte. Hay que elegir qué responsabilidad real del banco asume ese servicio.

## 2. Opciones consideradas

### Opción A · Notificaciones

- **A favor:** es una responsabilidad separable del core: reacciona a eventos (retiro confirmado, cuenta bloqueada) y no cambia saldos.
- **En contra:** obliga a integrar dos servicios y a manejar fallas entre ellos.

### Opción B · Reportes

- **A favor:** solo lee datos.
- **En contra:** los reportes necesitan las mismas reglas y datos del core; separarlos duplica lógica.

## 3. Decisión

Elegimos A. Desde la V0.9, un servicio en Node.js envía las notificaciones a partir de los eventos del core. Los reportes se quedan en el core.

## 4. Consecuencias

- **+** Node.js tiene una responsabilidad propia y real dentro del banco.
- **+** Una falla en las notificaciones no detiene un retiro ni una transferencia.
- **−** Hay que definir el contrato entre el core y el servicio, y qué pasa si el servicio no responde.

## 5. Preguntas abiertas

- Ninguna por ahora. Se revisa al llegar a la V0.9.

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión | Engineering Lead |
