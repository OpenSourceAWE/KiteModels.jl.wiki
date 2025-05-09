# Overview existing and planned AWE concepts and models

## Rigid wing models
### MegAWES
MegAWES is a Matlab/Simulink model of an airborne wind energy (AWE) system based on a tethered rigid wing that is operated in pumping cycles producing multiple megawatt of electricity. The framework is a further development of the graduation project of Dylan Eijkelhof which was jointly supervised by TU Delft, ETH Zurich and DTU. The ultimate purpose is to provide a reference model of a megawatt-range AWE system and a computational framework to simulate its operation.

https://github.com/awegroup/MegAWES

It would be very valuable to port this model to Julia, firstly because of performance (MegAWES is very slow) and secondly because MegAWES requires a commercial software license (Matlab/ Simulink). Have a look at [Add rigid wing model](https://github.com/ufechner7/KiteModels.jl/issues/157) and leave a comment if you would be interested in picking up this task.

## LEI kite models
### KPS3
This model assumes the kite to be a point mass. This is sufficient to model the aerodynamic forces, but the dynamic concerning the turning action of the kite is not realistic. When combined with a controller for the turn rate it can be used to simulate a pumping kite power system with medium accuracy.

### KPS4
This model assumes the kite to consist of four-point masses with aerodynamic forces acting on points B, C and D. It reacts much more realistically than the one-point model because it has rotational inertia in every axis.

### KPS5
The KPS5 model is a kite model that represents the kite using four mass points, combined with a bridle system and a tether. It incorporates key physical phenomena such as atmospheric wind profiles, tether drag, gravity, and aerodynamic forces using a Vortex Step Model (VSM). Steering is achieved by reeling the tether lines in or out, and the model offers more flexibility compared to the earlier KPS4 model by Uwe Fechner, aiming to replace it with improved physical realism and modelling capability. The point masses are located in a different position as opposed to the previous model. The new model has two points in the center section, and one on each side respectively in order to better match the inertia of the kite.

## RAM-air kite for ship propulsion
This model represents the kite as a deforming rigid body, with orientation governed by quaternion dynamics. Aerodynamics are computed using the Vortex Step Method. The kite is controlled from the ground via four tethers.

## Tensile Rotary Power Transmission

### Three rotating wings
A simulator for a particular kind of TRPT type. TRPT airborne wind energy is a class of windmills that are airborne and where the power of the flying part of the windmill is transferred using torque transfer through a tensile shaft. 
This particular class of TRPT consists of a soft shaft (possibly with compression rods) and a number of kites rotating in a single layer, connected through a bridle, flying in a ring. And all the kites are of the same type.
- https://github.com/tallakt/TRPTSim

### Rotating Pair of Wings
The concept is described here: https://www.tiira.ch/

**Advantages:**
1. continues power production
2. lower mass, costs and complexity of the wing than concepts with wing mounted generators
3. automated launch and landing is straightforward

**Components**
- pair of wings
- generator
- two winches with two tethers
- tilting actuator

## Still missing
No open source model is so far available for the following concepts:
- Enerkite  
  Semi-rigid wing, pumping mode of operation, rotational start and landing  
  https://enerkite.de/en/
