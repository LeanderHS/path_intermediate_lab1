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
| Manual, ID vacío: `python -c "from frc_incidents.domain import Incident; Incident(' ', 'Descripción suficientemente larga', 100, False)"` | `DomainValidationError: incident_id no puede estar vacío`. Un ID formado solo por espacios cuenta como vacío gracias a `.strip()` | `src/frc_incidents/domain.py` |
| Manual, inmutabilidad: `python -c "from frc_incidents.domain import Incident; i = Incident('FRC-1', 'Descripción suficientemente larga', 100, False); i.amount_eur = 5"` | `dataclasses.FrozenInstanceError: cannot assign to field 'amount_eur'`: `frozen=True` impide modificar el objeto después de crearlo | `src/frc_incidents/domain.py` |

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

### Tarea 5 · Servicio y JSON

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Primera versión de `classify`: `python -m pytest -q tests/test_lab.py::test_service_returns_explained_prediction` | `1 failed`: `AssertionError`, la explicación decía "prioridad determinó HIGH" y el test busca el fragmento exacto `prioridad HIGH`. Categoría y prioridad ya eran correctas (pasaban los dos primeros `assert`) | `tests/test_lab.py:84` |
| Mismo test con la explicación corregida | `1 passed` | `src/frc_incidents/service.py` |
| Tests de la tarea: `python -m pytest -q tests/test_lab.py::test_service_returns_explained_prediction tests/test_lab.py::test_json_writer_exports_valid_json` | `2 passed` | `tests/test_lab.py` |

### Tarea 6 · CLI de extremo a extremo

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
|---|---|---|
| Suite completa: `python -m pytest -q` | `16 passed`: los 12 casos originales más los 4 límites añadidos en la Tarea 4 | `tests/` |
| CLI: `python -m frc_incidents.cli --training data/training.csv --input data/incidents.csv --output output/predictions.json` | `Procesadas 3 incidencias sintéticas -> output/predictions.json` | `src/frc_incidents/cli.py` |
| Revisión del JSON generado | 3 predicciones con los 5 campos. FRC-101 `card_fraud` / `LOW`; FRC-102 `transfer_risk` / `HIGH`; FRC-103 `kyc_review` / `LOW`. Se conservan identificador, orden del CSV y número de entradas. Cada explicación indica urgencia e importe | `output/predictions.json` (no se versiona: está en `.gitignore`) |
| Validar el JSON: `python -c "import json; print(len(json.load(open('output/predictions.json', encoding='utf-8'))))"` | `3`: el archivo se carga como JSON UTF-8 válido. La carpeta `output/` la crea el writer si no existe | `output/predictions.json` |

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

Decisión 4 y motivo: la explicación muestra los datos que usó la política (`urgente` e importe) pero no repite la regla de umbrales. Así, si cambia un umbral, solo se modifica `PriorityPolicy` y la explicación sigue siendo correcta.

Limitación 1 (Prediction): la prioridad distingue mayúsculas y minúsculas; `"high"` se rechaza. El contrato exige exactamente `LOW`, `MEDIUM` o `HIGH`.

Limitación 2 (CSV): un importe no numérico (por ejemplo `abc`) lo rechaza `float()` con `ValueError: could not convert string to float: 'abc'`, un mensaje genérico que no indica la fila ni la columna del CSV.

Limitación 3 (clasificador): la confianza es el reparto relativo entre las tres categorías, no la probabilidad real de acertar. Con solo 6 ejemplos de entrenamiento (2 por categoría), un valor alto como 0.82 se apoya en muy pocas palabras; la decisión final debe ser humana.

Limitación 4 (evaluación): las tres descripciones de `incidents.csv` son idénticas a ejemplos de `training.csv`, así que las confianzas (0.95–0.98) están infladas: el modelo clasifica frases que ya vio al entrenar. No indican cómo se comportaría con incidencias nuevas; para eso habría que evaluar con datos que no se usaron en el entrenamiento.

Datos y decisión humana: todos los datos del Lab son sintéticos (`incidents.csv` y `training.csv`); no hay clientes reales, secretos ni credenciales. El sistema solo propone categoría y prioridad: no ejecuta ninguna acción bancaria y la decisión final la toma un analista.

## Ayuda consultada y comprensión

Consulté un asistente de IA (Claude) con el repositorio abierto, para entender mejor el esquema completo y comprender por qué algunas salidas de los tests no se comportaban como esperaba. También usé la guía de inicio, la guía del alumno y la rúbrica.

### Cómo verifiqué los resultados

Cada pista la verifiqué ejecutando el test antes y después de los cambios, entendiendo en cada paso el error inicial del test y qué debía modificar para que pasara.

- El test `test_incident_rejects_negative_amount` pasaba aunque había un error con `.len()`, porque la validación del importe va antes y corta la ejecución. Descubrí el error al probar un caso positivo, que recorre todas las validaciones.
- Un error se repetía aunque ya lo había corregido: la traza mostraba el código antiguo porque el archivo no estaba guardado.
- Un `IndentationError` al cargar `conftest.py` venía de tres espacios al inicio de la línea 1 de `repositories.py`; la última línea de la traza indicaba el archivo y la línea reales.

### Conceptos: categoría, prioridad e invariante

**Categoría:** la sugiere el clasificador (`ProvidedNaiveBayesClassifier`) a partir del texto de la descripción. Aprende de los datos de entrenamiento (`training.csv`), formados por pares de texto y categoría. Devuelve una confianza entre 0 y 1 (el reparto relativo entre categorías, ver Limitación 3) y etiqueta cada texto con una categoría: `card_fraud`, `transfer_risk` o `kyc_review`.

**Prioridad:** indica cuándo atender la incidencia. La calcula `PriorityPolicy` con reglas fijas y auditables, usando solo `urgent` y `amount_eur`: `HIGH` si es urgente o el importe es ≥ 10.000; `MEDIUM` si es ≥ 1.000; `LOW` en otro caso. Es independiente de la categoría: dos transferencias de 20 € tienen la misma categoría (`transfer_risk`), pero la urgente es `HIGH` y la no urgente `LOW`.

**Invariante:** es una regla que un dato debe cumplir siempre para que el objeto pueda existir. Por ejemplo, en `Incident` el importe nunca es negativo. Se comprueba en `__post_init__` al crear el objeto; si no se cumple, se lanza `DomainValidationError` y la incidencia no llega al clasificador.

### Recorrido de una entrada (FRC-102) y composición del CLI

La fila de FRC-102 en `incidents.csv` llega como texto. `load` convierte `12500` en `float` y `true` en `True`, y crea un `Incident`, que valida sus invariantes. El servicio pide la categoría al clasificador (`transfer_risk`, 0.95) y la prioridad a la política (`HIGH`, por ser urgente). Construye una `Prediction`, que vuelve a validar, y el writer la serializa en `predictions.json`. Un analista revisa esta propuesta y toma la decisión.

El CLI es quien compone ese recorrido. Lee los argumentos, crea el clasificador con `ProvidedNaiveBayesClassifier().fit(TrainingCsvRepository().load(args.training))` y la política con `PriorityPolicy()`, y se los entrega al servicio, que los usa dentro de `classify` (inyección de dependencias). El CLI solo carga, entrena, inyecta y escribe; las reglas no están en él, así que se pueden reutilizar desde otra entrada, como una API.

### Reflexión: objetos y validación en ML con grandes volúmenes

Además, estuve pensando cómo se usa realmente en producción el potencial de definir clases propias en ciencia de datos y modelos predictivos con mucha cantidad de datos. Hacer pasar un gran volumen de datos por estos contratos y políticas definidos en los objetos es interesante. Aquí me di cuenta de que estas instancias ocupan memoria hasta que se materializan de nuevo en un fichero (serializar). A raíz de ello investigué que, para validar reglas de negocio en grandes volúmenes, se trabaja por columnas con validadores de DataFrame como pandera, en lugar de crear un objeto por fila.

## Autoevaluación

Una fila por subcriterio de RUBRICA.md: puntos solicitados y evidencia localizable. No confundir el resultado esperado con un resultado ejecutado.

| Área/subcriterio | Puntos solicitados | Evidencia |
|---|---:|---|
| Dominio · Incident y Prediction son dataclasses congeladas | 4 | `domain.py` usa `frozen=True`; Tarea 1: ejecución con `FrozenInstanceError` |
| Dominio · Rechaza ID vacío y descripción < 10 | 4 | Tarea 1: manual con ID `' '`; Casos: `'Corta'` |
| Dominio · Rechaza importe negativo | 4 | Tarea 1: test antes/después y manual con -1 |
| Dominio · Rechaza confianza fuera de [0,1] y prioridad desconocida | 3 | Tarea 1: test de `Prediction` (1.1 y `URGENT`) |
| CSV · Carga tres Incident tipados | 5 | Tarea 2: `3` e inspección (`850.0`, `False`) |
| CSV · Valida urgent y convierte false sin bool(cadena) | 5 | Tarea 2: test de `yes`; inspección `urgent=False`; uso de `_as_bool` |
| CSV · Carga pares de entrenamiento y conserva validaciones | 5 | Tarea 3: carga de `training.csv`; Decisión 2 |
| Clasificador · Usa fit y predict sin reimplementar | 5 | Tarea 3: manual `fit` + `predict`; `classifier.py` sin cambios |
| Clasificador · Categoría no vacía y confianza válida | 5 | Tarea 3 y Tarea 5: tests; `Prediction` valida la confianza |
| Política · Urgencia o importe ≥ 10.000 da HIGH | 5 | Tarea 4: casos `(12_000, False)`, `(20, True)`, `(10_000, False)` |
| Política · MEDIUM entre 1.000 y < 10.000; LOW por debajo | 5 | Tarea 4: `8 passed` |
| Política · Demuestra los cuatro límites y urgente con importe bajo | 5 | Tarea 4: límites en `parametrize` + prueba de mutación |
| Servicio · Recibe dependencias y delega | 5 | `classify` en `service.py`; apartado CLI (inyección) |
| Servicio · Conserva identificador, orden y número | 5 | Tarea 6: JSON con FRC-101, 102 y 103 en el orden del CSV, 3 entradas |
| Servicio · Explicación coherente con sus campos | 5 | Tarea 6: cada explicación indica categoría, confianza, prioridad, urgencia e importe; Decisión 4 |
| CLI · Procesa los tres registros desde las rutas indicadas | 5 | Tarea 6: `Procesadas 3 incidencias sintéticas` |
| CLI · JSON UTF-8 válido, todos los campos, carpeta creada | 5 | Tarea 6: `json.load` → `3`; 5 campos; `output/` creada por el writer |
| Pruebas · La suite pasa sin desactivar aserciones | 5 | Tarea 6: `16 passed`; no se borró ni debilitó ningún test |
| Pruebas · Evidencia de límites y rechazo de urgent inválido | 5 | Tarea 4 (límites) y Tarea 2 (`yes`) |
| Comprensión · Categoría frente a prioridad e invariante | 4 | "Conceptos" en Ayuda y comprensión |
| Comprensión · Comandos, resultados reales y ayuda consultada | 3 | Tablas de "Comprobaciones reales"; "Ayuda consultada" |
| Comprensión · Datos sintéticos, limitación y decisión humana | 3 | "Datos y decisión humana" y Limitaciones 1-4 en Decisiones y limitaciones |

Puntuación Solicitada: 100/100. Sin errores críticos: datos sintéticos, sin secretos ni acciones bancarias.