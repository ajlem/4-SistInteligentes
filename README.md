# Sistemas Inteligentes

Repositorio con las prácticas de la asignatura **Sistemas Inteligentes** del Grado en Ingeniería Informática (4º curso, 2025-2026).

## Contenido

| Carpeta | Práctica | Entorno | Contenido principal |
|---|---|---|---|
| [`Practica1/`](./Practica1) | Práctica 1 | `Taxi-v3` | Monte Carlo on-policy first-visit, Double Q-learning, animación de la política y n-step SARSA |
| [`Practica2/`](./Practica2) | Práctica 2 | `CartPole-v1`, `Breakout` | DDQN, REINFORCE con línea de base, A2C/PPO con Stable Baselines3 y entrenamiento en Atari |

## Estructura del repositorio

```text
.
├── Practica1/
│   ├── README.md
│   └── Practica_1_sist_inteligentes.ipynb
├── Practica2/
│   ├── README.md
│   └── Practica2.ipynb
└── README.md
```

## Tecnologías y librerías

- Python
- Jupyter Notebook
- Gymnasium
- NumPy
- Matplotlib
- ImageIO
- Stable Baselines3
- Entornos Atari mediante Stable Baselines3 / `ale-py`

## Ejecución

Se recomienda crear un entorno virtual e instalar las dependencias principales:

```bash
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
pip install jupyter gymnasium numpy matplotlib imageio
pip install "stable-baselines3[extra]"
```

Para los ejercicios con Atari puede ser necesario instalar las dependencias adicionales correspondientes (`ale-py` y las ROMs de Atari).

Cada práctica puede ejecutarse abriendo Jupyter Notebook.

## Observaciones

- Los notebooks incluyen las salidas de ejecución y animaciones/gifs generados durante el desarrollo.
- Algunos entrenamientos pueden tardar bastante dependiendo del hardware.