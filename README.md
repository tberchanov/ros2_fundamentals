# ROS 2 Fundamentals: labs on ROS 2 Jazzy and Gazebo Harmonic

Labs on ROS 2 fundamentals: SLAM and localization with an EKF, slam_toolbox
and AMCL, a custom URDF robot, lidar and IMU noise modeling and validation
against ground truth, wheel odometry, Gazebo sensors and
bridges, and pub/sub nodes in Python and C++. All labs run in a Dockerized
ROS 2 Jazzy workspace (Ubuntu 24.04) with GUI passthrough for Gazebo, RViz
and rqt.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="#slam-and-localization-ekf-slam_toolbox-and-amcl-lab-3"><img src="docs/images/lab03-map-graph.png" alt="RViz: the map and the pose graph after one loop" width="100%"></a><br>
      <sub>SLAM map and pose graph (Lab 3)</sub>
    </td>
    <td align="center" width="33%">
      <a href="#slam-and-localization-ekf-slam_toolbox-and-amcl-lab-3"><img src="docs/images/lab03-amcl.png" alt="AMCL particle clouds along the loop" width="100%"></a><br>
      <sub>AMCL on the saved map (Lab 3)</sub>
    </td>
    <td align="center" width="33%">
      <a href="#custom-robot-lidar-imu-and-sensor-noise-lab-2"><img src="docs/images/lab02-rviz.png" alt="RViz: custom robot with TF and /odom arrows" width="100%"></a><br>
      <sub>Custom URDF robot (Lab 2)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="#custom-robot-lidar-imu-and-sensor-noise-lab-2"><img src="docs/images/lab02-gz-scan.png" alt="Gazebo: lidar rays hit the walls" width="100%"></a><br>
      <sub>Lidar with sensor noise (Lab 2)</sub>
    </td>
    <td align="center" width="33%">
      <a href="#wheel-odometry-husky-driven-from-ros-2-lab-1"><img src="ros2_ws/src/wheel_odometry/docs/gazebo_husky.png" alt="Gazebo: Husky robot" width="100%"></a><br>
      <sub>Husky wheel odometry (Lab 1)</sub>
    </td>
    <td align="center" width="33%">
      <a href="#gazebo-falling-box--sensor-bridge"><img src="docs/images/gazebo-falling-box.png" alt="Gazebo: falling box with barometer" width="100%"></a><br>
      <sub>Gazebo sensor bridge</sub>
    </td>
  </tr>
</table>

## Clone

This repository has two git submodules: `ros2_ws/src/lab-02-custom-robot-tberchanov`
and `ros2_ws/src/lab-03-slam-integration-tberchanov`. Clone the repository and the
submodules with one command:

```bash
git clone --recurse-submodules git@github.com:tberchanov/ros2_fundamentals.git
```

If you cloned without `--recurse-submodules`, the submodule directories are
empty. To get the submodule code, run:

```bash
git submodule update --init --recursive
```

To make `git pull` also update the submodule, set this option one time:

```bash
git config submodule.recurse true
```

> [!NOTE]
> Run the commands in the lab sections inside the container, in `/ros2_ws`.
> To start the container and build the workspace, see [Quick start](#quick-start).

## SLAM and localization: EKF, slam_toolbox and AMCL (Lab 3)

The Husky drives one scripted loop around an island in a 14 × 10 m room.
`robot_localization` fuses the wheel odometry with the gyroscope, slam_toolbox
maps the room, and AMCL localizes on the saved map. Each estimate is recorded
in a rosbag and compared with the ground truth by ATE.

```bash
ros2 launch slam_integration slam.launch.py ekf_config:=ekf_vxvy.yaml            # map the room
ros2 launch slam_integration slam_localize.launch.py ekf_config:=ekf_vxvy.yaml   # AMCL on the saved map
```

<img src="docs/images/lab03-map-graph.png" alt="RViz: the map and the pose graph after one loop around the island" width="700">

The map and the pose graph of slam_toolbox after one loop.

<img src="docs/images/lab03-odom-ekf-truth.png" alt="RViz: blue true path is a rectangle, red /odom and green EKF paths cut through the island" width="700">

One loop. Blue is the truth, red is the wheel odometry, green is the EKF. The
wheels slip in each turn, so `/odom` sees each 90° corner as about 108°, and
its path cuts through the island.

<img src="docs/images/lab03-ate-paths.png" alt="Paths of /odom, the EKF and slam_toolbox against the truth for three EKF configurations" width="900">

The same loop with three EKF configurations. slam_toolbox stays on the truth
with raw odometry (left) and with fused velocity (right). With fused x, y
(middle), the position and the heading do not agree, the scan matcher fails,
and the map breaks.

<img src="docs/images/lab03-amcl.png" alt="AMCL particle clouds and their weighted means along the loop; error and sigma over time" width="900">

AMCL on the saved map: the particle clouds along the loop, and the error over
time. The error peaks just before each corner, where only the far walls fix
the position along the side.

Key results (ATE, one loop):

- **Wheel odometry:** 2.97 m. The heading is 78° off at the end of the loop.
- **EKF:** 2.96 m with x, y from `/odom` (the filter copies the position), and
  0.89 m with vx, vy (the position follows the gyroscope heading).
- **slam_toolbox:** 0.04 m with raw odometry or vx, vy; 1.64 m with x, y.
- **AMCL:** 0.11 m on the saved map.

The full report, with all the measurements and the run instructions, is in
the [lab repository](https://github.com/Autonomous-Intelligence-Group/lab-03-slam-integration-tberchanov#report).

## Custom robot: lidar, IMU and sensor noise (Lab 2)

A differential-drive robot is built from scratch in URDF. It has a
`gpu_lidar` (360 rays, 10 Hz) and an IMU (100 Hz). Gazebo adds Gaussian noise
to the lidar, with σ from a real datasheet (Hokuyo URG-04LX-UG01). Two C++
nodes measure the noise and the gyroscope drift against ground truth from
`/odom_gt`.

```bash
ros2 launch custom_robot_lab robot.launch.py
```

<img src="docs/images/lab02-rviz.png" alt="RViz: the robot with TF axes and a ring of /odom arrows from a turn" width="700">

The robot in RViz with its TF frames. The red arrows are `/odom` poses while
the robot turns in place.

<p>
  <img src="docs/images/lab02-rviz-scan.png" alt="RViz: the lidar scan on the four walls" width="49%">
  <img src="docs/images/lab02-gz-scan.png" alt="Gazebo: lidar rays from the robot hit the walls" width="49%">
</p>

The lidar scan in RViz (left) and the lidar rays in Gazebo (right).

<img src="docs/images/lab02-noise-levels.png" alt="Box plots of the forward-ray range for σ 0, 0.01, 0.025, 0.05 and 0.1 m" width="700">

Readings of the forward lidar ray for five noise levels, 500 scans each. The
spread increases with σ. The median stays at the true distance, 2.0 m.

<p>
  <img src="docs/images/lab02-scan-no-noise.png" alt="RViz: walls as thin lines, no noise" width="49%">
  <img src="docs/images/lab02-scan-noise.png" alt="RViz: walls as wider bands, noise σ 0.01 m" width="49%">
</p>

30 scans on top of each other, without noise (left) and with σ = 0.01 m
(right). With noise, each wall is a band of approximately 6 cm (±3σ).

Key results:

- **Lidar noise:** the measured σ is 0.0101 m for a set σ of 0.01 m (+1 %),
  from 500 readings. The mean error is −0.5 mm, less than one standard error.
- **Gyroscope drift:** with a bias of 0.01 rad/s, the integrated yaw drifts
  34.4° in 60 s while the robot does not move. The measured drift is 0.13 %
  from the prediction b·t.
- **Thin pole:** the lidar loses a 3 cm pole at 1.93 m. The ray-gap model
  gives 1.71 m (+13 %). A probable cause is a small yaw error of the robot.

The full report, with all the measurements and the run instructions, is in
the [lab repository](https://github.com/Autonomous-Intelligence-Group/lab-02-custom-robot-tberchanov#report).

## Wheel odometry: Husky driven from ROS 2 (Lab 1)

A Clearpath Husky from Gazebo Fuel has a diff-drive plugin. `/cmd_vel` and
`/odom` are bridged to ROS 2. A C++ node, `odom_processor`, writes the
odometry to a CSV file. You can drive the robot with the keyboard
(`teleop_twist_keyboard`) or with `ros2 topic pub`.

```bash
ros2 launch wheel_odometry wheel_odometry.launch.py run:=keyboard   # keyboard_odom.csv, keyboard_truth.csv
ros2 run teleop_twist_keyboard teleop_twist_keyboard   # second terminal
```

<p>
  <img src="ros2_ws/src/wheel_odometry/docs/gazebo_husky.png" alt="Gazebo Sim: Husky on the ground plane" width="49%">
  <img src="ros2_ws/src/wheel_odometry/docs/rviz_odometry.png" alt="RViz: /odom arrows tracing the scripted 2 m square" width="49%">
</p>

The Husky in Gazebo (left) and the `/odom` poses of the scripted 2 m square in
RViz (right).

<img src="ros2_ws/src/wheel_odometry/docs/odom_vs_truth_sq.png" alt="Odometry vs ground truth for the scripted 2 m square: path, error, x and y over time" width="700">

The scripted 2 m square. Wheel odometry (`/odom`) shows a square, but the
true path from the simulator is different. The position error increases at
each turn, to approximately 2.3 m at the end.

The scripted drive and the full run instructions are in
[`ros2_ws/src/wheel_odometry/README.md`](ros2_ws/src/wheel_odometry/README.md).

## Gazebo falling box + sensor bridge

A box with a barometer sensor falls in a Gazebo Harmonic world.
`ros_gz_bridge` sends the air pressure and altimeter readings to ROS 2
topics. A `sensor_logger` node subscribes to these topics and writes the
readings to the log.

```bash
ros2 launch gazebo_falling_box falling_box.launch.py
```

<p>
  <img src="docs/images/gazebo-falling-box.png" alt="Gazebo: falling box with barometer/altimeter sensor" width="49%">
  <img src="docs/images/rqt-graph-sensor-bridge.png" alt="rqt_graph: ros_gz_bridge to sensor_logger" width="49%">
</p>

The falling box in Gazebo (left) and the node graph in `rqt_graph` (right).

## Minimal publisher/subscriber

Two nodes send and receive a string message on one topic. There is one
version in Python and one in C++.

Python:

```bash
ros2 run ros2_fundamentals_examples py_minimal_publisher.py
ros2 run ros2_fundamentals_examples py_minimal_subscriber.py
# or both at once:
./src/ros2_fundamentals_examples/scripts/minimal_py_pub_sub_launch.sh
```

<img src="docs/images/rqt-graph-py-pubsub.png" alt="rqt_graph: Python minimal publisher/subscriber" width="600">

C++:

```bash
ros2 run ros2_fundamentals_examples cpp_minimal_publisher
ros2 run ros2_fundamentals_examples cpp_minimal_subscriber
# or both at once:
./src/ros2_fundamentals_examples/scripts/minimal_cpp_pub_sub_launch.sh
```

<img src="docs/images/rqt-graph-cpp-pubsub.png" alt="rqt_graph: C++ minimal publisher/subscriber" width="600">

## Quick start

The container user gets the same UID and GID as your host user. Thus, the
files that the container writes in `ros2_ws/` have the correct owner. Docker
Compose reads these values from a `.env` file. Make this file one time:

```bash
cd $HOME/Projects/ros2_fundamentals          # make sure it matches your local path
printf 'UID=%s\nGID=%s\n' "$(id -u)" "$(id -g)" > .env
```

Then build and start the container, and open a shell in it:

```bash
docker compose build
docker compose up -d
docker compose exec ros2 bash
```

In the container, build the workspace:

```bash
cd /ros2_ws
colcon build
source install/setup.bash
```

### Aliases

Optional host aliases:

```bash
alias docker-ros-build="cd ${HOME}/Projects/ros2_fundamentals && docker compose build"
alias docker-ros-up="cd ${HOME}/Projects/ros2_fundamentals && docker compose up -d"
alias docker-ros-bash="cd ${HOME}/Projects/ros2_fundamentals && docker compose up -d && docker compose exec ros2 bash"
```

For aliases in the container, use `docker/utils.sh`. The image contains this
file, and `~/.bashrc` loads it in each interactive shell. Add your ROS 2
aliases and functions to it, for example `alias build='colcon build'`. Then
run `docker compose build` again to apply the changes.

## Layout

```
.
├── docker-compose.yml
├── docker/                       # Dockerfile, entrypoint, shell aliases
├── docs/images/                  # screenshots for this README
└── ros2_ws/
    └── src/
        ├── lab-03-slam-integration-tberchanov/  # git submodule (Lab 3)
        │   ├── slam_integration/            # world, EKF, slam_toolbox, AMCL, ATE scripts
        │   ├── bags/                        # rosbags of each run
        │   └── media/                       # report plots and screenshots
        ├── lab-02-custom-robot-tberchanov/  # git submodule (Lab 2)
        │   ├── custom_robot_lab/            # URDF robot, lidar + IMU, noise nodes
        │   └── media/                       # report plots, screenshots, CSV data
        ├── wheel_odometry/               # Husky diff-drive + /odom → CSV (Lab 1)
        ├── gazebo_falling_box/           # Gazebo sim + sensor bridge
        └── ros2_fundamentals_examples/   # minimal pub/sub (Python + C++)
```

`ros2_ws/` is bind-mounted into the container. Thus, `build/`, `install/` and
`log/` stay on the host when the container stops. The entrypoint loads
`/opt/ros/jazzy/setup.bash` automatically. After you run `colcon build`, it
also loads `install/setup.bash`.

## Change the submodule

The submodule is a separate repository. The parent repository records only
the commit that the submodule points to. Thus, you must commit in two
repositories, in this sequence:

1. Commit and push in the submodule:

   ```bash
   cd ros2_ws/src/lab-02-custom-robot-tberchanov
   git switch main            # after a clone, the submodule is on a detached HEAD
   # make your changes
   git add .
   git commit -m "Your message"
   git push
   ```

2. Commit the new submodule pointer in the parent repository:

   ```bash
   cd ../../..                # back to the repository root
   git add ros2_ws/src/lab-02-custom-robot-tberchanov
   git commit -m "Update lab-02 submodule"
   git push
   ```

Push the submodule first. If you do not, the parent repository points to a
commit that other people cannot get.

To move the submodule to the newest commit on its remote, run
`git submodule update --remote`, then do step 2.
