---
title: "MCP no es para chatbots: cinco servidores sobre infraestructura real"
date: 2026-08-16T11:00:00-03:00
draft: false
author: "Joaquín Gómez"
tags:
  - MCP
  - IA
  - DevOps
  - Integraciones
image: /images/post.jpg
description: "Lo que aprendí construyendo servidores MCP sobre wikis, monitoreo, ticketing, servidores remotos y bases de datos de negocio. Superficie de tools, transporte, y por qué casi todos deberían ser de solo lectura."
toc: true
---

Casi todo lo que se escribe sobre MCP (Model Context Protocol) asume que el objetivo final es un asistente conversacional. En mi caso no fue así ni una sola vez.

Los servidores MCP que construí en el último año fueron sobre sistemas que ya existían y que nadie iba a reemplazar: un wiki corporativo, una plataforma de monitoreo, un sistema de tickets, servidores de aplicaciones Windows y una base de datos de negocio. El objetivo no era chatear con ellos. Era **darle a un agente la capacidad de consultar y operar infraestructura que hasta entonces solo se tocaba a mano**.

Cinco servidores después, estas son las cosas que me hubiera gustado saber al principio.

## Por qué MCP y no simplemente llamar la API

La pregunta es legítima. Si el sistema ya tiene API REST, ¿para qué una capa más?

La respuesta práctica: **MCP mueve el problema de la integración desde el prompt hacia el servidor**. Sin MCP, cada vez que querés que un agente consulte el wiki tenés que explicarle en el prompt qué endpoints hay, qué parámetros aceptan, cómo paginan y qué significa cada campo. Ese contexto compite por espacio con el trabajo real y se desactualiza en silencio.

Con MCP, la descripción de cada herramienta vive junto al código que la implementa. Cuando la API cambia, cambia en un lugar. Y el mismo servidor sirve a cualquier cliente compatible, no a un prompt específico.

La otra razón es menos elegante pero más decisiva: **el control de permisos vive en el servidor**. Podés exponer 47 operaciones de lectura y ninguna de escritura, y esa garantía no depende de que el prompt se comporte.

## Servidor 1 — El wiki: la lección de la superficie de tools

El primero que construí fue sobre un sistema de gestión de conocimiento. Cubrí la API completa: libros, capítulos, páginas, búsqueda, exportación en varios formatos, usuarios, roles y permisos. Terminaron siendo **más de 47 herramientas**.

Funcionaba. Pero fue donde aprendí que *cobertura completa* y *buen diseño* no son lo mismo.

Cuando exponés 47 tools, el modelo tiene que elegir entre 47 opciones en cada paso, y muchas se parecen entre sí. `search_pages`, `search_books`, `search_all` y `search_chapters` son cuatro puertas a lo mismo, y el modelo elige mal más seguido de lo que uno espera. Peor: las descripciones de las tools ocupan contexto *siempre*, se usen o no.

Lo que haría distinto:

- **Agrupar por intención, no por endpoint.** Una tool `search` con un parámetro `scope` en vez de cuatro tools de búsqueda. El endpoint REST es un detalle de implementación, no una unidad de diseño.
- **Escribir las descripciones pensando en la desambiguación**, no en la documentación. La descripción no está para explicar qué hace la tool, está para que el modelo sepa cuándo *no* usarla.
- **Empezar por las 8 operaciones que se usan de verdad** y agregar el resto cuando aparezca la necesidad.

## Transporte: stdio y HTTP resuelven cosas distintas

Este mismo servidor soporta dos transportes, y no es redundancia:

**stdio** es para uso local. El cliente levanta el proceso, se comunica por entrada/salida estándar, y las credenciales viven en variables de entorno. Es lo que querés para desarrollo y para clientes de escritorio.

**HTTP streamable, sin estado** es para uso compartido. Un servidor, muchos usuarios. Y acá está el detalle que importa: **la autenticación se pasa por headers en cada request**, sobreescribiendo la configuración por defecto. Eso permite que la misma instancia sirva a distintas personas contra distintos backends, sin sesiones que mantener y sin credenciales compartidas.

Si vas a exponer un MCP a un equipo, arrancá por HTTP sin estado. Un servidor con estado por sesión es una fuente de problemas de la que no se sale barato.

## Servidor 2 — Monitoreo: solo lectura, sin excepciones

El servidor sobre la plataforma de monitoreo expone métricas, hosts, triggers y alertas. No expone ni una operación de escritura, y eso fue deliberado.

La tentación existe: si el agente puede *ver* que un trigger está mal configurado, ¿por qué no dejarlo corregirlo? Porque el modo de falla es asimétrico. Un agente que lee mal una métrica te da un diagnóstico equivocado y lo corregís en la siguiente pregunta. Un agente que escribe mal una configuración de alertas te deja ciego ante un incidente y no te enterás hasta que pasa.

La regla que saqué: **la escritura tiene que ser una decisión de producto, no una consecuencia de haber envuelto la API completa.**

## Servidor 3 — Administración de servidores remotos: el peligroso

Este es el que más cuidado requirió. Un MCP que se conecta por SSH a servidores Windows para administrar instancias de aplicación, pools de IIS, backups y restauraciones.

Acá sí hay operaciones destructivas, porque el trabajo es precisamente ese. Lo que aprendí:

- **Separar diagnóstico de acción en tools distintas.** `get_pool_status` y `recycle_pool` son dos herramientas, nunca una con un flag. Que la tool que solo lee no pueda escribir *por construcción*.
- **Nombrar las tools destructivas de forma que el nombre sea la advertencia.** `restore_instance_from_backup` es mejor que `restore`.
- **Que las operaciones peligrosas devuelvan el plan antes de ejecutarlo** cuando el sistema lo permite. Un `dry_run` como parámetro por defecto en verdadero es barato de implementar y evita el mal día.
- **Nunca poner credenciales en la definición de la tool.** Van en configuración, y el archivo de configuración va al `.gitignore` con un `.example` versionado al lado.

## Servidor 4 — La base de datos de negocio: diez tools y ninguna escritura

Sobre una aplicación de gestión interna construí un MCP con **diez herramientas de consulta, todas de solo lectura**, expuestas por stdio.

Es el servidor más chico y probablemente el más útil. Permite preguntar cosas de negocio en lenguaje natural — cuántos registros están fuera de plazo, qué responsable tiene más carga asignada, cuál es el tiempo promedio de resolución por categoría — sin abrir un cliente SQL ni escribir un reporte nuevo cada vez que alguien tiene una pregunta distinta.

La decisión de que fuera de solo lectura la tomé al principio y la anoté en el log de decisiones del proyecto. La aplicación ya tiene su propia interfaz para escribir, con validaciones de negocio, auditoría y control de permisos. Un MCP que escriba directo a la base saltea todo eso. **El MCP es una ventana, no una puerta trasera.**

## Servidor 5 — Una instancia por fuente, no una tool multi-tenant

El último patrón, y el que menos esperaba que fuera a funcionar tan bien.

Tenía que exponer varias bases de grafos, una por cada sistema analizado. La opción obvia era un MCP con un parámetro `database` en cada tool. Terminé haciendo lo contrario: **una instancia del servidor por cada fuente de datos**, cada una en su propio contenedor y su propio puerto.

Es más infraestructura, sí. A cambio:

- El aislamiento es real, no lógico. Una consulta no puede tocar la base equivocada porque no la puede alcanzar.
- Las descripciones de las tools pueden ser específicas del dominio de esa fuente, en vez de genéricas.
- Se agrega o se saca una fuente sin tocar el código del servidor.
- El modelo no gasta razonamiento eligiendo un parámetro que casi siempre se equivoca al principio de la conversación.

Si tus fuentes de datos son pocas y estables, multiplicar instancias es más simple que multiplicar parámetros.

## Las reglas que me quedaron

1. **Solo lectura por defecto.** La escritura se justifica caso por caso, no se hereda de haber envuelto una API.
2. **Diseñá tools por intención, no por endpoint.** La API REST del sistema no es la interfaz correcta para un modelo.
3. **Menos tools, mejor descritas.** Ocho buenas superan a cuarenta y siete completas.
4. **La descripción de la tool es para desambiguar**, no para documentar.
5. **HTTP sin estado con auth por header** si va a usarlo más de una persona.
6. **Las operaciones destructivas se nombran, se separan y se planifican** antes de ejecutarse.
7. **Una instancia por fuente** cuando las fuentes son pocas y bien definidas.

## Lo que sigue

Hay dos temas que me quedaron pendientes y sobre los que quiero escribir por separado: cómo versionar la superficie de tools de un MCP sin romper a los clientes que ya lo usan, y qué significa realmente auditar lo que un agente hizo a través de un MCP cuando el log del sistema de destino solo ve un usuario de servicio.

Ninguno de los dos tiene todavía una respuesta que me convenza.
