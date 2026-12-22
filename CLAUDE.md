# CLAUDE.md

## What this is

CoLI (IROS 2026, "CoLI: A Reproducible Platform for Continuum Robot Learning via
Monolithic 3D Printing and Isomorphic Teleoperation"): a 3D-printed,
tendon-driven continuum robot with nine Dynamixel servos and a leader robot of
the same shape. The follower copies the leader's servo offsets (Eq. 1 of the
paper: `q_f = q_l - q_l0 + q_f0`), so no kinematics are solved. There are no
datasets, policies, kinematic model or tests in the repository.

## Layout

- `CAD/` - STL and Bambu Studio `.3mf` files (robot body, leader and follower
  bases, end effectors, calibration sleeve).
- `Software/Direct_mapping/` - `leader_M288.py` reads the leader at 30 Hz and
  serves offsets as text lines on TCP 127.0.0.1:5005; `Follower_T240.py` turns
  them into goal positions. Ports, baud rates and IDs are constants in the files.
- `Software/Lerobot/` - LeRobot plugins `robot_soft_continum_9` and
  `teleop_soft_continum_9` (Windows only as published: `msvcrt.getch`).

## Run (on the real robot)

`python leader_M288.py`, press a key when the tendons are tight, then
`python Follower_T240.py` and press a key again. Needs `dynamixel_sdk`.

## Docker replication (no robot)

    docker build -t osrr/tangrobot__coli:demo .
    docker run --rm osrr/tangrobot__coli:demo

- `docker/demo/run_demo.py` - runs all checks, prints `[demo] RESULT: PASS|FAIL`.
- `docker/demo/dxl_bus.py` - emulated Protocol 2.0 bus with nine servos on a
  pseudo-terminal, with wire time; the motion model is a simple assumption.
- `docker/demo/teleop.py` - runs the unmodified programs and `lerobot-record`
  on two emulated buses and compares goals and dataset with Eq. 1.
- `docker/demo/geometry.py` - CAD dimensions and constant-curvature workspace.
- `docker/demo/shims/msvcrt.py`, `docker/demo/plugins/*/pyproject.toml` - Linux
  `getch` and the packaging metadata LeRobot needs to find the plugins.

CPU only. Set `DEMO_OUT` to keep logs and the recorded datasets.
