# ADR-0003 · El entorno DEV corre en la máquina de cada participante

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-12-12 |
| Equipo · célula | Engineering Lead |
| Autores | Engineering Lead |
| Relacionado | Ruta de DevOps y nube del programa |

## 1. Contexto

El banco necesita tres entornos: DEV para desarrollar, TEST para probar todo integrado y PROD para la versión demostrable. Son alrededor de cincuenta participantes y el proyecto es formativo: no hay clientes reales ni datos sensibles.

## 2. Opciones consideradas

### Opción A · Los tres entornos en la nube

- **A favor:** todos trabajan sobre lo mismo.
- **En contra:** un entorno de desarrollo por participante en la nube cuesta, y una caída deja a todos sin trabajar.

### Opción B · DEV local, TEST y PROD en la nube

- **A favor:** no cuesta por participante, cada quien aprende a levantar su entorno y puede romperlo sin afectar a nadie.
- **En contra:** cada máquina es distinta y aparecen problemas de «en mi máquina sí funciona».

## 3. Decisión

Elegimos B. DEV corre en la máquina de cada participante. Solo TEST y PROD viven en la nube. Las versiones de las herramientas se publican como referencia, no como requisito estricto.

## 4. Consecuencias

- **+** Sin costo de nube por participante.
- **+** Cada participante aprende a montar y depurar su propio entorno.
- **−** Hay diferencias entre máquinas; TEST es donde se comprueba que todo funciona junto.
- **−** La nivelación tiene que cubrir la instalación del entorno local.

## 5. Preguntas abiertas

- ¿Qué proveedor de nube se usa para TEST y PROD? Lo decide el Engineering Lead.

## 6. Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-12-12 | Primera versión | Engineering Lead |
