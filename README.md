# NPC AI Behaviours

Proyecto universitario desarrollado en **un día** en **Unity y C#**: enemigos controlados por IA que patrullan, ven, oyen y persiguen al jugador usando **NavMesh** y una **máquina de estados**.

## Comportamiento de los NPC

Cada enemigo (`EnemyAI`) cambia entre tres estados, que implementan la interfaz `IState` (`Enter`, `Update`, `Exit`):

| Estado | Color | Velocidad | Qué hace | Transición |
|---|---|---:|---|---|
| **Patrol** | Azul | 1.5 | Recorre sus waypoints | Ve al jugador → **Chase** · Oye un ruido → **Search** |
| **Chase** | Rojo | 3.5 | Persigue al jugador | El jugador se aleja más de 10 m → **Search** |
| **Search** | Amarillo | 1.5 | Va al punto donde oyó un ruido o perdió al jugador | Lo ve → **Chase** · Pasan 5 s → **Patrol** |

- **Visión**: cono configurable (radio y ángulo) con raycast contra una capa de obstáculos, así que las paredes bloquean la vista.
- **Oído**: el jugador emite un ruido con `Q`; los NPC dentro del radio de escucha van a investigar esa posición.
- **Tipos de patrulla**: `Fixed` (orden fijo), `Random` (waypoint aleatorio) y `Custom` (recorre todos en orden barajado y vuelve a barajar al terminar).
- **Reparto de waypoints**: `PatrolManager` divide los waypoints de la escena entre todos los enemigos automáticamente.
- Feedback visual con el color del cuerpo según el estado y animaciones según la velocidad del agente.

## Controles

| Tecla | Acción |
|---|---|
| `WASD` / flechas | Moverse (relativo a la cámara) |
| `Shift izquierdo` | Correr |
| `Q` | Hacer ruido para atraer a los NPC cercanos |

## Cómo abrirlo

1. Abrir la carpeta del proyecto con **Unity 2022.3.46f1** (o una 2022.3 LTS compatible).
2. Cargar la escena `Assets/Scenes/Demo.unity`.
3. Pulsar Play.

## Scripts

```text
Assets/Scripts/
├── EnemyAI.cs          Controlador del NPC: visión, oído, colores, animación y cambio de estado
├── IState.cs           Interfaz de la máquina de estados
├── PatrolState.cs      Patrulla con modos Fixed / Random / Custom
├── ChaseState.cs       Persecución del jugador
├── SearchState.cs      Búsqueda en la última posición conocida
├── PatrolManager.cs    Reparto de waypoints entre NPC
├── GameManager.cs      Inicializa enemigos y patrullas
├── PlayerController.cs Movimiento en tercera persona con CharacterController
├── NoiseEmitter.cs     Emisión de ruido con OverlapSphere
└── Legacy/             Primera versión de los comportamientos sin máquina de estados
```

## Créditos

Todos los modelos son del Unity Asset Store: *Polygon Character Starter Pack*.
