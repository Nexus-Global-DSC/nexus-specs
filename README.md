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
├── prd/                                    Los PRD del banco
│   ├── README.md                           Las ocho funcionalidades, células y archivos
│   ├── _plantilla.md                       La plantilla de todo PRD
│   ├── ejemplo-transferir-entre-cuentas.md Un PRD completo de referencia
│   ├── quantum/                            Los 8 PRD de Quantum
│   └── vertex/                             Los 8 PRD de Vertex
├── participantes/                          Tu presentación: tu primer pull request
│   └── _plantilla.md
└── guias/                                  Cómo se trabaja en este repositorio
    ├── como-escribir-un-prd.md
    ├── tu-primer-pull-request.md
    └── revision-de-un-prd.md
```

## Empieza aquí

| Si quieres… | Lee |
|---|---|
| Hacer tu primer pull request | [`guias/tu-primer-pull-request.md`](guias/tu-primer-pull-request.md) |
| Saber qué PRD escribe tu célula y dónde va | [`prd/README.md`](prd/README.md) |
| Escribir un PRD | [`guias/como-escribir-un-prd.md`](guias/como-escribir-un-prd.md) y la [plantilla](prd/_plantilla.md) |
| Ver un PRD terminado | [`prd/ejemplo-transferir-entre-cuentas.md`](prd/ejemplo-transferir-entre-cuentas.md) |
| Revisar el PRD de otra célula | [`guias/revision-de-un-prd.md`](guias/revision-de-un-prd.md) |

## Fase 0 · Antes de escribir código

| Fecha | Sesión | Tema | Resultado |
|---|---|---|---|
| 28 de noviembre | F0·1 | Kickoff e inmersión en el problema | Mapa del dominio del banco |
| 5 de diciembre | F0·2 | Git, docs-as-code y tu primer PRD | PRD por célula y primer pull request de cada persona |
| 12 de diciembre | F0·3 | Revisión cruzada y decisiones escritas | PRD revisados y primeros ADR |
| 19 de diciembre | F0·4 | Release map y acuerdos de trabajo | Sprint 1 planeado y nivelación lanzada |

El sprint 1 empieza el 9 de enero de 2027.

## Reglas del repositorio

- **Nadie escribe directamente en `main`.** Trabaja en una rama y abre un pull request.
- **Un pull request por tema:** tu presentación, o el PRD de tu célula. No mezcles.
- **Nombres de rama:** `presentacion/<tu-usuario>` para tu presentación y `prd/<equipo>-<célula>` para el PRD de tu célula, por ejemplo `prd/quantum-wave`.
- **Integrar exige** una aprobación y todas las conversaciones resueltas.
- **Este repositorio es público.** No escribas correos, teléfonos, documentos de identidad, direcciones ni contraseñas.
