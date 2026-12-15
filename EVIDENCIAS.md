# Evidencias de mi práctica

## Identificación

Nombre/equipo: Leandro Luis Hernandez. Fecha y Python usado: 8/12/2026 version de py 3.12.16 en entorno conda "lab1".

## Comprobaciones reales

### Entorno

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Recoger tests sin ejecutarlos: `python -m pytest --collect-only -q` | `12 tests collected`. Son 9 funciones de test; `test_priority_policy` está parametrizada con 4 casos, por eso salen 12. Confirma que Python encuentra el paquete `frc_incidents` y los tests | `tests/test_lab.py` |

### Tarea 1 · Dominio (`Incident` y `Prediction`)

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Antes de implementar `Incident`: `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount` | `1 failed` con `NotImplementedError` en `domain.py:33`. El test espera `DomainValidationError` al crear un `Incident` con importe -1, pero `__post_init__` aún no validaba | `tests/test_lab.py::test_incident_rejects_negative_amount` |
| Mismo test después de implementar | `1 passed` | `src/frc_incidents/domain.py` |
| Manual, importe negativo: `python -c "from frc_incidents.domain import Incident; Incident('FRC-1', 'Descripción suficientemente larga', -1, False)"` | `DomainValidationError: amount_eur no puede ser negativo` | `src/frc_incidents/domain.py` |
| Manual, caso válido: `python -c "from frc_incidents.domain import Incident; print(Incident('FRC-1', 'Descripción suficientemente larga', 100, False))"` | Imprime `Incident(incident_id='FRC-1', description='Descripción suficientemente larga', amount_eur=100, urgent=False)`: el objeto conserva sus cuatro campos | `src/frc_incidents/domain.py` |
| Antes de implementar `Prediction`: `python -m pytest -q tests/test_lab.py::test_prediction_rejects_invalid_confidence_and_priority` | `1 failed` con `NotImplementedError` en `domain.py:54` | `tests/test_lab.py::test_prediction_rejects_invalid_confidence_and_priority` |
| Mismo test después de implementar | `1 passed`. Rechaza confianza 1.1 y prioridad `URGENT`; los mensajes contienen `confidence` y `priority`, como exigen los `match=` | `src/frc_incidents/domain.py` |
| Comprobación oficial de la tarea (los dos tests juntos) | `2 passed` | `tests/test_lab.py` |

### Tarea 2 · Repositorio CSV

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Antes de implementar: `python -m pytest -q tests/test_lab.py::test_csv_repository_loads_synthetic_incidents tests/test_lab.py::test_csv_repository_rejects_invalid_urgent` | `2 failed`. Los dos fallan con `NotImplementedError` en `repositories.py:29` | `tests/test_lab.py` |
| Mismos tests después de implementar | `2 passed` | `src/frc_incidents/repositories.py` |
| Manual, dataset real: `python -c "from frc_incidents.repositories import IncidentCsvRepository; print(len(IncidentCsvRepository().load('data/incidents.csv')))"` | `3`. Las tres filas superan las validaciones de `Incident` | `data/incidents.csv` |
| Manual, inspección de objetos (mismo comando imprimiendo cada incidencia) | `amount_eur=850.0`, `urgent=False`, etc. Los textos del CSV se convierten a `float` y `bool` | `data/incidents.csv` |

### Tarea 3 · Clasificador proporcionado

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| `python -m pytest -q tests/test_lab.py::test_classifier_tokenizes_and_predicts` | `1 passed`. No depende de ningún TODO: usa solo componentes proporcionados | `tests/test_lab.py` |
| Manual: cargar `training.csv`, `fit` una vez y `predict('Transferencia internacional sospechosa')` | `('transfer_risk', 0.8184)`: tupla `(str, float)` como exige el `Protocol Classifier` | `src/frc_incidents/classifier.py`, `data/training.csv` |

### Tarea 4 · Política de prioridad

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Antes de implementar: `python -m pytest -q tests/test_lab.py::test_priority_policy` | `4 failed`. Los cuatro casos parametrizados fallan con `NotImplementedError` en `service.py:29` | `tests/test_lab.py::test_priority_policy` |
| Mismo test después de implementar `PriorityPolicy.calculate` | `4 passed` | `src/frc_incidents/service.py` |
| Casos límite añadidos al `parametrize` (999.99, 1.000, 9.999,99 y 10.000) | `8 passed` | `tests/test_lab.py::test_priority_policy` |
| Prueba de mutación: cambio temporal de `>= 1_000` a `> 1_000` | `1 failed, 7 passed`. Falla solo `[1000-False-MEDIUM]` con `assert 'LOW' == 'MEDIUM'`. Cambio deshecho después | `src/frc_incidents/service.py` |

## Casos positivos y negativos

Entrada → resultado observado → explicación.

### Tarea 1 · Dominio (`Incident` y `Prediction`)

- **Positivo (Incident):** `Incident('FRC-1', 'Descripción suficientemente larga', 100, False)` → objeto creado con sus cuatro campos → cumple todas las invariantes, así que `__post_init__` termina sin lanzar nada.
- **Negativo (Incident, importe):** `Incident('FRC-1', 'Descripción suficientemente larga', -1, False)` → `DomainValidationError: amount_eur no puede ser negativo` → la invariante se comprueba en el dominio, así que el dato imposible no llega al clasificador.
- **Negativo (Incident, descripción):** `Incident('FRC-1', 'Corta', 100, False)` → `DomainValidationError: description no puede tener menos de 10 caracteres` → `'Corta'` tiene 5 caracteres; con importe válido solo falla esta regla.
- **Positivo (Prediction):** `Prediction('INC-1', 'transfer_risk', 0.8, 'HIGH', 'Explicación válida')` → objeto creado con sus cinco campos → confianza dentro de [0, 1] y prioridad permitida.
- **Negativo (Prediction):** confianza `1.1` → `DomainValidationError` con `confidence`; prioridad `URGENT` → `DomainValidationError` con `priority` (casos del test).

### Tarea 2 · Repositorio CSV

- **Límite (importe 0):** fila `FRC-103` con `amount_eur` igual a `0` → `Incident` creado con `amount_eur=0.0` → la regla rechaza solo los negativos, así que 0 es válido.
- **Negativo (urgencia):** CSV con `urgent` igual a `yes` (test `test_csv_repository_rejects_invalid_urgent`) → `ValueError: urgent debe ser true o false` → lo lanza `_as_bool`; `load` no necesita su propio `raise`.

### Tarea 4 · Política de prioridad

- **Positivo (urgencia):** importe 20 y `urgent=True` → `HIGH` → la urgencia tiene precedencia sobre el importe.
- **Límites:** 999.99 → `LOW`; 1.000 → `MEDIUM`; 9.999,99 → `MEDIUM`; 10.000 → `HIGH` → los umbrales usan `>=`, así que el valor exacto entra en el nivel superior.

## Decisiones y limitaciones

Decisión 1 y motivo: aplico `.strip()` a la descripción antes de comprobar que tiene al menos 10 caracteres. Así una descripción rellenada con espacios (por ejemplo `"   corta   "`) se rechaza, porque su contenido real tiene menos de 10 caracteres.

Decisión 2 y motivo: `load` no repite validaciones. Convierte tipos (`float`, `_as_bool`) y construye cada `Incident`, que aplica sus invariantes en `__post_init__`. Así las reglas viven en un solo sitio (el dominio) y se aplican igual desde el CSV que desde un test.

Decisión 3 y motivo: añado al test parametrizado los casos límite 999.99, 1.000, 9.999,99 y 10.000. Los casos originales (20, 1.500, 12.000) quedaban lejos de los umbrales y no detectaban un `>` escrito en lugar de `>=`; lo comprobé con una prueba de mutación.

Limitación 1 (Prediction): la prioridad distingue mayúsculas y minúsculas; `"high"` se rechaza. El contrato exige exactamente `LOW`, `MEDIUM` o `HIGH`.

Limitación 2 (CSV): un importe no numérico (por ejemplo `abc`) lo rechaza `float()` con `ValueError: could not convert string to float: 'abc'`, un mensaje genérico que no indica la fila ni la columna del CSV.

Limitación 3 (clasificador): la confianza es el reparto relativo entre las tres categorías, no la probabilidad real de acertar. Con solo 6 ejemplos de entrenamiento (2 por categoría), un valor alto como 0.82 se apoya en muy pocas palabras; la decisión final debe ser humana.

## Ayuda consultada y comprensión

Indicar pistas/documentación/personas y cómo se verificó el resultado. Explicar con palabras propias el recorrido de una entrada.

El test de `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount` pasaba, aunque había un error con .len() porque la validacion del improte va antes y corta la ejecución. Descubri que tenia un error con el uso de .len() cuando probe un caso positivo.

Cada pista la verifique ejecutando el test antes y despues de los cambios aplicados, entiendo a cada paso el error inicial del test y que debía modificar para que pasara.
Tuve que consultar con IA leyendo el repositorio, para entender mejor el esquema completo y comprender porque algunas salidas de los test no se comportaban como quería. 

Ademas estuve pensando como se usa en producción realmente el potencial de usar objetos definidos como clases propios para casos de ciencia de datos y modelos predictivos con mucha cantidad de datos. La idea que supone pasar por estos protocolos o políticas definidas en los objetos, sobre un gran volumen de datos es interesante, aqui mismo me di cuenta como estos instancias de objetos ocupan espacio en memoria hasta que se materializan nuevamente en un fichero (sirializar). A raiz de ello investigue que en orden de validar reglas de negocio en grandes volúmenes se trabaja por columnas, con validadores de dataframe como pandera, en lugar de crear un objeto por fila.

## Autoevaluación

Una fila por subcriterio de RUBRICA.md: puntos solicitados y evidencia localizable. No confundir el resultado esperado con un resultado ejecutado.
