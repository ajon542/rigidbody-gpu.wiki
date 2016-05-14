#### Goal
The goal of the project is to simulate rigid body physics on the GPU based on the techniques described in chapter 29 of the book GPU Gems 3, “Real-Time Rigid Body Simulation on GPUs” by Takahiro Harada.

#### Plan
The project description is split into six parts:
- Data Structures and Research
- Computation of Particle Values
- Grid Generation
- Collision Detection and Reaction
- Computation of Momenta
- Computation of Position and Quaternion

###### Scope Reduction
One part of the project that might cause additional complexity is the shape of the rigid body. For example, a chess piece could be split into numerous particles where as a simple sphere could be considered a single particle. For this project at least initially, I will be considering simple particles such as a sphere only.
