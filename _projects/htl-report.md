---
layout: project
title: "Wind Turbine Blade Design"
subtitle: "Great power, if you can get it to start..."
date: 2026-12-01
image: assets/images/blade-cad.png
tags: [wind turbine, modelling, MATLAB, groupwork]
---

### Overview
For MAE 4272, my group (Group 122) designed a set of three 3D-printed blades for the lab's small horizontal-axis wind turbine. The goal was to maximize power at the most probable wind speed of a Weibull-distributed site, 4.78 m/s. The blades had to fit in a 6 in radius, mount on the standard hub, stay under 2000 RPM in steady operation (never above 3000), keep torque below the 3.5 N·cm limit of the magnetic particle brake, and survive the loads in Accura 25 resin.

### Design Process
We used a NACA 4412 section along the whole span, since it had the best lift-to-drag ratio of the five airfoils we compared at Re = 50,000, and twisted it to hold a 10° angle of attack. Sizing was done with a simplified blade-element model with no induction, which overestimates torque and so gives a conservative worst case for the brake. Maximizing power alone pushed the blade to the full 6 in, but that exceeded the brake limit, so we shortened it to 5 in and lowered the design wind speed to 4 m/s. A full blade element momentum (BEM) model with induction then predicted 1.22 W at 963 RPM at 4 m/s, and a structural check gave a factor of safety of about 90.

<img src="{{ site.baseurl }}/assets/images/blade-cad.png" alt="CAD of the final 5 in blade" class="project-image" style="width:90%; display:block; margin:auto;">

<img src="{{ site.baseurl }}/assets/images/blade-torque-bem.png" alt="Predicted torque vs RPM at 4 m/s" class="project-image" style="width:70%; display:block; margin:auto;">

### Testing Summary
We tested the blades in the wind tunnel, recording tunnel speed, rotor speed, and brake voltage, then converting brake voltage to torque with the brake calibration curve. The turbine would not self-start below about 6.8 m/s, and once spinning it either stalled or ran away from about 1500 to 3000 RPM, so we only got one usable sweep, at about 6.4 m/s from 1840 to 2890 RPM. From that we computed power, power coefficient, and tip speed ratio so we could compare against the model at a different wind speed. The peak measured power was 1.42 W at 2208 RPM, but the peak power coefficient was only about 0.12 against 0.44 predicted, and it occurred at a higher tip speed ratio (about 5.5 vs 3.8). The blades survived every run, and the torque limit was met easily. Our best explanation is that the design point sat too close to the torque peak, leaving a very narrow stable operating band. Startup torque and stability should have been part of the design objective, not just steady-state power.

<img src="{{ site.baseurl }}/assets/images/blade-cp-measured.png" alt="Measured power coefficient vs RPM" class="project-image" style="width:80%; display:block; margin:auto;">

### My Contribution
I wrote the MATLAB code the team used for both the design and the test analysis.

- **Design model:** a script that twists the NACA 4412 section to hold a 10° angle of attack, integrates sectional lift and drag along the span for torque and power, and sweeps blade length and design wind speed. This is what showed that a 6 in blade broke the 3.5 N·cm brake limit and led us to 5 in at 4 m/s.
- **BEM model:** the induction version of that model, which iterates the axial and tangential induction factors at each radial station. It produced the torque and power vs RPM curves, the 963 RPM operating point, and the predicted freewheel speed.
- **Structural check:** bending and centrifugal stress along the span at freewheel speed, which gave the factor of safety of about 90.
- **Test data analysis:** code to convert the LabVIEW brake voltage to torque through the calibration curve, then compute power, power coefficient, and tip speed ratio. It also made the linear torque fit and the quadratic C<sub>P</sub> fit used to find the peak.

I also used the code to compare predicted and measured C<sub>P</sub> and tip speed ratio, which is how we found the measured peak (about 0.12) was far below the predicted 0.44.
