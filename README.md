# ContabilizaProyecto

Proyecto principal de Contabiliza. Contiene los sub-proyectos como submódulos de Git.

## Clonación

```bash
git clone --recurse-submodules https://github.com/Cobies/ContabilizaProyecto.git
```

Si ya clonaste sin submodules:

```bash
git submodule update --init --recursive
```

## Estructura

| Sub-proyecto | Descripción | Repo |
| --- | --- | --- |
| `FRONTEND/ContabilizaFrontendAngular21/` | Frontend web (Angular 21 + Bun) | [Cobies/ContabilizaFrontendAngular21](https://github.com/Cobies/ContabilizaFrontendAngular21) |
| `FRONTEND/contabiliza_flutter_appv2/` | App Flutter v2 / experimentación | [Cobies/contabiliza_flutter_appv2](https://github.com/Cobies/contabiliza_flutter_appv2) |
| `FRONTEND/ContabilizaFlutter/contabiliza_flutter/` | App Flutter principal | [Cobies/contabiliza_flutter](https://github.com/Cobies/contabiliza_flutter) |

Cada sub-proyecto es un repositorio Git independiente (clonado automáticamente al hacer `git clone --recurse-submodules`).

## Documentación

- `odd/` — ODD (Organic Driven Development) docs and task tracking