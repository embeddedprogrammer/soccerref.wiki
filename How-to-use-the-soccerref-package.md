How To Use
==========

There are three schemes that `soccerref` was meant to be used with:

1. Gazebo simulation (for testing and for the Simulator Competition)
1. Competitions and two-team game-style play
1. Hardware testing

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

To run in this `soccerref` mode:

```bash
$ roslaunch soccerref simref.launch
```

Then, select the teams you would like to simulate play against and click `Start Game`. Based on the team name, the correct `launch` files will be run -- this is why it is important for each team to have one packaged with their team name, and to have a launch file that is called the same name.

The architecture of this scheme can be seen from this `rqt_graph`-like drawing:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/sim_scheme.png" alt="sim scheme">
</p>

Note that `soccerref` lives in the global namespace and publishes a `game_state` in the global namespace. Vision processing is taken care of by the `soccersim` package, allowing robot soccer participants to focus on their AI/strategy, motion controller, path planning, state estimation, and other hardware-dependent algorithms (see `soccersim` package for more information). Physical motor control is also taken care of by the `soccersim` package.






## Competition and Regular team-vs-team Game Play ##

In this mode, soccer code is distributed across multiple machines and robots, each maintained by the team that created it. The only purpose of the `soccerref` in this mode is to distribute the `GameState` message through the global `/game_state` topic as controlled by the human referee using the `soccerref` GUI.

Team robot code cannot be launched from the GUI in this mode, as was done for the simulation mode (see above). A screenshot of the `soccerref` GUI in competition mode is shown below:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/soccerref-competition.png" alt="soccerref gui in competition mode" width="50%">
</p>

When using this `soccerref` scheme, you **MUST** use the public ROS network (i.e., the network that all soccer teams are connected to in the lab). Computers and robots connect to the public ROS network by setting the `ROS_MASTER_URI` environment variable. Only two teams and one referee is meant to be run at a time using this scheme while connected to the public ROS network.

To run in this `soccerref` mode:

```bash
$ roslaunch teamparker competition.launch
```

This will bring up the `soccerref` GUI in the global namespace. Then, select the teams you would like to play against and click `Start Game`. Selecting these team names is only for viewing the names on the scoreboard.

The architecture of this scheme can be seen from this `rqt_graph`-like drawing:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/competition_scheme.png" alt="competition scheme">
</p>

Note that `soccerref` lives in the global namespace and publishes a `game_state` in the global namespace. Vision processing, motor control, and any other hardware dependent tasks **must** be taken care of in *hardware-dependent* ROS nodes created and maintained by each soccer team.






## Hardware Testing ##

This mode allows multiple teams to test their full-system code (both *hardware-dependent* and *hardware-independent*) while simultaneously connected to the public ROS network. Soccer code is distributed on each team's desktop and robots as seen fit. This enables multiple robots from different teams on the field during hardware/vision testing.

The only purpose of the `soccerref` in this mode is to distribute the `GameState` message through the *namespaced* `game_state` topic as controlled by each team using the `soccerref` GUI. In other words, each team that is currently doing hardware testing will have their own `soccerref` GUI that is independent from any other team currently doing hardware testing.

Team robot code cannot be launched from the GUI in this mode, as was done for the simulation mode (see above). A screenshot of the `soccerref` GUI in competition mode is shown below:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/soccerref-hw-testing.png" alt="soccerref gui in hardware testing mode" width="50%">
</p>

When using this `soccerref` scheme, you **MUST** use the public ROS network (i.e., the network that all soccer teams are connected to in the lab). Connecting to the public ROS network allows teams to test their vision processing node using the competition cameras. Computers and robots connect to the public ROS network by setting the `ROS_MASTER_URI` environment variable.

To run in this `soccerref` mode:

```bash
$ roslaunch teamparker hw_testing.launch
```

This will bring up the `soccerref` GUI in the `teamparker_testing` namespace. Then, click `Start Game` and use the buttons at the top to send various `GameState` messages.

The architecture of this scheme can be seen from this `rqt_graph`-like drawing:

<p align="center">
<img src="https://github.com/embeddedprogrammer/soccerref/wiki/assets/test_scheme.png" alt="hardware testing scheme">
</p>

Note that `soccerref` lives in a relative `teamname_testing` namespace and publishes a `game_state` in that namespace. Vision processing, motor control, and any other hardware dependent tasks **must** be taken care of in *hardware-dependent* ROS nodes created and maintained by each soccer team.