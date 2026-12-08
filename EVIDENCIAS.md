# Evidencias de mi práctica

## Identificación

Nombre/equipo: Leandro Luis Hernandez. Fecha y Python usado: 8/12/2026 version de py 3.12.16 en entorno conda "lab1".

## Comprobaciones reales

| Comando o escenario | Resultado obtenido | Archivo o prueba que lo demuestra |
| Recoger tests sin ejecutarlos: `python -m pytest --collect-only -q`|`12 tests collected`. Son 9 funciones de test; `test_priority_policy` está parametrizada con 4 casos, por eso salen 12. Confirma que Python encuentra el paquete `frc_incidents` y los tests | `tests/test_lab.py` |
| Test de importe negativo antes de implementar: `python -m pytest -q tests/test_lab.py::test_incident_rejects_negative_amount` | `1 failed`. Falla con `NotImplementedError` en `domain.py:33`. El test espera `DomainValidationError` al crear un `Incident` con importe -1, pero `__post_init__` aún no valida nada y siempre lanza `NotImplementedError`. Es un fallo esperado: falta mi implementación | `tests/test_lab.py::test_incident_rejects_negative_amount` |
| Completar tras ejecutar | Pendiente | Pendiente |

## Casos positivos y negativos

Entrada → resultado observado → explicación. Completar con los casos de la guía. En los workflows incluir aprobación y rechazo; en RAG incluir abstención.

## Decisiones y limitaciones

Decisión 1 y motivo: pendiente. Decisión 2 y motivo: pendiente. Limitación: pendiente.

## Ayuda consultada y comprensión

Indicar pistas/documentación/personas y cómo se verificó el resultado. Explicar con palabras propias el recorrido de una entrada.

## Autoevaluación

Una fila por subcriterio de RUBRICA.md: puntos solicitados y evidencia localizable. No confundir el resultado esperado con un resultado ejecutado.
