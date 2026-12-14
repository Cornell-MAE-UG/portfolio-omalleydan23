---
layout: project
title: "Wind Turbine Blade Design"
description: Design, 3D printing, and wind tunnel testing of the blades for a small fixed-speed wind turbine, from MAE 4272, Fluids and Heat Transfer Laboratory
technologies: [Blade element theory, Beam bending analysis, CAD, SLA 3D printing, Wind tunnel testing, LabVIEW, MATLAB]
image: /assets/images/blade-cad.png
imagealt: CAD model of the final NACA 2412 turbine blade
---

This is our team's wind turbine blade design project from MAE 4272, Fluids and Heat Transfer Laboratory, at Cornell, completed with Rochelle Gao, Shayla Reid, and Dylan Mies. We designed, 3D printed, and wind tunnel tested the blades of a small three-bladed turbine, and the full final report is embedded at the bottom of this page.

[Read the full report (PDF)]({{ "/assets/blade-design-report.pdf" | relative_url }})





**At a glance**
- **0.661 W** peak measured power at 6.5 m/s
- **33.9** bending factor of safety
- **67** test points across 5 wind speeds
- **NACA 2412** cambered airfoil with 25° to 5° twist

##### Project Overview

Our four-person team was asked to design the blades for a small three-bladed wind turbine that runs at a single fixed speed, the way many grid-connected turbines do. The goal was to produce as much average power as possible across a realistic spread of wind speeds, modeled as a Weibull distribution with a most likely speed of 4.78 m/s. The blades had to fit within a 6 in length, stay under 2000 RPM and the test brake's torque and heat limits, survive their bending loads, and be printable at a 0.025 in minimum feature size.

##### Design Process

We chose a cambered NACA 2412 airfoil for its high lift-to-drag ratio and set a fixed speed of 1200 RPM based on earlier test data, giving a design tip-speed ratio of 4.47. Using blade element theory, we tapered the chord from root to tip and twisted the blade from 25° at the root to 5° at the tip, so each section meets the oncoming air near its most efficient angle. A cantilever beam model of the aerodynamic loads predicted a peak bending stress of 1.62 MPa, a factor of safety of 33.9 against the 55 MPa strength of the Accura 25 resin. To meet the print resolution limit, we thickened the thin trailing edge, which reduced the effective chord by about 20%.

![CAD model of the final turbine blade]({{ "/assets/images/blade-cad.png" | relative_url }})

*Final blade geometry: NACA 2412 airfoil, 5.7 in span, tapered chord, and 25° to 5° twist.*

##### Testing and Results

We tested the printed rotor in Cornell's Big Blue wind tunnel at five wind speeds from 4 to 6.5 m/s. At each speed, a magnetic particle brake loaded the shaft in steps while a LabVIEW program recorded wind speed, rotor speed, and torque, giving 67 operating points. We turned these into power curves and plots of power coefficient against tip-speed ratio. The rotor produced up to 0.661 W, and the curves showed that the blades performed best between about 1400 and 1800 RPM, faster than the 1200 RPM design point. A second iteration would raise the operating speed, use the large structural margin to widen the chord, and build the printing limits into the geometry from the start.

![Plot of measured power versus rotor speed at five wind speeds]({{ "/assets/images/blade-power-curves.png" | relative_url }})

*Measured power vs. rotor speed at five wind speeds, with the 1200 RPM design speed and 2000 RPM limit marked.*

<img src="{{ '/assets/images/blade-rotor-tunnel.jpg' | relative_url }}" alt="The 3D-printed turbine blades" style="max-width: 400px; width: 100%; display: block; margin: 0 auto;">

*The 3D-printed blades used in wind tunnel testing.*

##### My Contribution

I wrote the Results and Discussion and Conclusion sections of our final report. I interpreted the measured power curves and power coefficient data, explained why the blades performed best above the 1200 RPM design speed, checked the results against the design constraints, and identified the changes for a second design iteration: a higher operating speed, a wider chord, and manufacturing limits built into the initial geometry.

##### Full Report

<iframe src="{{ '/assets/blade-design-report.pdf' | relative_url }}" width="100%" height="800" style="border:1px solid #ddd;" title="Wind turbine blade design final report"></iframe>

Report not displaying? [Open the PDF in a new tab]({{ "/assets/blade-design-report.pdf" | relative_url }}).
