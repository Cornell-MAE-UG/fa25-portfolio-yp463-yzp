---
layout: project
title: Torque Wrench Design
image: /assets/images/photos/Pacemaker.webp
technologies: MATLAB, Ansys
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

We were provided with a base design to start from, however this design did not meet all requirements. According to hand calculations, the base design will fail via load point deflection (0.421 inch, lower than allowed) and max normal stress ( 35.56 ksi, higher than allowed)

## Ansys Model of Base Geometry

To start, I downloaded the CAD file for the base geometry and did an Ansys static-structural analysis using the given loading.

![Figure 1]({{ "/assets/images/photos/TR_fig1.png" | relative_url }})

*Figure 1: Meshing step for base geometry. Shaft was sized with element size .25 inch. The drive was sized with element size .06 inch.*

![Figure 2]({{ "/assets/images/photos/TR_fig2.png" | relative_url }})

*Figure 2: Boundary conditions for base geometry. Zero displacement condition on the top part of the drive. Force applied at the end of the shaft. To calculate the force, I input T/L for torque T and moment arm length L.*

![Figure 3]({{ "/assets/images/photos/TR_fig3.png" | relative_url }})

*Figure 3: Deformation for base geometry. Max deflection is .515 inch. This is higher than expected from hand calculations, however the boundary conditions in Ansys are slightly different from the boundary conditions for the hand calculations. In the hand calculations we assume the handle is clamped but for the FEM analysis we assume the drive is clamped.*

![Figure 4]({{ "/assets/images/photos/TR_fig4.png" | relative_url }})

*Figure 4: Normal Stress for base geometry. Base geometry fails by normal stress as expected, but the normal stress is much higher than predicted by hand calculations.*

The particularly high normal stress is caused by stress concentration at corners and regions where bodies are joined. This is not captured by hand calculations. However, the maximum normal stress outside of regions with high stress concentrations is approximately 36 ksi as expected.

![Figure 5]({{ "/assets/images/photos/TR_fig5.png" | relative_url }})

*Figure 5: Magnified view of normal stress analysis, highlighting areas of high stress concentrations and regions of maximum normal stress outside of these areas.*

## First Design Iteration

From the FEM on the base design, one key observation I had was that the normal stress far undershot the maximum allowable normal stress down the length of the handle away from the drive. From my hand calculation setup, load point deflection increases with decreasing cross sectional area. This means that for my design, I can increase the load point deflection while also saving on cost and weight by reducing the cross sectional area of the handle as the distance from the drive increases. Because of this, I planned to make my handle taper. The first iteration of my design was a torque wrench which uses the same materials as the base design, but features a tapered handle.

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
x = linspace(0, L, 4001); % stations measured from the drive (in)
s = L - x; % distance from the load point (in)
hx = hmin + (h0 - hmin)*s/L; % linear taper: h0 at the drive, hmin at the load point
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

```text
Stress and deflection analysis
load point deflection = 1.403 in
max normal stress = 53.33 ksi

Safety factor results:
safety factor for strength = 2.6
safety factor for crack growth = 3.78
safety factor for fatigue = 1.59

Environmental and economic factors:
weight = 0.56 lb
material cost = 0.34
Recyclable, yes
Resistance to fresh water corrosion, acceptable
machinability rating, average
```

This design meets all criteria. I played around on MATLAB by making the handle thinner with this material, but because the material is cost-effective, the benefits of making the handle slightly thinner is negligible.

## CAD Model

With a final design in mind, I used Fusion 360 to create a basic geometry for the torque wrench.