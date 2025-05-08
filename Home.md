# Open Source AWE for Simulation and Control

[[AWE Model Overview]]

## LEI kite models
### KPS3
This model assumes the kite to be a point mass. This is sufficient to model the aerodynamic forces, but the dynamic concerning the turning action of the kite is not realistic. When combined with a controller for the turn rate it can be used to simulate a pumping kite power system with medium accuracy.

### KPS4
This model assumes the kite to consist of four-point masses with aerodynamic forces acting on points B, C and D. It reacts much more realistically than the one-point model because it has rotational inertia in every axis.

### KPS5

## RAM-air kite for ship propulsion
This model represents the kite as a deforming rigid body, with orientation governed by quaternion dynamics. Aerodynamics are computed using the Vortex Step Method. The kite is controlled from the ground via four tethers.

## Rotating Pair of Wings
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

**Simulation software overview**
- Aeromechanical model: [KiteModels.jl](https://github.com/ufechner7/KiteModels.jl)  
Main [issue](https://github.com/ufechner7/KiteModels.jl/issues/164)
- Aerodynamic model: [VortexStepMethod.jl](https://github.com/Albatross-Kite-Transport/VortexStepMethod.jl)  
Main [issue](https://github.com/Albatross-Kite-Transport/VortexStepMethod.jl/issues/174)
- Winch model: [WinchModels.jl](https://github.com/arepenarete/WinchModels.jl)
- Atmospheric model: [AtmosphericModels.jl](https://github.com/aenarete/AtmosphericModels.jl)
- 3D viewer and GUI: [KiteViewers.jl](https://github.com/aenarete/KiteViewers.jl)
- Plotting: [ControlPlots.jl](https://github.com/aenarete/ControlPlots.jl)
- Settings, logging and coordinate system transformations: [KiteUtils.jl](https://github.com/aenarete/ControlPlots.jl)

**Tutorials**
- For learning to create mechanical models with ModellingToolkit.jl, have a look at [Tethers.jl](https://github.com/ufechner7/Tethers.jl)

**Control software**  
There is the old repository [KiteControllers.jl](https://github.com/aenarete/KiteControllers.jl), but this needs to be restructured. Suggestions:
- split off the winch controller and create a package `WinchControllers.jl`
- create a new repo `SimpleKiteControllers.jl`  
One of the first things to implement would be a path-following controller.

An alternative approach is being developed in the package [KitePredictiveControl.jl](https://github.com/Albatross-Kite-Transport/KitePredictiveControl.jl) .

**Kite State Estimation**
The following project implements an estimator, which would be in particular useful to estimate the wind speed at the kites:
https://github.com/ocayon/EKF-AWE/tree/main

It currently only supports LEI kites in pumping mode of operation. Furthermore, it is not yet integrated with `KiteModels.jl`.

**MSc Thesis proposal**  
[Modeling of a Rotating Pair of Wings for Offshore Wind Energy](https://github.com/ufechner7/KiteModels.jl/blob/main/docs/msc_thesis/MSc_Thesis_proposal.pdf)

## Other concepts

### Tensile Rotary Power Transmission

A simulator for a particular kind of TRPT type. TRPT airborne wind energy is a class of windmills that are airborne and where the power of the flying part of the windmill is transferred using torque transfer through a tensile shaft. 
- https://github.com/tallakt/TRPTSim
