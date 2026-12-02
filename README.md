# MavROS-Python

Python code to fly one or more PX4 quadrotors from a ground computer through ROS and
[mavros](https://github.com/mavlink/mavros). Each drone runs a trajectory-tracking controller
on the computer, which sends attitude and thrust commands in offboard mode. A small window with
buttons controls the whole team: arm, take off, hover, hand over to the controller, land.

Built at ISR (Instituto Superior Técnico) for flight experiments in the lab's indoor arena at
Taguspark, both with real drones (positioned by motion capture) and with drones simulated in
PX4 SITL.

## Requirements

- ROS 1 Noetic (the code is Python 3) with `mavros`, `mavros_msgs` and `topic_tools`.
- For real drones: `vrpn_client_ros` with an `arena.launch` file for your motion-capture
  system. The drone `N` is tracked as rigid body `droneN`.
- Python packages: `numpy`, `scipy`, `tkinter`.
- For simulation: PX4 SITL running (for example Gazebo), with drone `N` on the default ports
  14540 + N − 1 / 14580 + N − 1.

## Quick start

1. Start `roscore`, and the simulator or the real drones.
2. Edit `main.py`: choose the trajectory and list the drone IDs to fly in `IDs_sitl` (simulated)
   and/or `IDs_real` (real).
3. Run it:

   ```bash
   python3 main.py
   ```

`main.py` launches one mavros instance per drone (in namespace `Drone_<ID>`), connects, and opens
the control window. The default example flies one simulated drone (ID 1) on a 2 m circle at
2 m altitude. A figure-eight and a waypoint are in the file, commented out.

Flight data is saved to `Saved_Data/Drone_<ID>.mat` when the program ends.

## Files

| File | What it is |
|---|---|
| `main.py` | Example: defines the trajectory, creates the drones and their controllers, starts the manager |
| `DroneInterface.py` | `Drone` (one vehicle: connect, arm, hover, land, switch to controller), `Connection` (mavros process, topics and services), `DroneManager` (the team and the Tk control window), logging |
| `Controller.py` | PID position-tracking controller with acceleration feedforward, converted to attitude and thrust commands |
| `DroneProperties.py` | Per-vehicle data: thrust curves and controller gains for the Intel Aero (IDs 1–4), Snapdragon (5–6), Kopis CineWhoop 3 (7–10) and simulated Iris |
| `Trajectory Design/TrajectoryDesign.m` | MATLAB script to design and plot a reference trajectory |
| `Saved_Data/Plot_Sim.m`, `Some_Plots.m` | MATLAB scripts to plot the saved flight logs |

## Connection modes

Set per drone when it is created (`Drone(ID, mode, controller)`):

| Mode | Use | mavros link |
|---|---|---|
| `sitl` | PX4 SITL on this computer | `udp://localhost:14540+ID−1@localhost:14580+ID−1` |
| `sitl_remote` | PX4 SITL on another computer | UDP ports 25000 ± ID, to 10.42.0.2 |
| `real` | Real drone over Wi-Fi | UDP port 15000 + ID; also starts the motion-capture stream to `mavros/vision_pose/pose` |

## License

BSD 3-Clause. See [LICENSE](LICENSE).
