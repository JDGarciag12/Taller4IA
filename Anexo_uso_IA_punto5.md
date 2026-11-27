# Anexo: Declaración de uso de inteligencia artificial – Punto 5

**Integrantes:** _[Nombre – Código]_ · _[Nombre – Código]_
**Herramienta utilizada:** Claude (Anthropic), modelo Claude Opus 5.5, a través de Claude Code.
**Fecha de uso:** 27 de noviembre de 2026.
**Funciones cubiertas:** `forward_chain` (`algorithms/inference.py`) y `select_action` (`agents/authorization.py`).

## 1. Versión inicial (autoría propia)

La IA no escribió ni modificó estas funciones. Las versiones siguientes son las que el equipo escribió por su cuenta antes de pedir la revisión:

**`algorithms/inference.py` – `forward_chain`**

```python
facts = list(kb.facts)  # copia: kb no se modifica
while True:
    new = []
    # facts no cambia durante la ronda: solo se usan los hechos del inicio.
    for rule in kb.rules:
        for substitution, _ in match_premises(rule.premises, facts):
            conclusion = substitute(rule.conclusion, substitution)
            if conclusion not in facts and conclusion not in new:
                new.append(conclusion)
    if not new:  # punto fijo
        return tuple(facts)
    facts.extend(new)
```

**`agents/authorization.py` – `select_action`**

```python
if atom('Bloqueada', task, slot) in facts:  # el bloqueo tiene prioridad
    return 'suspender'
if atom('Autorizada', task, slot) in facts:
    return 'autorizar'
return 'solicitar_verificacion'
```

## 2. Prompts utilizados

1. «que tiene que hacer el punto 5» (adjuntando el enunciado del taller en PDF)
2. «para ejecutar dependo de otros puntos?»
3. «revisa mi codigo y haz la declaracion informada»

## 3. Sugerencias relevantes de la IA

- **Interpretación del enunciado:** resumió los requisitos del punto 5. `forward_chain` trabaja por rondas con los hechos del inicio de cada ronda, agrega las conclusiones al final de la ronda, no modifica la base y retorna una tupla sin duplicados. `select_action` da prioridad a `suspender`, luego a `autorizar` y por último a `solicitar_verificacion`.
- **Dependencias:** indicó que la ejecución del punto 5 depende de `build_rules` (punto 4) y no de los puntos 1–3 (CSP).
- **Revisión del código:** no encontró errores en `forward_chain` ni en `select_action`, así que no propuso cambios. Señaló que `build_rules` aún no está implementada (lanza `NotImplementedError`) y que, por eso, `python main.py -p 5` todavía no se puede ejecutar desde el proyecto.

## 4. Cambios aceptados, rechazados o adaptados

| Sugerencia | Decisión | Justificación |
|---|---|---|
| Cambios al código de `forward_chain` | No hubo | La revisión no encontró errores. |
| Cambios al código de `select_action` | No hubo | La revisión no encontró errores. |
| Implementar `build_rules` antes de ejecutar el punto 5 | Aceptada como tarea pendiente | El equipo implementará las reglas R1–R5 por su cuenta (punto 4b). |

> Si más adelante se usa IA para `build_rules` u otra función, se debe agregar una sección como esta para esa función.

## 5. Verificación

Como `build_rules` no estaba implementada, la IA probó el código con un script **externo al proyecto**. El script contenía unas reglas R1–R5 temporales, escritas solo para la prueba. Esas reglas **no forman parte del código entregado**. El script cargó los hechos de `layouts/logic/observatorio.json` en cada caso y comprobó lo siguiente:

- `forward_chain` no modifica `kb.facts`, retorna una tupla, conserva los hechos iniciales y no tiene duplicados.
- Resultados para `inspeccion` en la franja `'2'`:

| Caso | Autorización demostrada | Bloqueo demostrado | Acción |
|---|---|---|---|
| autorizacion | Sí | No | autorizar |
| bloqueo | No | Sí | suspender |
| informacion_insuficiente | No | No | solicitar_verificacion |

- Con `Bloqueada` y `Autorizada` presentes a la vez, `select_action` retorna `suspender`. Esto confirma la prioridad del bloqueo.

**Verificación pendiente del equipo:** después de implementar `build_rules`, ejecutar `python main.py -p 5 --case <caso> -t` con los tres casos, comprobar que la tabla coincide y que el primer caso coincide con la derivación manual del punto 4c.

## 6. Comprensión y sustentación

El equipo entiende el funcionamiento de ambas funciones y puede explicarlo en una sustentación:
- Por qué cada ronda usa solo los hechos del inicio (`facts` no cambia dentro del ciclo `for`).
- Cómo `match_premises` garantiza que todas las premisas de una regla compartan la misma sustitución.
- Por qué el algoritmo termina: no hay símbolos de función, así que el número de hechos posibles es finito.
- Por qué no demostrar `Autorizada` no equivale a demostrar `Bloqueada`.
