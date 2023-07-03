
# **In Work**
## Paul
### High priority:

- [ ] Add local optimizer (using AutoDiff)
  - [ ] Minimize relative speed at impact
  - [ ] Add optimization of depart/arrive time 

### Low priority:
- [x] Shooting method using Keplerian dynamics
- [ ] Add flyby after hitting planet
- [x] Plot asteroid paths
- [x] Hit an asteroid
- [x] Lambert solver
- [x] Read Low-thrust trajectory optimization paper below
- [x] Example NLP problem
   - ~~Find a good julia library to use for this~~ Looks like TrajectoryOptimization.jl works well (enough, doesn't do variable time)
- [x] Clean up asteroid/TrajOpt mess on `hit_an_asteroid.jl`

## Nick
- [Here's the paper I mentioned on shooting methods](https://engineering.purdue.edu/people/kathleen.howell.1/Publications/Dissertations/2013_Pavlak.pdf)
- [x] Develop optimal control model for low-thrust arcs
- [ ] Use optimal control model/low thrust to rendezvous with asteroid
     - See if you can add an arc converting one of the impulsive DVs to your optimal control model for slowing down at the asteroid or departing/leaving for Earth
- [x] Read Low-thrust trajectory optimization paper below and pick piece(s) to start working on (see ideas below)

## Jeff
- [x] Check flyby model vs. GTOC reference model
- [ ] ~~Read Low-thrust trajectory optimization paper below and pick piece(s) to start working on (see ideas below)~~
- [ ] Check `propagate_universal`, lambert solver and relevant support functions for possible speed up
- [ ] Deprecate SPICE in favor of the problem orbital elements (planets on rails)



#  **TODO**
# High priority
- [x] Get CI/CD test working
  - [ ] ~~Add type stability test for all functions~~ Would require writing tests for individual functions
- [ ] Get a working asteroid rendezvous/return scenario working
  - Launch
  - Rendezvous
    - Will need continuous thrust model
  - Loiter
  - Return
  - Optional: planetary flyby
  - Optional: local optimization
- [ ] Verify scenario scoring
- [ ] Local trajectory optimization
    - See [this paper on Multi-Gravity Assist Low-Thrust Trajectory Optimization](https://www.researchgate.net/profile/Martin-Ozimek/publication/330533150_The_Low-thrust_Interplanetary_EXplorer_A_Medium-Fidelity_Algorithm_for_Multi-Gravity_Assist_Low-Thrust_Trajectory_Optimization/links/5c46900e92851c22a3870254/The-Low-thrust-Interplanetary-EXplorer-A-Medium-Fidelity-Algorithm-for-Multi-Gravity-Assist-Low-Thrust-Trajectory-Optimization.pdf)
    - Pick a part to work on. Ideas:
      - [ ] Sims-Flanagan leg design (See Figure 3 and surrounding context)
          - Can probably using TrajectoryOptimization.jl for this
          - Will need to have some good initial guess (first principals? do a little research)
      - [ ] Normalized thrust model
      - [ ] Types/functions for chaining together STMs/MTMs
      - Note: no need for medium fidelity models

### Low priority
- #### Optimization Problem stuff:

    #### Dynamics
    - [ ] Mining ship mass change

    #### Objective function
    - [ ] Implement merit function calculation
    - [ ] Run a scenario with asteroid rendezvous/return
    - [ ] Verify scoring vs. provided Verification Program
    - [ ] Collected mass calculation
    
    #### Constraints
    - [ ] Implement constraint checking
    - [ ] Date range
    - [ ] Earth hyperbolic excess velocity
    - [ ] Minimum solar radius. See Vallado algorithm 60
    - [ ] Asteroid revisit time
    - [ ] Mining ship mass
    - [ ] Max number of mining ships

    ### Global Optimization
    - Cross this bridge when we come to it

  


