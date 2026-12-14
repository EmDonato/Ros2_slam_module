# Mapping with a laser or an RGB-D camera

When the robot returns to a doorway, the local motion estimate may place it
a few centimetres away from its earlier position. SLAM uses the surroundings
to relate the robot's local trajectory to a persistent map.

> [!WARNING]
> The default RTAB-Map mode `reset_mapping` deletes `/data/rtabmap.db` on
> startup. To preserve a database, set `mode` to `mapping` in
> [slam.yaml](config/slam.yaml), rebuild the image and recreate the container
> before starting RTAB-Map. The database lives under the host's `data/` directory.

## Pick one backend

| | SLAM Toolbox | RTAB-Map |
| --- | --- | --- |
| Observations | Laser scans on `/scan` | RGB, aligned depth and camera calibration |
| Motion | TF to `base_footprint` | `/odom` and TF to `base_link` |
| Manager flag | `--slam_toolbox` | `--slam_rtab` |
| Parameters | [Laser](config/slam_toolbox_config.yaml) | [RGB-D](config/slam.yaml) |

Both backends publish `map → odom`. Run only one at a time.

## First laser map

Run from the Open-PiRobot root with STM32 and LiDAR connected.

```bash
./Open-PiRobot.sh create stm32 lidar fusion robot slam --slam_toolbox
docker exec robot-slam bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 topic echo /map --once --field info --qos-durability transient_local'
./Open-PiRobot.sh stop slam robot fusion lidar stm32
```

If the map never arrives, check for regular scans, a connected transform
from `odom` to the laser frame at scan time, and an active SLAM Toolbox
lifecycle node. The [reference](docs/reference.md#jazzy-lifecycle-verification)
includes a hardware-free lifecycle test.

[Technical reference](docs/reference.md) · [Open-PiRobot](https://github.com/EmDonato/Open-PiRobot) · [System architecture](https://github.com/EmDonato/Open-PiRobot/blob/main/docs/architecture.md)
