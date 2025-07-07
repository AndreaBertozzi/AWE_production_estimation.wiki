The following sections describe the main aspects of the quasi steady model implemented in this software, in terms of underlying hypothesis, environmental modeling, kite, kite control unit (KCU), and ground station representation, and pumping cycle parameters. 

## Model hypothesis
This class of models is built upon several hypothesis [1]. Firstly, the study is limited to kites with relatively large surface-to-mass ratio. For such kites the timescale of dynamic processes is generally very short compared to the timescales of typical flight manoeuvres or complete pumping cycles. As consequence the flight operation is dominated by the balance of aerodynamic, tether and gravitational forces and can be approximated as a transition through quasi-steady flight states. The analysis is further limited to typical tether lengths during pumping operation which are much larger than the geometrical dimensions of the kite. At very short tether length, as occurring during launching and landing, inertial forces such as centrifugal forces, can contribute substantially. Secondly, the tether is assumed to be inelastic. It is represented by a straight line although the effect of sagging due to distributed gravitational loading is taken into account. Thirdly, the aerodynamic properties of the kite are assumed to be constant throughout each phase. Lastly, the atmospheric properties are assumed to be constant over time but varying with altitude. This is taken into account by assuming altitude profiles for both the wind velocity and the air density.

## Environmental modeling
The environmental conditions are assumed constant over time throughout each phase of the pumping cycle, i.e. different wind conditions can be used within each cycle, but not within a phase. To represent the change over altitude, a logarithmic profile is often used in literature:

$v_w = v_{w, ref} \frac{\ln(z/z_0)}{\ln(z_{ref}/z_0)}$,

where  is the measured wind speed at a certain altitude , and  is the atmospheric roughness length. While the two first parameters are easily measured at just one point, the roughness length is often set as 0.02 < $z_0$ < 0.07, impacting the shape of the profile.

![Sensitivity of the logarithmic wind model to change in atmospheric roughness for four different windspeeds](https://github.com/user-attachments/assets/3a608be2-6453-40d8-8ebf-6f2cf93310b3)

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
