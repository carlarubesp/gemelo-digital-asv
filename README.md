# Gemelo Digital ASV

> **Estado:** en desarrollo.

TFG sobre un gemelo digital del ASV [BlueBoat](https://bluerobotics.com/store/boat/blueboat/blueboat/), un barco sin tripulación (ASV, vehículo de superficie autónomo). Su fin es ayudar a vigilar con cámara ríos, lagos y puertos, donde puede haber basura o manchas de gasolina.

<div align="center">
  <img src="images/blueboat.png" alt="Modelo 3D del BlueBoat" width="450">
</div>

## Descripción
Un [gemelo digital](https://www.ibm.com/es-es/think/topics/digital-twin) es una simulación de un objeto real que usa datos para reflejar su comportamiento, su rendimiento y sus condiciones. El objetivo es que se parezca lo máximo posible al original.

Por ahora, el BlueBoat se puede meter en el simulador, donde:

- flota y el agua lo frena, con olas o en calma;
- se mueve con sus dos motores, y se pueden llevar varios barcos por separado;
- tiene una cámara, cuya imagen se ve desde ROS 2.

Lo siguiente es poner una mancha en el agua y calcular en qué parte de la imagen debería verse.

## Requisitos
| Componente | Versión |
|---|---|
| Ubuntu | 24.04 |
| ROS 2 | [Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) |
| Gazebo | [Harmonic](https://gazebosim.org/docs/harmonic/install_ubuntu/) |
| [VRX](https://github.com/osrf/vrx) | Rama `jazzy`, commit `7609d1b` (3.1.2 y un cambio más). Va incluido como submódulo |

## Instalación del proyecto

1. Instala ROS 2 y Gazebo con las guías de la tabla. La de Gazebo añade el repositorio del que sale `python3-sdformat14`, en el paso 2.
2. Instala las dependencias:

   ```bash
   sudo apt install ros-dev-tools python3-sdformat14 ros-jazzy-xacro ros-jazzy-ros-gz
   ```

3. Clona el repositorio con sus submódulos (es privado: hace falta una cuenta con acceso):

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

El modelo 3D del BlueBoat (un archivo STL) no está incluido en el repositorio, porque lo facilitó el grupo de investigación. Hay que pedirlo y guardarlo en `models/blueboat/meshes/blueboat_simplificado.stl`. Sin él, el barco flota y se mueve igual, pero no se ve.

## Uso
En cada terminal nueva, desde la raíz del repositorio:

```bash
source install/setup.bash
export GZ_IP=127.0.0.1
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$PWD/models
```

La primera línea hace que ROS 2 encuentre lo que has compilado. La segunda, que las partes de Gazebo se hablen dentro del ordenador, sin salir a la red. La tercera, que Gazebo encuentre el BlueBoat.

### Abrir el mundo y meter el barco
`agua_abierta` es un mundo con agua y olas, sin orillas. La primera vez puede tardar, porque Gazebo descarga algunos modelos.

```bash
gz sim -r $PWD/worlds/agua_abierta.sdf
```

Con el mundo abierto, en otra terminal:

```bash
gz service -s /world/agua_abierta/create --reqtype gz.msgs.EntityFactory --reptype gz.msgs.Boolean --timeout 5000 --req 'sdf_filename: "model://blueboat", name: "blueboat", pose: {position: {x: 0, y: 0, z: -0.2}}'
```

Contesta `data: true`. Para comprobar que flota, mira su posición. El tercer número es la altura, y tiene que quedarse cerca de −0,2 m, subiendo y bajando con las olas:

```bash
gz model -m blueboat -p
```

Para tener otro barco, repite el comando con otro `name` y otra posición.

### Moverlo
Cada motor recibe su empuje en newtons. Con 5 en los dos avanza a 1 m/s:

```bash
for l in left right; do gz topic -t /model/blueboat/joint/${l}_engine_propeller_joint/cmd_thrust -m gz.msgs.Double -p 'data: 5'; done
```

Se queda con la última orden. Para pararlo, lo mismo con `data: 0`.

### Ver la cámara en ROS 2
Busca el nombre de su canal (_topic_) en Gazebo, pásalo a ROS 2 y, en otra terminal, ábrelo:

```bash
gz topic -l | grep cam_sensor/image
```

```bash
ros2 run ros_gz_image image_bridge NOMBRE_DEL_TOPIC
```

```bash
ros2 run rqt_image_view rqt_image_view
```

### Usar el lago de VRX
Es el mundo de ejemplo de VRX, con orillas y con su propio barco, el WAM-V:

```bash
ros2 launch vrx_gz competition.launch.py world:=sydney_regatta
```

Para meter ahí el BlueBoat, en el comando de antes cambia `agua_abierta` por `sydney_regatta` y la posición por `x: -520, y: 170, z: -0.2`.

## Problemas frecuentes
| Síntoma | Solución |
|---|---|
| `Package 'vrx_gz' not found` | Ejecuta `source install/setup.bash` en esa terminal, desde la raíz del repositorio. |
| La ventana de Gazebo se queda colgada | Ejecuta `export GZ_IP=127.0.0.1` antes de lanzar el simulador. |
| No encuentra `model://blueboat` | Ejecuta `export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$PWD/models` desde la raíz del repositorio, antes de lanzar el simulador. |

## Hoja de ruta (enero)
- [x] Modelo visible, con masa, inercia y colisión
- [x] Flotación y freno del agua
- [x] Motores y varios barcos
- [x] Cámara
- [ ] GPS
- [ ] Mancha y `/imagen_mancha`

## Autoría y agradecimientos
La autora de este trabajo soy yo, Carla Rubio Espiñeira, con tutoría de los dos profesores Samuel Yanes Luis y Alejandro Mendoza Barrionuevo, a los que agradezco su implicación y su ayuda. También me gustaría agradecer a la Universidad de Sevilla, la institución en la que estoy estudiando.

## Licencia
VRX tiene licencia [Apache 2.0](https://github.com/osrf/vrx/blob/main/LICENSE). La licencia de mi código todavía está por decidir.
