# AIWS Skills

[English](README.md) · **Español**

Ocho Skills de dominio opcionales para agentes de código, en el formato [Agent Skills](https://agentskills.io) (una carpeta con un `SKILL.md` cuyo encabezado lleva `name` y `description`). Salieron de [AIWS](https://github.com/icacerescai/aiws), un sistema liviano para trabajar con agentes, para que AIWS siga siendo chico. También sirven sin él: cualquier agente que lea Agent Skills puede usarlas.

| Skill | Para qué |
|---|---|
| `aiws-development` | Implementar, depurar, revisar y probar cambios de software |
| `aiws-infrastructure` | Operación de servicios, despliegue, confiabilidad y recuperación de incidentes |
| `aiws-cybersecurity` | Modelado de amenazas acotado, revisión de accesos y endurecimiento |
| `data-analysis` | Analítica descriptiva, BI, definiciones de métricas y tableros |
| `data-dictionary` | Diccionarios de datos con evidencia, de origen y transformados |
| `data-engineering` | Pipelines, cargas incrementales, modelos dimensionales y calidad de datos |
| `data-science` | Inferencia estadística, experimentos y modelos predictivos |
| `presentation-design` | Briefs y planes de diapositivas que se construyen como presentaciones editables |

Cada Skill es una carpeta dentro de [`skills/`](skills/). Ninguna concede permisos por sí sola: heredan los permisos, las reglas del repositorio y las aprobaciones humanas del proyecto que las usa.

## Instalación

Copiá las carpetas que quieras al directorio de skills que lee tu agente, por ejemplo `.claude/skills/` (Claude Code) o `.agents/skills/` en un proyecto, o el equivalente a nivel de usuario:

```bash
git clone https://github.com/icacerescai/aiws-skills
cp -r aiws-skills/skills/data-analysis .claude/skills/
```

Las Skills nombran a "AIWS Orchestration" como dueña de la planificación de la misión y de las aprobaciones humanas. Leelo como la Skill de AIWS con ese nombre si usás AIWS, o como las reglas de tu propio proyecto si no.

## Comprobaciones

[`evals/`](evals/) tiene un `validate.py` por Skill (estructura, portabilidad, fixtures y anclas de reglas) y algunas pruebas unitarias. Solo necesitan Python 3 y la biblioteca estándar. Se ejecutan desde la raíz del repositorio:

```bash
python -B evals/data-analysis/validate.py
python -B evals/it-triad/validate.py
```

El CI las corre todas en cada pull request. Son comprobaciones deterministas: no demuestran cómo se comporta un agente.

## Licencia

[MIT](LICENSE).
