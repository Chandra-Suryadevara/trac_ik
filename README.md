# TRAC-IK for ROS 2 Humble

A ROS 2 Humble port of [TRAC-IK](https://bitbucket.org/traclabs/trac_ik),
an inverse kinematics solver that outperforms KDL on arms with joint limits.

> **Why this fork exists:** Upstream TRAC-IK ships ROS 2 support for Jazzy,
> Kilted, and Rolling but not Humble. This fork closes that gap for users on
> Ubuntu 22.04 / ROS 2 Humble.

## Base version

Forked from [TRACLabs TRAC-IK](https://bitbucket.org/traclabs/trac_ik) at
tag `2.0.2` (jazzy branch).

## Supported platform

| ROS 2 | Ubuntu | Status |
|-------|--------|--------|
| Humble | 22.04 | ✅ Tested |

Tested with MoveIt 2 on a Fairino FR5 (6-DOF industrial arm), `solve_type: Speed`.

## Installation

```bash
cd ~/your_ws/src
git clone https://github.com/Chandra-Suryadevara/trac_ik.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## Using with MoveIt 2

In your MoveIt config package, edit `config/kinematics.yaml`:

```yaml
your_planning_group:
  kinematics_solver: trac_ik_kinematics_plugin/TRAC_IKKinematicsPlugin
  kinematics_solver_timeout: 0.005
  solve_type: Speed   # or Distance, Manipulation1, Manipulation2
```

Verify it loaded:

```bash
ros2 param get /move_group robot_description_kinematics.your_planning_group.kinematics_solver
# String value is: trac_ik_kinematics_plugin/TRAC_IKKinematicsPlugin
```

## What changed from upstream jazzy

- `trac_ik_kinematics_plugin/include/trac_ik/trac_ik_kinematics_plugin.hpp`: <describe change>

## Known limitations

- Not bloom-released to Humble (install from source)
- <anything else honest>

## Credits

All TRAC-IK algorithmic work is by TRACLabs and contributors to the
[original repo](https://bitbucket.org/traclabs/trac_ik). This fork only
adds Humble build compatibility on top of the 2.0.2 jazzy release.

## License

Same as upstream (see LICENSE.txt).
