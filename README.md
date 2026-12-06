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
└── guides/                                 Cómo se trabaja en este repositorio
    ├── como-escribir-un-prd.md
    ├── git-y-pull-requests.md
    └── revision-de-un-prd.md
```

## Empieza aquí

| Si quieres… | Lee |
|---|---|
| Trabajar con ramas y pull requests en GitHub | [`guides/git-y-pull-requests.md`](guides/git-y-pull-requests.md) |
| Saber qué PRD escribe tu célula y dónde va | [`prd/README.md`](prd/README.md) |
| Escribir un PRD | [`guides/como-escribir-un-prd.md`](guides/como-escribir-un-prd.md) y la [plantilla](prd/_plantilla.md) |
| Ver un PRD terminado | [`prd/ejemplo-transferir-entre-cuentas.md`](prd/ejemplo-transferir-entre-cuentas.md) |
| Revisar el PRD de otra célula | [`guides/revision-de-un-prd.md`](guides/revision-de-un-prd.md) |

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
- **Nombre de rama:** `prd/<equipo>-<célula>`, por ejemplo `prd/quantum-wave`.
- **Integrar exige** una aprobación y todas las conversaciones resueltas.
- **Este repositorio es público.** No escribas correos, teléfonos, documentos de identidad, direcciones ni contraseñas.
