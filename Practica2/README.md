# Práctica 2: Aprendizaje por refuerzo profundo y Actor-Critic

Práctica de la asignatura **Sistemas Inteligentes** (4º curso, Grado en Ingeniería Informática).

## Descripción

Implementación y entrenamiento de agentes de aprendizaje por refuerzo profundo sobre `CartPole-v1` y `Breakout`.

## Contenido

### `CartPole-v1`

- Implementación de **Double Deep Q-Network (DDQN)**:
  - red online y red target,
  - `ReplayMemoryBuffer`,
  - política ε-greedy,
  - actualización periódica de la red target,
  - bucle de entrenamiento,
  - evaluación de la política mediante recompensa media y desviación típica.
- Implementación de **REINFORCE con línea de base**:
  - red de política,
  - red de valor `V(s)`,
  - entrenamiento conjunto de ambas redes,
  - evaluación sobre episodios de prueba.
- Entrenamiento de un agente **Actor-Critic** con Stable Baselines3 (A2C/PPO):
  - wrapper `Monitor`,
  - `EvalCallback`,
  - guardado del mejor modelo,
  - gráfica de recompensas con `plot_results`,
  - evaluación con `evaluate_policy`,
  - generación de animación/gif de un episodio.

### `Breakout`

- Creación del entorno Atari con `make_atari_env`.
- Configuración de un método Actor-Critic de Stable Baselines3.
- Entrenamiento con `StopTrainingOnRewardThreshold` y `EvalCallback`, con umbral de recompensa de al menos 25 puntos.
- Registro del número de timesteps necesarios para alcanzar el umbral.

## Archivo principal

- `Practica2.ipynb`

## Ejecución

```bash
jupyter notebook Practica2.ipynb
```

Para los ejercicios con Stable Baselines3 y Atari pueden ser necesarias dependencias adicionales:

```bash
pip install "stable-baselines3[extra]"
pip install ale-py
```