# Actividad 2 — Programación y visualización de Universal Robots (UR3e) mediante ROS 2

Laboratorio N.º 2 de Robótica — Ingeniería Civil Mecánica, Universidad de Talca.

Programas creados en el Teach Pendant virtual (PolyScope 5.26.3, URSim UR3e) y visualizados en RViz con `ur_robot_driver` (ROS 2 Jazzy).

| Programa | Punto | Contenido |
|---|---|---|
| `secuencia_3` | 3 | Movimientos articulares (MoveJ): Inicio → P1 → P2 → P3 → P4 → Inicio, 60 °/s |
| `secuencia_4` | 4 | Movimientos lineales (MoveL) Inicio → P1 → P2 → P3 y articulares (MoveJ) P3 → P4 → Inicio |
| `secuencia_6` | 6 | Copia de `secuencia_3` con la velocidad articular reducida a 30 °/s (mismas posiciones) |
| `rutina_final` | 7 | Rutina combinada: aproximación (MoveJ), bajada lineal (MoveL), operación simulada (Wait 2 s), retirada lineal (MoveL) y regreso a Inicio (MoveJ) |

Programas auxiliares creados durante el desarrollo:

| Programa | Contenido |
|---|---|
| `prueba1` | Primera prueba de programación en PolyScope: MoveJ entre dos posiciones (P1 → P2) |
| `rutina_final_sin_wait` | Versión de `rutina_final` sin el nodo Wait (copia de reserva del punto 7) |

Archivos de cada programa:
- `.urp`: programa de PolyScope (se abre en el Teach Pendant con **Open... → Program**).
- `.script`: el programa traducido a URScript, generado por PolyScope.
- `.txt`: resumen del árbol del programa.

Para usarlos en URSim, copiar los `.urp` a la carpeta de programas del simulador (`~/.ursim/e-series/ur3e/programs/`).
