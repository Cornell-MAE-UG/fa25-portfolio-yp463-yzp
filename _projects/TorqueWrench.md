---
layout: project
title: Torque Wrench Design
image: /assets/images/photos/Torque_Wrench.webp
technologies: MATLAB, Ansys
---

# Torque Wrench Design Write-up

## Contents

- [Design Specifications](#design-specifications)
- [Ansys Model of Base Geometry](#ansys-model-of-base-geometry)
- [First Design Iteration](#first-design-iteration)
- [Second Design Iteration](#second-design-iteration)
- [CAD Model](#cad-model)
- [FEA of My Torque Wrench](#fea-of-my-torque-wrench)
- [Final Design](#final-design)
- [Reflection](#reflection)

---

For my Mechanics of Engineering Materials course our final project was to iterate on a design of a torque wrench such that it meets the given specifications:

## Design Specifications

The wrench must sustain a fully reversed torque of T = ±600 in-lbf for 10<sup>5</sup> cycles. Design will include selecting an appropriate material and dimensions to meet or exceed the following requirements:

- attain at least a deflection of 1 inch at the rated torque of 600 in-lbf.
- safety factor of Xo = 2 for yield or brittle failure (you pick which criterion based on whether you are using a brittle or ductile material)
- safety factor of XK = 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).
- fatigue stress safety factor of XS = 1.5.
- any material may be used

In addition to the above hard requirements there are a number of economic and environmental considerations to account for.

- Cost is always a factor. In your design select a material with low cost and good machinability. You will find cost and machinability information in the Granta database.
- Weight may not be critical, but the lighter the design is the easier it will be to handle.
- Environmental concerns are also important. Select a material that is recyclable and corrosion resistant. You will find this information in the Granta database.

We were provided with a base design to start from, however this design did not meet all requirements. Inputs and outputs for MATLAB calculations for the base design were included in the assignment instructions:

Sample Calculation Inputs:  
Load, dimensions and mechanical properties

```matlab
name = 'M42 Steel'; % material name
M = 600; % max torque (in-lbf)
L = 16; % length from drive to where load applied (inches)
h = 0.45; % width
b = 0.5; % thickness
E = 32.E6; % Young's modulus (psi)
nu = 0.29; % Poisson's ratio
su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 15.E3; % fracture toughness (psi sqrt(in))
sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1 (used roughly
rho = 0.29 % pound per cubic inch
cost = 6 % dollars per pound
recyclable = 'yes' % look for check mark
fresh_water_resistance = 'acceptable' % from database
machinability = 'average' % machinability rating
```

Outputs:  
Stress and deflection analysis  
load point deflection = 0.421 in (fails this criterion)  
max normal stress = 35.56 ksi  
Safety factor results  
safety factor for strength = 10.4  
safety factor for crack growth = 1.06 (fails this criterion)  
safety factor for fatigue = 4.22  
Environmental and economic factors  
weight = 1.04 lb  
material cost = 6.26  
Recyclable, yes  
Resistance to fresh water corrosion, acceptable  
machinability rating, average

## Ansys Model of Base Geometry

To start, I downloaded the CAD file for the base geometry and did an Ansys static-structural analysis using the given loading.

![Figure 1]({{ "/assets/images/photos/TR_fig1.png" | relative_url }})

Figure 1: Meshing step for base geometry. Shaft was sized with element size .25 inch. The drive was sized with element size .06 inch.

![Figure 2]({{ "/assets/images/photos/TR_fig2.png" | relative_url }})

Figure 2: Boundary conditions for base geometry. Zero displacement condition on the top part of the drive. Force applied at the end of the shaft. To calculate the force, I input T/L for torque T and moment arm length L.

![Figure 3](({{ "/assets/images/photos/TR_fig3.png" | relative_url }})

Figure 3: Deformation for base geometry. Max deflection is .515 inch. This is higher than expected from hand calculations, however the boundary conditions in Ansys are slightly different from the boundary conditions for the hand calculations. In the hand calculations we assume the handle is clamped but for the FEA analysis we assume the drive is clamped.

![Figure 4]({{ "/assets/images/photos/TR_fig4.png" | relative_url }})

Figure 4: Normal Stress for base geometry. Base geometry fails by normal stress as expected, but the normal stress is much higher than predicted by hand calculations.

The particularly high normal stress is caused by stress concentration at corners and regions where bodies are joined. This is not captured by hand calculations. However, the maximum normal stress outside of regions with high stress concentrations is approximately 36 ksi as expected.

![Figure 5]({{ "/assets/images/photos/TR_fig5.png" | relative_url }})

Figure 5: Magnified view of normal stress analysis, highlighting areas of high stress concentrations and regions of maximum normal stress outside of these areas.

## First Design Iteration

From the FEA on the base design, one key observation I had was that the normal stress far undershot the maximum allowable normal stress down the length of the handle away from the drive. From my hand calculation setup, load point deflection increases with decreasing cross sectional area. This means that for my design, I can increase the load point deflection while also saving on cost and weight by reducing the cross sectional area of the handle as the distance from the drive increases. Because of this, I planned to make my handle taper. The first iteration of my design was a torque wrench which uses the same materials as the base design, but features a tapered handle.

With this in mind, I wrote a MATLAB to aid me in my hand calculations. The script accounts for the linearly tapered handle by having the width vary along the x direction. The first iteration of my design used the same material as the base design, but altered the geometry. For the value inputs, I slightly altered the width and thickness such that the load point deflection criterion was met. Making the handle taper to a point would cause unnecessary stress concentration, so I set the minimum handle width of .15 inch :

```matlab
%Torque wrench analysis with a linearly tapered handle
name = 'M42 Steel'; % material name
M = 600; % max torque (in-lbf)
L = 16; % length from drive to where load applied (in)
h0 = 0.4; % width at the drive (x = 0) (in)
hmin = 0.15; % minimum width allowed near the load point (in)
b = 0.45; % thickness (in)
E = 32.E6; % Young's modulus (psi)
nu = 0.29; % Poisson's ratio
su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 15.E3; % fracture toughness (psi sqrt(in))
sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles, R = -1
rho = 0.29 % lbs per cubic inch
cost = 6 % dollars per pound
recyclable = 'yes' % look for check mark
fresh_water_resistance = 'acceptable' % from database
machinability = 'average' % machinability rating
a = 0.04;%crack depth
Y = 1.12;% assumed crack geometry factor
P = M/L;% point force at end of handle
x = linspace(0, L, 4001); % checkpoints measured from the drive (in)
s = L - x; % distance from the load point (in)
hx = hmin + (h0 - hmin)*s/L; % linear taper
I = b*hx.^3/12; % bending inertia at each station (in^4)
sigx = P*s.*(hx/2)./I;% bending stress at each station (psi)
defl = trapz(x, P*s.^2./(E*I)); % load point deflection, unit-load integral (in)
sig = max(sigx);% max normal stress anywhere (psi)
SFs = su/sig; %strength stress factor
SFk = KIC/(Y*sig*sqrt(pi*a)); %crack growth stress factor
SFf = sfatigue/sig; %fatigue stress factor
W = rho*b*trapz(x, hx); % weight (lb)
f = @(ok) repmat(' (fails this criterion)', 1, ~ok);
fprintf('Outputs:\nStress and deflection analysis:\n');
fprintf('load point deflection = %.3f in%s\n', defl, f(defl >= 1));
fprintf('max normal stress = %.2f ksi\n\n', sig/1e3);
fprintf('Safety factor results\n');
fprintf('safety factor for strength = %.1f%s\n', SFs, f(SFs >= 2));
fprintf('safety factor for crack growth = %.2f%s\n', SFk, f(SFk >= 2));
fprintf('safety factor for fatigue = %.2f%s\n\n', SFf, f(SFf >= 1.5));
fprintf('Environmental and economic factors:\n');
fprintf('weight = %.2f lb\nmaterial cost = %.2f\n', W, W*cost);
fprintf('Recyclable, %s\nResistance to fresh water corrosion, %s\nmachinability rating, %s\n', ...
  recyclable, fresh_water_resistance, machinability);
```

This design failed the crack growth safety factor criterion with *X<sub>k</sub>* = .71. Because of this, I decided to choose a different material using the Granta database.

## Second Design Iteration

My first design fails due to crack growth, therefore I focused on choosing a material with greater fracture toughness. After some quick research, I discovered that most torque wrenches are made of chrome-vanadium steel. Being that it is essentially an industry standard material for torque wrenches, I decided it would be a good starting point in finding a material for my design.

The material I chose was AISI 6150, normalized low alloy steel. The fracture toughness of AISI 6150 is more than 4x greater than the fracture toughness of the base material, M42 Steel. This will allow greater resistance against crack growth. Because Granta reports material data as a range, I chose values approximately at the middle of the range for all properties. I obtained the following results:

**Inputs (from MATLAB code):**

```matlab
name = 'AISI 6150, normalized'; % material name
M = 600; % max torque (in-lbf)
L = 16; % length from drive to where load applied (in)
h0 = 0.4; % width at the drive (x = 0) (in)
hmin = 0.15; % minimum width allowed near the load point (in)
b = 0.45; % thickness (in)
E = 30E6; % Young's modulus (psi)
nu = 0.29; % Poisson's ratio
su = 140E3; % tensile strength use yield or ultimate depending on material (psi)
KIC = 80.1E3; % fracture toughness (psi sqrt(in))
sfatigue = 85.e3; % fatigue strength from Granta for 10^5 cycles, R = -1
rho = 0.283 % density, pounds per cubic inch
cost = .6 % dollars per pound
recyclable = 'yes' % look for check mark
fresh_water_resistance = 'acceptable' % from database
machinability = 'average' % machinability rating
```

**Outputs (outputted from MATLAB script):**  
**Stress and deflection analysis**  
**load point deflection = 1.403 in**  
**max normal stress = 53.33 ksi**

**Safety factor results:**  
**safety factor for strength = 2.6**  
**safety factor for crack growth = 3.78**  
**safety factor for fatigue = 1.59**

**Environmental and economic factors:**  
**weight = 0.56 lb**  
**material cost = 0.34**  
**Recyclable, yes**  
**Resistance to fresh water corrosion, acceptable**  
**machinability rating, average**

This design meets all criteria. I played around on MATLAB by making the handle thinner with this material, but because the material is cost-effective, the benefits of making the handle slightly thinner is negligible.

## CAD Model

With a final design in mind, I used SpaceClaim to create a basic geometry for the torque wrench.

![Figure 6]({{ "/assets/images/photos/TR_fig6.png" | relative_url }})

Figure 6: My final torque wrench geometry in SpaceClaim (3D view).

![Figure 7]({{ "/assets/images/photos/TR_fig7.png" | relative_url }})

Figure 7: Technical drawing of my design in SpaceClaim with relevant dimensions

To reduce stress concentrations in my FEA, I rounded sharp edges on the drive. Similarly to the base geometry, my design is 16 inches from the start of the drive to the end of the handle. My torque wrench tapers linearly from a width of .4 inches t0 .15 inches, starting at the midpoint of the drive.

## FEA of My Torque Wrench

After creating a CAD model of my torque wrench design, I performed an Ansys static-structural analysis on it under the given conditions. Firstly, I input the isotropic elastic properties of ASIS 6150, normalized into the engineering data section of my project. Next, I created a mesh for my model.

![Figure 8]({{ "/assets/images/photos/TR_fig8.png" | relative_url }})

Figure 8: Ansys mesh of my torque wrench design.

After meshing, I added the boundary conditions using displacement and force options.

![Figure 9]({{ "/assets/images/photos/TR_fig9.png" | relative_url }})

Figure 9: FEA boundary conditions for my torque wrench design. Zero displacement condition on drive outside faces. Point force at end of handle.

After Ansys solved the system, I moved on to the post-processing step, specifically focusing on total displacement and normal stress.

![Figure 10]({{ "/assets/images/photos/TR_fig10.png" | relative_url }})

Figure 10: Total deformation for my torque wrench design

The total deformation was less than expected from hand-calculation. According to the FEA, the max deflection is .94 inches whereas my hand calculation predicted the deflection would be 1.4 inches. The discrepancy is partially because of a difference in boundary condition between the hand calculation and FEA model as described previously. There also is a small discrepancy in the location at which the taper begins. According to my hand calculation, the handle should taper for 16 inches but in my design the handle tapers for about 15.8 inches. Based on the results of the total deformation analysis, I will extend the handle to increase the deflection. In a practical sense, this will also give the user more space to place their hand.

## Final Design

![Figure 11]({{ "/assets/images/photos/TR_fig11.png" | relative_url }})

Figure 11: Relevant dimensions of final torque wrench design. The extended section is 1 inch long and has a constant width of .15 inches.

After running the new design through my MATLAB script, I obtained the following output:

**Outputs:**  
**Stress and deflection analysis**  
**load point deflection = 1.583 in**  
**max normal stress = 53.33 ksi**

**Safety factor results:**  
**safety factor for strength = 2.6**  
**safety factor for crack growth = 3.78**  
**safety factor for fatigue = 1.59**

**Environmental and economic factors:**  
**weight = 0.60 lb**  
**material cost = 0.36**  
**Recyclable, yes**  
**Resistance to fresh water corrosion, acceptable**  
**machinability rating, average**

![Figure 12]({{ "/assets/images/photos/TR_fig12.png" | relative_url }})

Figure 12: Total deformation for final torque wrench design

After extending the handle, the point load deflection meets the requirement. The hand calculation predicts a deflection of 1.59 inches whereas the Ansys simulation shows a deflection of 1.2 inches. The discrepancy between these values is likely due to the same reasons as previously stated.

![Figure 13]({{ "/assets/images/photos/TR_fig13.png" | relative_url }})

Figure 13: Normal stress for final torque wrench design. Stress is approximately equal and opposite for the side of the wrench in compression and the side in tension. Max stress is much higher than calculated due to stress concentrations at corners

![Figure 14]({{ "/assets/images/photos/TR_fig14.png" | relative_url }})

Figure 14: Magnified view of normal stress analysis in Ansys. Shows that aside from areas of high stress concentration due to joints and sharp corners, the maximum normal stress is within expected range.

## Reflection

Thinking about future considerations if this torque wrench were to be further developed for manufacture, one environmental concern would be the carbon emissions associated with treating this steel and machining the wrenches. It would also be important to reduce the amount of waste when manufacturing this product. It would be important to make as many wrenches as possible given one piece of steel stock. Another consideration would be to add a grip for the handle which would improve the aesthetics of the wrench and aid its functionality.

In order to actually put this wrench into mass manufacture, one would need to do much more reliability testing and iterating on the design. While simple models are helpful, a more detailed CAD model and FEA would also be necessary. Additionally, there is a lot of cost analysis and business knowhow associated with manufacturing anything, even something as simple as a wrench.

AI and Google notwithstanding, there are many resources out there that could help one gain the skills necessary to manufacture a torque wrench, or almost anything else for that matter. The best resources are physical books and other people in the industry with more experience.

Lifelong learning is essential for engineers because technology is constantly changing and new ideas are always coming about. Engineers must use their knowledge to make designs and improve upon old designs in order to solve real world problems. If engineers only used the solutions that have always worked and only did things the way they have always been done, no progress would ever be made. I plan to incorporate lifelong learning into my career as an engineer by connecting with others, engineer or not. Everyone has unique perspectives and knowledge to offer. Even if these things are not necessarily engineering related, they may help inspire the next great solution.