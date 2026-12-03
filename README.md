<div align="center">

# 🧠 hermes-skills

### *Skills que enseñan a una IA a explicar como un humano.*

**No hay conceptos difíciles. Solo explicaciones que aún no han encontrado su analogía.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Hermes Agent](https://img.shields.io/badge/Hermes-Agent-blueviolet)](https://hermes-agent.nousresearch.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contribuir)

```
 ┌─────────────────────────────────────────────────────────┐
 │  "Si no puedes explicarlo con un parking de 4 plazas,   │
 │   no lo entiendes tú todavía."                          │
 └─────────────────────────────────────────────────────────┘
```

</div>

---

## ✨ El manifiesto

La mayoría de las IA explican así:

> ❌ *"El semáforo de concurrencia es un primitivo de sincronización que gestiona un contador de permisos para controlar el acceso concurrente a un recurso compartido mediante operaciones atómicas de acquire/release…"*

Y tú te quedas igual que estabas. 😵‍💫

Este repo es lo contrario. Aquí las skills entrenan a un agente para explicar así:

> ✅ *"Imagina un **parking de 4 plazas**. Cada coche (hilo) necesita una plaza para entrar. Si llegan 6 coches, 4 aparcan y 2 **esperan en la puerta** — no se van, no se rechazan. Cuando sale uno, entra el siguiente. Eso es un semáforo."*

**Primero la analogía. Después la técnica. Nunca al revés.**

Creemos que:
- 🎯 **Entender ≠ memorizar términos.** Entender es poder dibujarlo en una servilleta.
- 🅿️ **Todo concepto técnico tiene una analogía física** — parking, fábrica, cocina, receta, papel. Solo hay que encontrarla.
- 🪜 **Si no se entiende, no se repite con más jerga:** se baja un escalón, se cambia la analogía, se cuenta como una historia de *quién-hace-quién*.
- 🔍 **Toda afirmación se respalda con un ejemplo literal** — antes/después, líneas reales, no paráfrasis. Brevedad ≠ esquemático.
- 📄 **Cuando algo se ve, se enseña.** Recortes reales del papel antes de pedir una decisión.

---

## 📦 Las skills

| | Skill | Qué hace |
|---|---|---|
| 🗣️ | **[explain-with-analogies](skills/explain-with-analogies/SKILL.md)** | Explica cualquier concepto técnico con analogías cotidianas paso a paso, diagramas ASCII, ejemplos literales antes/después y cero jerga. Re-explica más simple cuando no se entiende. |

*Esto acaba de empezar. Cada skill nueva es una forma más de hacer que lo complejo se sienta obvio.*

---

## 🎯 El método (lo que hace `explain-with-analogies`)

```
1. 🅿️  Analogía cotidiana primero   →  parking, fábrica, cocina, receta…
2. 🪜  Historia de quién-hace-quién  →  paso a paso, sin jerga
3. 📐  Diagrama ASCII                →  cajas y flechas, "sobre el papel"
4. 🔍  Ejemplo literal ANTES/DESPUÉS →  líneas reales, no paráfrasis
5. 📊  Tabla comparativa             →  si hay métricas, en español
6. ❓  "¿Te cuadra así?"             →  confirmar antes de seguir
```

Y la regla de oro: **si el usuario dice "no lo entiendo", la respuesta NO es más terminología.**
Es una historia más simple. Otra analogía. Un escalón menos de abstracción.

---

## 🚀 Instalar

Estas skills son para **[Hermes Agent](https://hermes-agent.nousresearch.com)**. Copia la skill a tu directorio de skills:

```bash
# clona el repo
git clone https://github.com/engard0/hermes-skills.git

# instala una skill (categoría productivity)
mkdir -p ~/.hermes/skills/productivity
cp -r hermes-skills/skills/explain-with-analogies ~/.hermes/skills/productivity/
```

Hermes la cargará cuando explique conceptos técnicos. También puedes apuntar tu `skills.create_dir` al repo para mantenerlas sincronizadas.

---

## 🧩 Estructura

```
hermes-skills/
├── README.md
└── skills/
    └── explain-with-analogies/
        └── SKILL.md        ← frontmatter YAML + el método
```

Cada skill es un `SKILL.md` autocontenido: un frontmatter con `name` y `description`
(el trigger que ve el índice) y un cuerpo con el procedimiento. Sin dependencias.

---

## 🤝 Contribuir

¿Tienes una analogía que hizo que algo complejo se volviera obvio? ¿Una skill que enseña
a explicar mejor? **PRs bienvenidos.** La única regla: que un humano pueda entenderlo
sin abrir un diccionario.

1. Fork → rama → tu skill en `skills/<nombre>/SKILL.md`.
2. La descripción ≤ 60 caracteres, trigger primero (*"Use when…"*).
3. El cuerpo: el método, con ejemplos literales.

---

## 📜 Licencia

MIT — úsalo, modifícalo, enséñaselo a tu agente.

<div align="center">

---

*Hecho con 🧠 y ☕ para que ninguna explicación vuelva a ser un muro.*

**"La genialidad no es hacer lo complejo. Es hacer que lo complejo parezca simple."**

</div>