# nexus-specs

Los documentos del banco de **Nexus Global · Cohorte 1**. Aquí vive lo que produce la Fase 0 y es el insumo del sprint 1.

## Docs-as-code

Los documentos del banco se tratan como el código: viven en un repositorio, cambian por pull request y guardan su historia.

1. **Un solo lugar para todos:** `nexus-specs`.
2. **Cada cambio lo revisa otra persona.** `main` está protegida: todo entra por pull request con una aprobación.
3. **Queda quién cambió qué, cuándo y por qué.**

## Qué hay aquí

```text
nexus-specs/
├── README.md
├── prd/                                      Los PRD del banco
│   ├── README.md                             Las ocho funcionalidades, células y archivos
│   ├── _template.md                          La plantilla de todo PRD
│   ├── example-transfer-between-accounts.md  Un PRD completo de referencia
│   ├── quantum/                              Los 8 PRD de Quantum
│   └── vertex/                               Los 8 PRD de Vertex
├── adr/                                      Las decisiones de arquitectura
│   ├── README.md                             Las decisiones compartidas y el ADR de cada célula
│   ├── _template.md                          La plantilla de todo ADR
│   ├── 0001-…  0005-…                        Las decisiones compartidas
│   ├── quantum/                              Los 8 ADR de Quantum
│   └── vertex/                               Los 8 ADR de Vertex
└── guides/                                   Cómo se trabaja en este repositorio
    ├── how-to-write-a-prd.md
    ├── git-and-pull-requests.md
    ├── prd-review.md
    └── how-to-write-an-adr.md
```

## Empieza aquí

| Si quieres… | Lee |
|---|---|
| Trabajar con ramas y pull requests en GitHub | [`guides/git-and-pull-requests.md`](guides/git-and-pull-requests.md) |
| Saber qué PRD escribe tu célula y dónde va | [`prd/README.md`](prd/README.md) |
| Escribir un PRD | [`guides/how-to-write-a-prd.md`](guides/how-to-write-a-prd.md) y la [plantilla](prd/_template.md) |
| Ver un PRD terminado | [`prd/example-transfer-between-accounts.md`](prd/example-transfer-between-accounts.md) |
| Revisar el PRD de otra célula | [`guides/prd-review.md`](guides/prd-review.md) |
| Escribir un ADR | [`guides/how-to-write-an-adr.md`](guides/how-to-write-an-adr.md) y la [plantilla](adr/_template.md) |
| Ver un ADR terminado | [`adr/0002-idempotency-key.md`](adr/0002-idempotency-key.md) |
| Saber qué ADR escribe tu célula | [`adr/README.md`](adr/README.md) |

## Fase 0 · Antes de escribir código

| Fecha | Sesión | Tema | Resultado |
|---|---|---|---|
| 28 de noviembre | F0·1 | Kickoff e inmersión en el problema | Mapa del dominio del banco |
| 5 de diciembre | F0·2 | Git, docs-as-code y tu primer PRD | PRD por célula, cada uno en su pull request |
| 12 de diciembre | F0·3 | Revisión cruzada y decisiones escritas | PRD revisados y primeros ADR |
| 19 de diciembre | F0·4 | Release map y acuerdos de trabajo | Sprint 1 planeado y nivelación lanzada |

El sprint 1 empieza el 9 de enero de 2027.

## Reglas del repositorio

- **Nadie escribe directamente en `main`.** Trabaja en una rama y abre un pull request.
- **Un pull request por PRD.** Cada célula trabaja su PRD en una sola rama y un solo pull request.
- **Nombre de rama:** `prd/<team>-<cell>` para el PRD y `adr/<team>-<cell>` para el ADR. Por ejemplo: `prd/quantum-wave` y `adr/quantum-wave`.
- **Carpetas, archivos, ramas, mensajes de commit y títulos de pull request van en inglés.** El contenido de los documentos va en español. El formato de los commits está en [`guides/git-and-pull-requests.md`](guides/git-and-pull-requests.md#mensajes-de-commit).
- **Integrar exige** una aprobación y todas las conversaciones resueltas.
- **Este repositorio es público.** No escribas correos, teléfonos, documentos de identidad, direcciones ni contraseñas.
