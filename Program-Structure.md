The program consists of four main packages and one submodule. The submodule, f1tenth, contains the description of the F1tenth car, both in simulation and in hardware. 

## Controllers

The controllers package contains the physical controller implementation for the F1tenth car. The user may choose between the different control methods defined in the controllers package. Thus far, the implementation options are:

* [[Random]]
* [[Follow the Gap]]
* [[RL]]

## Environment Interfaces

Defines the Reset services.

## Environments

The Environments package contains the simulation environments in Gazebo. The environment is chosen in the reinforcement learning config. The environment options are:

* [[CarWall]]
* [[CarGoal]]
* [[CarBlock]]
* [[CarTrack]]
* [[CarBeat]]

## Reinforcement Learning

The Reinforcement Learning package allows users to train or test various RL algorithms. The current RL algorithm options are:

* PPO
* SAC
* TD3
* DDPG

Training saves model files locally which can then be tested and evaluated using test.launch.py.