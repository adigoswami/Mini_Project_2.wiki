## Authors
* Aditya Goswami
* Lambros Mertzanis
## Topic
"Coverage of an Environment Using Energy-Constrained Unmanned Aerial Vehicles." by *Kevin Yu, Jason M. O’Kane, and Pratap Tokekar*

This webpage shows the results of the implementation of an algorithm from one of the research papers discussed in mini-project 1. In the paper, "Coverage of an Environment Using Energy-Constrained Unmanned Aerial Vehicles", the problem of covering an environment, a set of boustrophedon cells, using an Unmanned Aerial Vehicle (UAV) with a limited battery capacity is studied.

The authors considered a scenario where the UAV can land on an Unmanned Ground Vehicle (UGV) and recharge the onboard battery. The UGV can also recharge the UAV while transporting the UAV to the next take-off site. They present an algorithm to solve a new variant of the area coverage problem that takes into account this symbiotic UAV and UGV system. The input consists of a set of boustrophedon cells — rectangular strips whose width is equal to the field-of-view of the sensor on the UAV. The goal is to find a tour for the UAV that visits and covers all cells in minimum time. This includes flight time for visiting and covering all cells, recharging time, as well as the take-off and landing times. The paper shows how to reduce this problem to a known NP-hard problem, Generalized Traveling Salesperson Problem (GTSP). Given an optimal GTSP solver, our approach finds the optimal coverage paths for the UAV and UGV. They evaluate the algorithm through simulations and
proof-of-concept experiments.

Please refer https://github.com/adigoswami/MiniProject1/wiki/Coverage-of-an-Environment-Using-Energy-Constrained-Unmanned-Aerial-Vehicles for a detailed summary and https://ieeexplore.ieee.org/document/8794150 for the complete paper.

## Algorithm

The input to this algorithm is a set of n boustrophedon cells that need to be covered by the UAV. A boustrophedon cell is a rectangular strip whose width is equal to the diameter of the field-of-view (FOV) of the sensor onboard the robot. An example is shown in Figure 1 and a larger example is shown in Figure 2.
![Figure 1](https://github.com/adigoswami/Mini_Project_2/blob/master/Images/Figure%201.png)

![Figure 2](https://github.com/adigoswami/Mini_Project_2/blob/master/Images/Figure%202.png)

#### Assumptions
Some assumptions that were made are as following:
* The UAV has an initial battery charge of 100%.
* The UAV flies at a fixed-altitude plane when covering a boustrophedon cell.
* The UAV travels at unit speed.
* The battery discharges at a unit rate (one unit per unit time and per unit distance traveled).
* The battery gets recharged at a rate of r units per unit time.
* The UGV has unlimited fuel/battery capacity.

Since it is assumed that the UAV travels with unit speed, we can use time and distance interchangeably. The terms, _t_<sub>_TO_</sub> and _t_<sub>_L_</sub>, are used to represent the time taken by the UAV to take-off from the UGV to reach the fixed-altitude plane and land from this plane onto the UGV, respectively. The battery capacity has been discretized into _C_ levels.