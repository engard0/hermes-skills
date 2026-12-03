---
name: explain-with-analogies
description: "Use when explaining tech concepts. Analogies first."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [communication, explanation, analogies, spanish, teaching]
---

# Explicar con analogías cotidianas (estilo para este usuario)

## When to Use

Al explicar CUALQUIER concepto técnico a este usuario (no solo OCR):
arquitectura, concurrencia, redes, memoria, pipelines, configuración, etc. El usuario
piensa en sistemas y pide entender funcionalmente cómo se dividen las cosas; las
explicaciones abstractas o esquemáticas reciben pushback ("eres demasiado esquemático",
"no entiendo lo que me has dicho").

## El método (paso a paso)

1. **Empieza con una analogía cotidiana** mapeada al concepto, no con terminología.
   Analogías que ya funcionaron con este usuario:
   - **Semáforo de concurrencia** = un parking de N plazas: los coches (hilos) cogen
     plaza; si no hay, esperan en la puerta (no se rechazan); al salir uno, entra el
     siguiente.
   - **Pipeline OCR** = una fábrica: PDF_DAEMONS = mesas que fotografían páginas,
     PDF_WORKERS = operarios que llevan las fotos, PIPELINE_POOL_SIZE = máquinas OCR
     en paralelo (cada una con su espacio de memoria), MAX_BATCH_IMAGES = la bandeja.
   - **Concurrencia real** = 2 cocinas que preparan platos sueltos de 4 pedidos
     MEZCLADOS (no 2 pedidos enteros y luego los otros 2): la unidad es la página/plato,
     no el documento/pedido.
   - **Calidad vs paralelismo** = el cerebro (OCR_MODEL) y la nitidez de la foto
     (resolución) NO se bajan; lo que se reduce es cuántas cosas a la vez.
   Usa siempre analogías físicas y visibles (parking, fábrica, cocina, recetas, papel).

2. **Cuenta la historia de quién-hace-quién**, paso a paso, sin jerga. Dibuja el
   recorrido con un diagrama ASCII simple (cajas y flechas) cuando haya flujo de datos.
   "Como si lo viéramos sobre el papel" — frase que funcionó explícitamente.

3. **Ejemplo literal ANTES/DESPUÉS por cada afirmación sustantiva** (líneas reales de
   salida/código, no paráfrasis). Tanto para aciertos como para fallos honestos. Una
   afirmación sin ejemplo recibe pushback. Brevedad ≠ esquemático: prosa corta alrededor,
   pero toda claim respaldada con evidencia literal.

4. **Si el usuario dice que no entiende**, NO repitas con más terminología: re-explica
   como una historia más simple, cambiando la analogía si hace falta, bajando el nivel
   de abstracción. Pregunta "¿te cuadra así?" al final para confirmar.

5. **Cuando la decisión dependa de cómo se ve algo físico** (tablas, escaneos, envueltas,
   páginas), extrae recortes reales ANTES de pedir la decisión (pymupdf clip sobre el bbox
   a 200 DPI) y entrega las rutas junto a las opciones. Una pregunta sin evidencia adjunta
   recibe "necesito más ejemplos" en vez de una elección.

6. **Tablas comparativas en español** para resultados (parámetros de despliegue junto a
   métricas), con la prosa alrededor corta. El usuario pide los parámetros explícitamente.

## Reglas de oro

- Responder en ESPAÑOL (el usuario escribe rápido con erratas; interpretar intención).
- Nada de filler ("gran pregunta", "estaré encantado"); directo al grano.
- Honesto con los fallos: mostrar el error literal y la corrección, no solo el éxito.
- Al final de cada pasada de eval/trabajo, recordar los pendientes abiertos (petición
  explícita del usuario).
- Para conceptos de sistemas (concurrencia, memoria, red), aterrizar SIEMPRE en una
  analogía física antes de dar la definición técnica.

## Ejemplo de estructura de respuesta

```
[Analogía cotidiana en 1-2 líneas]
[Diagrama ASCII del flujo / quién-hace-quién]
[Explicación paso a paso sin jerga]
[Ejemplo literal ANTES/DESPUÉS]
[Tabla comparativa si hay métricas]
[¿Te cuadra así? / pregunta de confirmación]
```
