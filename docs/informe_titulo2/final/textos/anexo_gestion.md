El proyecto se organizó en nueve sprints de aproximadamente dos semanas. Los sprints 1 y 2 correspondieron a la fase del anteproyecto (Título I) y los sprints 3 al 9 al Título II.

**Tabla.** Fechas de cada sprint en 2026.

| Sprint | Fechas | Foco principal |
|---|---|---|
| 1 | 17 al 28 de agosto | Alistamiento y pipeline de datos |
| 2 | 31 de agosto al 11 de septiembre | Variables del Maestro y especificación del entorno |
| 3 | 14 al 25 de septiembre | Redes, calibración de Poisson y espacios de Gymnasium |
| 4 | 28 de septiembre al 9 de octubre | PPO, recompensas, calibración y validación de ABIDES |
| 5 | 12 al 23 de octubre | Integración Maestro–Ejecutores, entrenamiento y benchmarks |
| 6 | 26 de octubre al 6 de noviembre | Ajuste de hiperparámetros y primera evaluación |
| 7 | 9 al 20 de noviembre | Evaluación final, comparación estadística y sensibilidad |
| 8 | 23 de noviembre al 4 de diciembre | Redacción del informe |
| 9 | Desde el 7 de diciembre | Conclusiones y defensa |

**Tabla.** Sprints en que se trabajó cada objetivo del Título I.

| Objetivo | Sprints | Cantidad de sprints |
|---|---|---|
| General: sistema de coordinación de agentes con aprendizaje por refuerzo | 1 a 9 | 9 |
| Específico 1: entorno de simulación del libro de órdenes | 3 a 5 | 3 |
| Específico 2: arquitectura jerárquica Maestro–Ejecutores con PPO | 3 a 6 | 4 |
| Específico 3: funciones de recompensa | 4 a 6 | 3 |
| Específico 4: evaluación contra TWAP y VWAP | 5 a 7 | 3 |

La tabla siguiente muestra las tareas planificadas en cada sprint, su responsable según el plan de desarrollo y el capítulo de este informe donde se presenta su resultado.

| Sprint | Tarea | Responsable en el plan | Dónde se informa |
|---|---|---|---|
| 1 y 2 | Alistamiento, pipeline de datos del IPSA (limpieza y variables del Maestro) y especificación del entorno de simulación | Equipo | Capítulo 3 |
| 3 | 2.1.1 Red Actor-Crítico del Maestro | MR | Capítulo 4 |
| 3 | 2.1.2 Redes de los Ejecutores | BF | Capítulo 4 |
| 3 | 2.1.3 Calibración del modelo de Poisson del libro de órdenes | PS | Capítulo 5 |
| 3 | 2.1.4 Formalización de los espacios de estado y acción (Gymnasium) | PS | Capítulo 4 |
| 4 | 2.2.1 Implementación de PPO (objetivo recortado y GAE) | MR | Capítulo 4 |
| 4 | 2.2.2 Función de recompensa del Maestro | MR | Capítulo 4 |
| 4 | 2.2.3 Función de recompensa de los Ejecutores | BF | Capítulo 4 |
| 4 | 2.2.4 Calibración del simulador ABIDES (RMSC04) con datos del IPSA | BF | Capítulos 5 y 6 |
| 4 | 2.2.5 Validación estadística del simulador | PS | Capítulos 5 y 6 |
| 5 | 2.3.1 Integración Maestro–Ejecutores (protocolo CTDE) | MR | Capítulo 5 |
| 5 | 2.3.2 Ciclo de entrenamiento PPO | MR | Capítulos 5 y 6 |
| 5 | 2.3.3 Meta-órdenes de prueba | BF | Capítulo 6 |
| 5 | 2.3.4 Benchmarks TWAP y VWAP | PS | Capítulos 6 y 7 |
| 5 | 2.3.5 Entrenamiento inicial y validación | BF | Capítulo 6 |
| 6 | 3.1.1 Ajuste de hiperparámetros del Maestro | MR | Capítulos 6 y 8 |
| 6 | 3.1.2 Ajuste de hiperparámetros de los Ejecutores | BF | Capítulos 6 y 8 |
| 6 | 3.1.3 Primera evaluación (30 corridas) | PS | Capítulo 8 |
| 6 | 3.1.4 Monitoreo de métricas de entrenamiento | BF | Capítulo 6 |
| 7 | 3.2.1 Evaluación principal (90 corridas) | PS | Capítulos 7 y 8 |
| 7 | 3.2.2 Consolidación de los costos de ejecución | BF | Capítulo 7 |
| 7 | 3.2.3 Comparación estadística | PS | Capítulo 8 |
| 7 | 3.2.4 Análisis de sensibilidad | MR | Capítulos 7 y 8 |
| 8 | 4.1.1 Redacción: diseño e implementación | MR | Capítulos 4 y 5 |
| 8 | 4.1.2 Redacción: entrenamiento y resultados | BF (el capítulo de entrenamiento lo escribió MR) | Capítulos 6 y 7 |
| 8 | 4.1.3 Redacción: discusión y análisis | PS | Capítulo 8 |
| 8 | 4.1.4 Tablas y figuras comparativas | Equipo | Capítulos 6 a 8 |
| 9 | 4.2.1 Conclusiones y trabajo futuro | PS | Capítulo 9 |
| 9 | 4.2.2 Defensa ante la comisión | Equipo | — |

Durante el desarrollo, el equipo redistribuyó algunas tareas según la carga de trabajo. Por ejemplo, las corridas de la evaluación final se repartieron entre los tres integrantes (sección B.2). Cada entrega quedó registrada en el repositorio del proyecto.
