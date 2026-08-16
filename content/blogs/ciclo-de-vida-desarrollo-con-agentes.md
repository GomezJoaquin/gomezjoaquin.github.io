---
title: "Cómo estructuré un proyecto real para que lo construya un agente"
date: 2026-08-16T10:00:00-03:00
draft: false
author: "Joaquín Gómez"
tags:
  - IA
  - Agentes
  - Arquitectura
  - Metodología
image: /images/post.jpg
description: "Un ciclo de vida de desarrollo pensado para que un agente de IA mantenga el hilo entre sesiones: fases, unidades de trabajo verticales y un log de decisiones que la máquina puede leer."
toc: true
---

Trabajar con un agente de IA en un proyecto de un día es fácil. Trabajar con uno durante cuatro meses, sobre una aplicación con backend, frontend, base de datos e integraciones externas, es otra cosa completamente distinta.

El problema no es la capacidad del modelo. Es que **cada sesión arranca de cero**. El agente no recuerda por qué elegiste `DateOnly` en lugar de `DateTime` hace seis semanas, ni que ya descartaste un estado intermedio en la máquina de estados porque el cliente lo pidió así. Sin ese contexto, propone lo razonable — que muchas veces es exactamente lo que ya habías decidido no hacer.

La documentación tradicional no resuelve esto. Un README está escrito para que un humano se oriente; un agente necesita algo más parecido a un archivo de configuración: preciso, sin ambigüedad y barato de incluir en cada sesión.

Lo que sigue es la estructura que terminé usando en una aplicación de gestión interna (.NET + React + SQL Server), después de varias iteraciones fallidas.

## Tres fases, tres carpetas

La estructura vive en una carpeta en la raíz del repo, versionada junto al código:

```
proyecto/
├── inception/
│   ├── product.md
│   ├── architecture.md
│   ├── requirements.md
│   └── bugs.md
├── construction/
│   └── bolts/
│       ├── bolt-01/
│       ├── bolt-02/
│       └── ...
├── operations/
├── builder-skills/
└── state.json
```

**Inception** responde *qué* y *por qué*: la visión del producto, los usuarios y sus roles, el stack, las integraciones externas, el modelo de datos. Se escribe una vez y se toca poco.

**Construction** responde *cómo se está construyendo ahora*.

**Operations** responde *cómo se opera en producción*. Voy a ser honesto: en este proyecto quedó prácticamente vacía hasta el final. Volveré sobre eso.

## Bolts, no sprints

La unidad de trabajo no es un sprint. Es lo que terminé llamando un **bolt**: un corte vertical completo del sistema, cerrado por criterios de aceptación en vez de por tiempo.

Un bolt típico se ve así:

```markdown
# Bolt 01: Modelo de datos base + APIs maestras

## Estado: ✅ Completado

## Alcance
- Setup de la solución (Web API + proyecto de frontend)
- Modelo de datos: entidades maestras y su relación N:N
- Migraciones iniciales
- Endpoints CRUD REST
- Componentes de UI para los ABMs
- Datos seed

## Requerimientos cubiertos
- REQ.04, REQ.05

## Criterios de aceptación
- ✅ CRUD completo para las entidades maestras
- ✅ Validación de unicidad de nombres
- ✅ API documentada
- ✅ Pantallas de administración funcionales
- ✅ Compose con hot reload
```

La diferencia con un sprint importa más de lo que parece. Un sprint está acotado por tiempo: si no terminaste, arrastrás. Un bolt está acotado por alcance y **cierra con una lista que el agente puede verificar por sí mismo**. Eso cambia la conversación: en vez de "seguí trabajando en esto", el prompt es "el bolt 3 declara estos cinco criterios, verificá cuáles se cumplen".

También cambia la granularidad correcta. Mis primeros bolts eran demasiado grandes — "todo el módulo transaccional" — y el agente se perdía a mitad de camino. Los que funcionaron fueron los que cabían en dos o tres sesiones de trabajo y tocaban las tres capas: datos, API y UI. Un bolt que solo toca el backend deja la mitad del criterio de aceptación sin poder verificarse.

## El log de decisiones: la pieza que más rindió

De todo lo que probé, esto es lo que más diferencia hizo. Un único archivo `state.json` con el estado del proyecto y — la parte importante — un diccionario de decisiones tomadas:

```json
{
  "phase": "construction",
  "currentBolt": "bolt-07",
  "stack": {
    "backend": ".NET",
    "frontend": "React + TypeScript",
    "database": "SQL Server"
  },
  "bolts": {
    "bolt-01": "complete",
    "bolt-02": "complete",
    "bolt-07": "in-progress"
  },
  "decisions": {
    "timezone": "Se almacena con offset explícito. Reloj inyectable, nunca DateTime.Now directo.",
    "fechas-operativas": "Tipo fecha sin hora. Formato de display: dd/mm/aaaa.",
    "estados": "Tres estados. Sin estado intermedio de cierre — se evaluó y se descartó.",
    "design-system": "Los formularios se componen desde un único módulo de campos. Un solo lugar para cambiar estilos.",
    "campos-redundantes": "Se eliminaron dos campos del modelo local porque se resuelven desde la API externa."
  }
}
```

Tres razones por las que esto funciona mejor que escribirlo en prosa:

1. **Es determinista de leer.** No hay que interpretar párrafos ni decidir qué sección es relevante. El agente lo parsea entero.
2. **Es barato.** Entra completo en el contexto de cada sesión sin competir con el código por espacio.
3. **Registra los descartes.** Esta es la clave. `"Sin estado intermedio de cierre — se evaluó y se descartó"` evita que el agente vuelva a proponerlo, que es exactamente lo que hacía antes de tener el archivo.

La mayoría de las decisiones que anoté no son técnicamente interesantes. Son aburridas y específicas: cómo se formatean las fechas, dónde viven los estilos de formulario, qué campo se resuelve desde dónde. Justamente por eso hay que escribirlas — nadie las recuerda y todas se re-litigan.

**El costo:** el log se pudre si no lo actualizás en el mismo commit que el cambio. Un archivo de decisiones desactualizado es peor que no tenerlo, porque el agente confía en él. Lo traté como parte del diff, no como documentación aparte.

## Skills por dominio

La última pieza son las *builder-skills*: archivos markdown cortos, uno por área, que el agente carga solo cuando la necesita.

```
builder-skills/
├── data-model.md          # convenciones del modelo
├── database-naming.md     # nomenclatura de tablas y columnas
├── frontend-ui.md         # composición de pantallas
├── grids-tables.md        # comportamiento de grillas y edición inline
├── security.md            # autenticación y autorización
└── integration.md         # patrones de consumo de APIs externas
```

La idea es simple: cuando el agente va a tocar una grilla, `grids-tables.md` le dice cómo se comportan las grillas *en este proyecto* — no cómo se comportan las grillas en general. Es conocimiento del proyecto empaquetado en el formato que el agente consume.

Lo que aprendí de estos archivos: **tienen que ser prescriptivos, no descriptivos**. "Las grillas usan paginación del lado del servidor" es una descripción que se desactualiza. "Toda grilla nueva debe usar paginación del lado del servidor; si necesitás cliente, justificalo en el log de decisiones" es una instrucción que se sostiene.

## Lo que no funcionó

Para que esto sirva de algo, las partes que salieron mal:

**`operations/` quedó vacía casi todo el proyecto.** No por descuido conceptual sino porque la fase de construcción consume toda la atención. Cuando llegó el momento de desplegar, la información de infraestructura terminó en otro lado — un directorio de CI/CD separado, con su propio documento de arquitectura. En retrospectiva estaba bien que viviera ahí; la carpeta `operations/` era una casilla que la estructura pedía llenar y el proyecto no necesitaba.

**Los primeros bolts fueron demasiado ambiciosos.** Ver arriba.

**Sobre-documenté al principio.** Los `requirements.md` iniciales tenían un nivel de detalle que nunca se usó. Lo que el agente realmente consultaba una y otra vez era `state.json` y el bolt en curso. Lo demás se leyó dos veces en cuatro meses.

## Si querés probarlo

No hace falta adoptar la estructura entera. Si tuviera que quedarme con una sola cosa, es el **log de decisiones en un archivo estructurado, actualizado en el mismo commit que el cambio**. Es media hora de setup y resuelve el 80% del problema de "el agente propone algo que ya descartamos".

Lo segundo sería los criterios de aceptación explícitos por unidad de trabajo. Convierte "revisá si esto está bien" en algo verificable, que es la diferencia entre un agente que ayuda y uno al que hay que auditarle todo.

El resto — las fases, las skills por dominio — es andamiaje útil pero secundario. Empezá por el archivo de decisiones.
