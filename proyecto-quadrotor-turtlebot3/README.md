# Proyecto final: sistema UAV–UGV para asistencia tras un sismo

📝 [Informe final (PDF)](informe-final.pdf) · 🎞️ [Presentación (PDF)](presentacion.pdf) · [fuente LaTeX](informe-final/) · [Informe de avance](avance/informe-avance.pdf)

**ROS 2 Jazzy · Gazebo Sim (Harmonic) · slam_toolbox · Nav2 · TurtleBot3 burger** — 1 de diciembre de 2026

Tras un sismo, entrar a una estructura dañada pone en riesgo a los rescatistas. La idea es que un **UAV** recorra la estructura con un LiDAR y construya un mapa, y que un **UGV** use ese mapa para llegar solo hasta las personas atrapadas y llevarles suministros mientras llega el rescate.

En simulación se implementaron los dos primeros pasos, adaptando a ROS 2 el trabajo de Aldás López (EPN, 2022), hecho originalmente en ROS Kinetic:

1. **Tarea 1, SLAM con el UAV:** el UAV mapea el escenario con `slam_toolbox` y guarda el mapa (`.pgm` + `.yaml`).
2. **Tarea 2, navegación del UGV:** un TurtleBot3 carga ese mapa, se localiza con AMCL y navega con Nav2 hasta metas puestas en RViz.

```
Gazebo Sim ──ros_gz_bridge──▶ slam_toolbox ──▶ mapa .pgm/.yaml
                                                     │
TurtleBot3 ──ros_gz_bridge──▶ AMCL + Nav2 ◀──────────┘ ◀── meta en RViz2
```

## Resultados

| Escenario | Resultado |
|-----------|-----------|
| **LABERINTO** (15 × 15 m, 27 paredes) | Mapeo **automático** en 289 s simulados y 144,1 m recorridos (la referencia, con teleoperación, tarda 360 s). El mapa `LAB_1` reproduce el plano y conserva las coordenadas del mundo, así que sirvió directamente para Nav2. |
| **CASA** (≈ 13,6 × 13,5 m, 6 habitaciones) | Ruta automática de 158 puntos. En la prueba 2D previa (3 semillas): 191 s, 95,1 m, cobertura del 100 % y 0 colisiones. Mapeo en Gazebo en el video 3. |
| Escenario previo (2 habitaciones) | Validó la cadena Gazebo → bridge → SLAM → mapa guardado (informe de avance). |

<p align="center">
  <img src="informe-final/fig/LAB_1_mapa_pequeno.png" width="45%" alt="Mapa LAB_1 guardado por el UAV">
  <img src="informe-final/fig/ruta_house.png" width="45%" alt="Plano y ruta de la casa">
</p>

### Videos

| # | Contenido | Enlace |
|---|-----------|--------|
| 1 | SLAM con el UAV en el LABERINTO | [Drive](https://drive.google.com/file/d/14GywS3Cef-DRifgDw75yrxoPZssL5tmN/view?usp=drive_link) |
| 2 | Navegación del TurtleBot3 en el LABERINTO con el mapa guardado | [Drive](https://drive.google.com/file/d/1lR7VmFwsgoOF3SPBiKb-1txJYkPwfjG6/view?usp=drive_link) |
| 3 | SLAM con el UAV en la CASA | [Drive](https://drive.google.com/file/d/11fRok-twWzg4FRv0p8ZQnh4-pvgESCPN/view?usp=drive_link) |

## De la referencia (ROS Kinetic) a ROS 2 Jazzy

| Referencia | Esta implementación |
|------------|---------------------|
| Gazebo clásico, mundos `.world` | Gazebo Sim, mundos `.sdf` generados con Python a partir de los planos de la tesis |
| `hector_quadrotor` | UAV simplificado: cuerpo rígido sin gravedad, LiDAR de 360 muestras a 10 Hz, `VelocityControl` + `OdometryPublisher` |
| `hector_mapping` | `slam_toolbox` (`online_async`), sin *scan matching* ni cierre de bucles porque la odometría es exacta |
| Teleoperación con teclado | Teleoperación **y** ruta de cobertura automática con frenado por LiDAR y guardado del mapa al terminar |
| `map_server` + AMCL + `move_base` | `nav2_map_server` + AMCL + Nav2 |
| `MAIN_SLAM2` / `MAIN_AUTO2` | `main_slam2.launch.py` / `main_auto2.launch.py` |

> La ruta automática se planificó sobre el plano conocido (esqueleto del espacio libre); no es exploración a ciegas.

## Problemas y soluciones

| Síntoma | Causa | Solución |
|---------|-------|----------|
| Mapa torcido al teleoperar | `slam_toolbox` corregía una odometría que ya era exacta | `use_scan_matching: false`, `do_loop_closure: false` y mapeo automático |
| Nav2: *Action server is inactive* | Faltaba la TF `map → odom` al arrancar | Arrancar Nav2 con 30 s de retraso o activar los nodos a mano en orden |
| El robot planifica pero no se mueve | `collision_monitor` descartaba el escaneo retrasado (render por software) | `source_timeout: 2.0` y `transform_tolerance: 1.0` |
| Escaneo desalineado, robot perdido | AMCL divergía en la entrada abierta del laberinto | Pose inicial en parámetros y ajuste de partículas y umbrales de AMCL |
| RViz vacío al abrir el SLAM | La vista `TopDownOrthographic` no cargaba | Usar `XYOrbit` |

## Qué falta para la aplicación real

Exploración autónoma por fronteras, detección de personas con cámara (visible o térmica), mapas 3D con escombros, terreno irregular para el UGV y el mecanismo de entrega de suministros. Pendientes del informe: tiempos de las tres pruebas de navegación y la captura real del mapa `HOUSE_1`.

## Contenido de la carpeta

```
proyecto-quadrotor-turtlebot3/
├── informe-final.pdf          ← informe 3 (final)
├── presentacion.pdf
├── informe-final/
│   ├── Informe_UAV_UGV_Sismo.tex
│   └── fig/                   ← mapas, capturas de RViz/Gazebo, rutas
└── avance/
    ├── informe-avance.pdf     ← informe de avance 2
    ├── main.tex
    └── figs/
```

Para recompilar el informe: `cd informe-final && pdflatex Informe_UAV_UGV_Sismo.tex` (dos veces, por el índice).

**Referencia:** E. J. Aldás López, *Control cooperativo de un sistema multi-agente para la resolución de tareas complementarias*, Trabajo de integración curricular, Escuela Politécnica Nacional, Quito, 2022.
