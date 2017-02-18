How To Use
==========

There are three schemes that `soccerref` was meant to be used with:

1. Gazebo Simulation (for testing and for the Simulator Competition)
2. Hardware Testing
3. Competitions and two-team gameplay

----------------------------

## Gazebo Simulation ##

In this mode, it is required that all soccer code live in the same `catkin_ws` of one computer, along with the `soccersim` package. For example, your ROS catkin workspace might look like:

```bash
./catkin_ws/
  build
  devel
  src/
    demoteam
    mcthuggets
    soccerref
    soccersim
    teamparker
```

In this case, possible simulator matches could be run between `demoteam`, `mcthuggets`, and `teamparker`. Teams are selected using the `soccerref` GUI, as shown below:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/soccerref.png" alt="soccerref gui" width="50%">
</p>

It is important to know that when using this `soccerref` scheme, you **do not use the public ROS network** (i.e., the network that all soccer teams are connected to in the lab). Gazebo simulation testing with `soccerref` is meant only to be used on one machine, and on that machine's local ROS master, which can be set by the `ROS_MASTER_URI` environment variable. Only two teams and one Gazebo simulation is meant to be run at a time.

The architecture of this scheme can be seen from this `rqt_graph`-like drawing:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/sim_scheme.png" alt="sim scheme">
</p>

Note that `soccerref` lives in the global namespace and publishes a `game_state` in the global namespace. Vision processing is taken care of by the `soccersim` package, allowing robot soccer participants to focus on their AI/strategy, motion controller, path planning, state estimation, and other hardware-dependent algorithms (see `soccersim` package for more information). Physical motor control is also taken care of by the `soccersim` package.