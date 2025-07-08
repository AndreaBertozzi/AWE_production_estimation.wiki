The following sections describe the main aspects of the quasi steady model implemented in this software, in terms of underlying hypothesis, environmental modeling, kite, kite control unit (KCU), and ground station representation, and pumping cycle parameters. 

## Model assumptions
This section describes the core assumptions underlying the quasi steady model.

### 1. Kites

- Applies to kites with a relatively large surface-to-mass ratio, i.e. LEI kites, ram-air kites, single-skin kites.  
- Dynamic processes occur on timescales much shorter than typical flight maneuvers or pumping cycles.  
- Flight behavior can be approximated as transitions through quasi-steady states dominated by aerodynamic, tether, and gravitational forces.

![lei_and_ram_air](https://github.com/user-attachments/assets/07ae32eb-d4c7-4faa-915f-01a1851f2c15)

*A LEI kite and a ram air kite.* Adapted from: Cheubini et al., 2015. Airborne Wind Energy Systems: A review of the technologies. *Sustainable Energy Reviews.*

### 2. Tether 

- Considers typical tether lengths during pumping operation (much larger than kite dimensions).  
- Assumed to be inelastic and represented as a straight line.  
- Sagging due to distributed gravitational loading is included.

![tether_modeling](https://github.com/user-attachments/assets/7cb6a0b2-7b0f-4241-941f-0929d9bbffda)

*Steady force equilibrium on the kite* K *in the* $\phi = c,\ c \in \mathcal{R}$ *plane showing the original force triangle,* $F_t F_a m g$ *, and the triangle resulting from the lumped approach* $F_t^* F_a F_g^*$. Adapted from: van der Vlugt et al. 2018. Quasi-steady model of a pumping kite power system. *Renewable Energy.*

### 3. Aerodynamics

- Kite aerodynamic properties are constant within each operational phase, and described by constant $C_L$ and $C_D$ for each phase. 

### 4. Atmospheric conditions

- Atmospheric properties are constant over time throughout each phase but vary with altitude.  
- Altitude profiles of wind velocity and air density are used.

---
## Environmental modeling
The environmental conditions are assumed constant over time throughout each phase of the pumping cycle, i.e. different wind conditions can be used within each cycle, but not within a phase. To represent the change over altitude, three different models are implemented in the software, in the the `qsm.py` module:
```python
import qsm
```

### 1. Logarithmic profile
The wind speed at a given altitude $z$ is calculated as:

$v_w(z) = v_{w, ref} \frac{\ln(z/z_0)}{\ln(z_{ref}/z_0)}$,

where $v_{w, ref}$ is the measured wind speed at a certain altitude $z_{ref}$, and $z_0$ is the atmospheric roughness length. 

```python 
env = LogProfile()
env.set_reference_height(z_ref)
env.set_reference_wind_speed(v_w_ref)
env.set_roughness_length(z_0)
```

### 2. 1D table normalized wind profile
The wind speed at a given altitude $z$ is computed by interpolating from a one-dimensional lookup table of normalized wind speeds defined over altitude. The result of this interpolation is then scaled by the reference wind speed $v_{w, ref}$ at a known reference altitude $z_{ref}$' 

```python
env = NormalisedWindTable1D()
env.heights = [10.0, 31.0, 53.9, 79.0, 106.5, 136.6, 169.5, 205.4, 244.7, 287.5, 334.2, 385.1, 440.6, 500.]
env.normalised_wind_speeds = [0.88, 0.94, 0.97, 0.99, 1.0, 1.01, 1.02, 1.03, 1.03, 1.04, 1.04, 1.05, 1.05, 1.06]
env.set_reference_height()
env.set_reference_wind_speed()
```

### 3. 2D table wind profile
Two-dimensional wind profile using tabulated wind speeds in both the x- and y-directions of the ground reference frame (GRF). Wind speeds are defined at discrete altitudes and linearly interpolated to obtain continuous wind components across height. The total wind vector at a given height is then reconstructed from these components. 

```python 
env = WindTable2D()
env.height_table = [10, 25, 35, 50., 75., 100., 150., 200., 300., 400., 500.]
env.wind_speed_x_table = [4, 5.5, 6, 6.51, 7.33, 7.99, 9.06, 9.91, 11.06, 11.60, 11.70]
env.wind_speed_y_table = [0.16, 0.28, 0.30, 0.28, 0.16, 0., -0.39, -0.85, -1.94, -3.06, -4.04]
```

![wind_profiles](https://github.com/user-attachments/assets/581c2701-84a7-4699-9b48-4a21f7672a6a)

*The three different models for the wind profiles implemented in the software*

## Kite, KCU, and ground station representation
The modeling framework adopts a rather simple yet effective representation of the overall system components. The kite-KCU subsystem is characterised as a point mass; however, it is worth reminding that the mass only affects the model through the computed weight force, as the inertia forces are not included in the quasi steady approach. The aerodynamics of the kite are modeled for the two states, one powered (for reeling out), and one depowered (for reeling in), accounting for the projected area of the wing and the lift and drag coefficient for each state. The tether is considered straight and inelastic, so that the point to point distance between kite and ground station are coincident in the model. The weight and drag forces on the tether are lumped to the point mass kite when solving the quasi-steady state at each timestep. The ground station only features limits to reeling speed and forces.  

## Pumping cycle operational parameters
As introduced, the model subject of this documents adopts a three flight phases representation, excluding the transition from reeling-out to reeling-in: in fact in the figure below, after reel-out, the trajectory interrupts at the far lobe of the last lemniscate pattern, at the end of reeling-out. Each of these flight phases is governed by multiple operational parameters, which will be described in the following section.

![three_phase_model](https://github.com/user-attachments/assets/24b50b5e-5db5-451b-a37c-7697d05338ee)
## Reel-out phase
During reeling-out, the kite flies a Gerono’s lemniscate pattern (also known as Huygen’s lemniscate pattern). The shape of a planar lemniscate of such kind is governed by a maximum azimuth angle , which determines the width, and an elevation angle, determining the height of the pattern (when seen as a infinity shape). During traction, the pattern is flown at a certain average elevation angle, $\theta_{avg}$, so that the height of the pattern shall be defined relatively to the inclined axis through the angle $\theta_{rel}$. The stroke length is determined setting the minimum and maximum value of the tether length. It is worth remiding that no control system is considered in this analysis, so that the kite is assumed to be able to fly this pattern, with an adequate control system design. Moreover, no inertia forces or moments, nor real turning dynamics are included in such representation. It is important to note that the relative elevation angle and the maximum azimuth angle  are sensitive to the kite and low level control design. Conversely, the other parameters are limited by operational constraints, i.e. available tether length, minimal clearance from obstacles and terrain, among others. In addition to the “geometrical” parameters defining the flight envelope, the average ground tether force or the tether reeling out velocity shall be given.

Operational parameters during reeling-out phase

## Reel-in phase
Once the reeling out phase is concluded, the kite is flown towards null azimuth and depowered in preparation to the reel-in phase. Such phase is not modelled in the model object of this report. In fact, at the end of reel-out, the azimuth angle is initialised to 0, the course angle pointing towards zenith, and the elevation angle to the average elevation angle during reel-out. During this flight phase, the tether length reduces, whilst the elevation angle increases. The only parameters input to this simulation phase are the average tether reeling out speed (or the average ground tether force) and a target final tether length.



## Reel-in to reel-out transition (RIRO) phase 
Once such minimum length is reached, the RIRO transition can start. The course angle is set to 0, and the kite flies towards the ground, with the aim to reduce the elevation angle to $\theta_{avg}$ and start a new pumping cycle. During this phase, the tether length is further reduced, even if operating at a significantly lower reeling-in speed. For this phase, the only input required is the averaged tether reeling out speed, as the target final tether length is set automatically as the minimal tether length of the traction phase. 
