# Evidencias de mi práctica

## Identificación

Nombre/equipo: Leandro Luis Hernandez. Fecha y Python usado: 8/12/2026 version de py 3.12.16 en entorno conda "lab1".

## Comprobaciones reales

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |

### Entorno
| Recoger tests sin ejecutarlos: `python -m pytest --collect-only -q`|`12 tests collected`. Son 9 funciones de test; `test_priority_policy` está parametrizada con 4 casos, por eso salen 12. Confirma que Python encuentra el paquete `frc_incidents` y los tests | `tests/test_lab.py` |

### Tarea 1 · Dominio (`Incident` y `Prediction`)
| Test de importe negativo antes de implementar: `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount` | `1 failed`. Falla con `NotImplementedError` en `domain.py:33`. El test espera `DomainValidationError` al crear un `Incident` con importe -1, pero `__post_init__` aún no valida nada y siempre lanza `NotImplementedError`. Es un fallo esperado: falta mi implementación | `tests/test_lab.py::test_incident_rejects_negative_amount` |
| Caso válido: `python -c "from frc_incidents.domain import Incident; print(Incident('FRC-1', 'Descripción suficientemente larga', 100, False))"` | Imprime `Incident(incident_id='FRC-1', description='Descripción suficientemente larga', amount_eur=100, urgent=False)`. El objeto se crea y conserva sus cuatro campos | `src/frc_incidents/domain.py` |
| Test de Prediction antes de implementar: `python -m pytest -q tests/test_lab.py::test_prediction_rejects_invalid_confidence_and_priority` | `1 failed` con `NotImplementedError` en `domain.py:54`. Esperaba `DomainValidationError` para confianza 1.1, pero `Prediction.__post_init__` aún no validaba | `tests/test_lab.py::test_prediction_rejects_invalid_confidence_and_priority` |
| Mismo test después de implementar | `1 passed`. Rechaza confianza 1.1 (el mensaje contiene `confidence`) y prioridad `URGENT` (el mensaje contiene `priority`), tal como exigen los `match=` del test | `src/frc_incidents/domain.py` |
| Comprobación oficial de la Tarea 1: `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount tests/test_lab.py::test_prediction_rejects_invalid_confidence_and_priority` | `2 passed` | `tests/test_lab.py` |

### Tarea 2 · Repositorio CSV
| Antes de implementar: `python -m pytest -q tests/test_lab.py::test_csv_repository_loads_synthetic_incidents tests/test_lab.py::test_csv_repository_rejects_invalid_urgent` | `2 failed`. Los dos fallan con `NotImplementedError` en `repositories.py:29`: `load` aún no estaba implementado | `tests/test_lab.py` |
| Mismos tests después de implementar | `2 passed` | `src/frc_incidents/repositories.py` |
| Manual, dataset real: `python -c "from frc_incidents.repositories import IncidentCsvRepository; print(len(IncidentCsvRepository().load('data/incidents.csv')))"` | `3`. Las tres filas superan las validaciones de `Incident` | `data/incidents.csv` |
| Manual, inspección de objetos (mismo comando imprimiendo cada incidencia) | `amount_eur=850.0`, `urgent=False`, etc. Los textos del CSV se convierten a `float` y `bool` | `data/incidents.csv` |
| Completar tras ejecutar | Pendiente | Pendiente |

## Casos positivos y negativos

Entrada → resultado observado → explicación. Completar con los casos de la guía. En los workflows incluir aprobación y rechazo; en RAG incluir abstención.

### Tarea 1 · Dominio (`Incident` y `Prediction`)
- **Positivo (Incident)** `Incident('FRC-1', 'Descripción suficientemente larga', 100, False)` → objeto creado con sus cuatro campos → cumple todas las invariantes, así que `__post_init__` termina sin lanzar nada.
- **Negativo (Incident):** `Incident('FRC-1', 'Corta', 100, False)` → `DomainValidationError: description no puede tener menos de 10 caracteres` → `'Corta'` tiene 5 caracteres; con importe válido solo falla esta regla.
- **Positivo (Prediction):** `Prediction('INC-1', 'transfer_risk', 0.8, 'HIGH', 'Explicación válida')` → objeto creado con sus cinco campos → confianza dentro de [0, 1] y prioridad permitida.
- **Negativo (Prediction):** confianza `1.1` → `DomainValidationError` con `confidence`; prioridad `URGENT` → `DomainValidationError` con `priority` (casos del test).

### Tarea 2 · Repositorio CSV
- **Límite (importe 0):** fila `FRC-103` con `amount_eur` igual a `0` → `Incident` creado con `amount_eur=0.0` → la regla rechaza solo los negativos, así que 0 es válido.
- **Negativo (urgencia):** CSV con `urgent` igual a `yes` (test `test_csv_repository_rejects_invalid_urgent`) → `ValueError: urgent debe ser true o false` → lo lanza `_as_bool`; `load` no necesita su propio `raise`.

## Decisiones y limitaciones

Decisión 1 y motivo: pendiente. Decisión 2 y motivo: pendiente. Limitación: pendiente.
**Limitación (Prediction)**: la prioridad distingue mayúsculas y minúsculas; `"high"` se rechaza. El contrato exige exactamente `LOW`, `MEDIUM` o `HIGH`.

Decisión 2 y motivo: `load` no repite validaciones. Convierte tipos (`float`, `_as_bool`) y construye cada `Incident`, que aplica sus invariantes en `__post_init__`. Así las reglas viven en un solo sitio (el dominio) y se aplican igual desde el CSV que desde un test.
Limitación 2: un importe no numérico (por ejemplo `abc`) lo rechaza `float()` con `ValueError: could not convert string to float: 'abc'`, un mensaje genérico que no indica la fila ni la columna del CSV.

## Ayuda consultada y comprensión

Indicar pistas/documentación/personas y cómo se verificó el resultado. Explicar con palabras propias el recorrido de una entrada.

El test de `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount` pasaba, aunque el había un error con .len() porque la validacion del improte va antes y corta la ejecución. Descubri que tenia un error con el uso de .len() cuando probe un caso positivo.

## Autoevaluación

Una fila por subcriterio de RUBRICA.md: puntos solicitados y evidencia localizable. No confundir el resultado esperado con un resultado ejecutado.
