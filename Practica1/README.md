# Práctica 1: Aprendizaje por refuerzo tabular con `Taxi-v3`

Práctica de la asignatura **Sistemas Inteligentes** (4º curso, Grado en Ingeniería Informática)

## Descripción

Implementación y análisis de distintos algoritmos de aprendizaje por refuerzo sobre el entorno `Taxi-v3` de Gymnasium.

## Contenido

- Descripción del entorno:
  - espacio de observación y de acción,
  - número de estados y acciones,
  - sistema de recompensas,
  - acciones disponibles,
  - condiciones de terminación.
- Implementación de **Monte Carlo on-policy first-visit** para estimar la tabla `Q` y derivar una política óptima.
- Implementación de **Double Q-learning** con dos tablas `Q1` y `Q2`.
- Ejecución de un episodio con la política aprendida y generación de una animación a partir de los frames.
- Implementación de **n-step SARSA** para `n = {1, 2, 4, 6, 8}`:
  - recompensa total por episodio,
  - error TD medio `|δ|` por episodio,
  - suavizado mediante media móvil para las gráficas.

## Archivo principal

- `Practica_1_sist_inteligentes.ipynb`

## Ejecución

```bash
jupyter notebook Practica_1_sist_inteligentes.ipynb
```