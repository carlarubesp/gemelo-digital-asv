# Gemelo Digital ASV

> **Estado:** en desarrollo.

TFG sobre un gemelo digital del ASV [BlueBoat](https://bluerobotics.com/store/boat/blueboat/blueboat/). El objetivo principal es identificar basura y manchas de gasolina en entornos hidrológicos.

<div align="center">
  <img src="images/blueboat.png" alt="Modelo 3D del BlueBoat" width="450">
</div>

## Descripción
Un [gemelo digital](https://www.ibm.com/es-es/think/topics/digital-twin) es una simulación de un objeto real que usa datos para reflejar su comportamiento, su rendimiento y sus condiciones. El objetivo es que se parezca lo máximo posible al original.

Este gemelo digital está en desarrollo para asegurar la correcta detección de basura y manchas de gasolina en entornos hidrológicos (ríos, lagos, puertos). Por ahora, el BlueBoat se puede añadir al simulador VRX con sus medidas, su masa, su inercia y sus colisiones. Lo siguiente es que flote y se mueva.

## Requisitos
| Componente | Versión |
|---|---|
| Ubuntu | 24.04 |
| ROS 2 | [Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) |
| Gazebo | [Harmonic](https://gazebosim.org/docs/harmonic/ros_installation/) |
| [VRX](https://github.com/osrf/vrx) | 3.1.2, incluido como submódulo |

## Instalación del proyecto

1. Instala ROS 2 y Gazebo con las guías de la tabla.
2. Instala las dependencias:

   ```bash
   sudo apt install ros-dev-tools python3-sdformat14 ros-jazzy-xacro ros-jazzy-ros-gz
   ```

3. Clona el repositorio con sus submódulos:

   ```bash
   git clone --recurse-submodules https://gitlab.ratatosk.cc/carlarubesp/tfg-gemelo-digital-asv.git
   cd tfg-gemelo-digital-asv
   ```

4. Compila:

   ```bash
   source /opt/ros/jazzy/setup.bash
   colcon build --merge-install
   ```

Si clonaste el repositorio sin submódulos, no hace falta clonarlo de nuevo. Usa este comando:

```bash
git submodule update --init --recursive
```

El modelo 3D del BlueBoat (un archivo STL) no está incluido en el repositorio. Sin él, el barco se carga con su masa y sus colisiones, pero no se ve.

## Uso
En cada terminal nueva, desde la raíz del repositorio:

```bash
source install/setup.bash
export GZ_IP=127.0.0.1
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$PWD/models
```

Lanza el simulador:

```bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

Si todo ha funcionado, se verá el mundo "Sydney International Regatta Centre" con un barco predeterminado. Para añadir nuestro BlueBoat, en otra terminal ejecuta el siguiente comando:

```bash
gz service -s /world/sydney_regatta/create --reqtype gz.msgs.EntityFactory --reptype gz.msgs.Boolean --timeout 5000 --req 'sdf_filename: "model://blueboat", name: "blueboat", pose: {position: {x: -520, y: 170, z: 1}}'
```

## Problemas frecuentes
| Síntoma | Solución |
|---|---|
| `Package 'vrx_gz' not found` | Ejecuta `source install/setup.bash` en esa terminal, desde la raíz del repositorio. |
| La ventana de Gazebo se queda colgada | Ejecuta `export GZ_IP=127.0.0.1` antes de lanzar el simulador. |
| No encuentra `model://blueboat` | Ejecuta `export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$PWD/models` desde la raíz del repositorio, antes de lanzar el simulador. |

## Hoja de ruta (enero)
- [x] Modelo visible, con masa, inercia y colisión
- [ ] Flotación
- [ ] Motores y varios barcos
- [ ] Cámara y GPS
- [ ] Mancha y `/imagen_mancha`

## Autoría y agradecimientos
La autora de este trabajo soy yo, Carla Rubio Espiñeira, con tutoría de los dos profesores Samuel Yanes Luis y Alejandro Mendoza Barrionuevo, a los que agradezco su implicación y su ayuda. También me gustaría agradecer a la Universidad de Sevilla, la institución en la que estoy estudiando.

## Licencia
VRX tiene licencia [Apache 2.0](https://github.com/osrf/vrx/blob/main/LICENSE). La licencia de mi código todavía está por decidir.
