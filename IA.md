# IA.md — Reporte de Uso de IA

Este archivo lista cada prompt usado con un asistente de IA durante el desarrollo de este
entregable, tal como lo exige el formato de entrega del laboratorio.

- **Herramienta:** Claude

---

### Prompt 1

**Prompt:**

> cual es la sintaxis para un diagrama de contexto?

**Qué hizo la IA:**

Explicó la sintaxis de C4-PlantUML para un diagrama de Nivel 1 (Contexto del Sistema) — el
`!include` de `C4_Context.puml`, `Person(...)`, `System(...)`, `System_Ext(...)`, y `Rel(...)` 

---

### Prompt 2

**Prompt**

> como se escribe un diagrama de container?

**Qué hizo la IA:**

Explicó la sintaxis de C4-PlantUML para un diagrama de Nivel 2 (Contenedor) — el `!include` de
`C4_Container.puml`, `System_Boundary(...) { }`, `Container(...)`, `ContainerDb(...)`,
`ContainerQueue(...)`, y `Rel(...)` 

---

### Prompt 3

**Prompt**

> y de componentes?

**Qué hizo la IA:**

Explicó la sintaxis de C4-PlantUML para un diagrama de Nivel 3 (Componente) — el `!include` de
`C4_Component.puml`, la declaración de elementos externos `Container`/`ContainerDb` como contexto,
`Container_Boundary(...) { }`, `Component(...)`, y `Rel(...)` (incluyendo llamadas en memoria sin
etiqueta de protocolo) 

---