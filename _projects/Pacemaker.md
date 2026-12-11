---
layout: project
title: Pacemaker Model
image: /assets/images/photos/Pacemaker.webp
technologies: MATLAB
---
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['\\(', '\\)'], ['$', '$']],
      displayMath: [['\\[', '\\]'], ['$$', '$$']],
      processEscapes: true
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

For my Systems Dynamics course final project, we worked in small groups to analyze and model a chosen system. Further information on the divion of labor can be found [here](#division-of-labor).


## **Mending A Broken Heart**


**Topic of Interest:** The Human Heart (Cardiovascular System)

**Abstract:** 

&nbsp;&nbsp;&nbsp;&nbsp;Cardiovascular disease is a widespread issue throughout the world, diagnosing a broad range of conditions creating irregularities in people’s cardiovascular systems. Solutions like implants and other devices have been developed to support regular blood flow through the body when irregularity occurs. We chose this topic because it seemed interesting to apply what we learned this semester to something that saves lives. We will learn more about cardiovascular disease and its effects on the human condition, especially in areas such as blood pressure or the heart’s ability to pump blood. We plan to study control inputs supplied by pacemakers and the control laws that define them. We plan on making a block diagram and a Python simulation to model a heart and a pacemaker’s reaction to irregular heartbeats, modeling the system as an analog to an RC circuit.

### **Blood Flow Through the Body**

&nbsp;&nbsp;&nbsp;&nbsp;The flow of blood through the cardiovascular system follows a simple path. Oxygenated blood travels from the lungs to the Left Atrium in the heart, then to the Left Ventricle, where it is pumped to the rest of the Body, where the oxygen, nutrients, and hormones are used and exchanged for waste products. At this point the blood returns to the heart, received by the Right Atrium, then pumped back out by the Right Ventricle, to be cleaned and reoxygenated by the Lungs, at which point the cycle resets \[1\]. The kidneys and liver also play a role in cleaning and processing blood, but for the purposes of our modeling, this is the flow of the system we care about, also shown in the figure below.

![Diagram of blood flow through the heart]({{ "/assets/images/photos/blood_flow.png" | relative_url }}){:width="100%"} 

A pacemaker is used to correct an irregular heartbeat. It consists of a pulse generator and leads, which transmit the electrical impulses into the proper chambers of the heart to superimpose the proper heart beat timings over an irregular beat, forcing it back into the correct rhythm. Depending on the degree of irregularity the amount of leads and impulses transmitted changes, but generally the leads go to the right ventricles and transmit the signals from inside the heart, as shown in the image below \[2\].

![Diagram of pacemaker]({{ "/assets/images/photos/pacemaker_diagram.png" | relative_url }}){:width="100%"} 

&nbsp;&nbsp;&nbsp;&nbsp;As it applies to our model, important pressures come from arterial pressure and venous pressure, which can be thought of as the pressure with which blood is pumped out by the heart, arterial, and the pressure with which blood returns to the heart, venous pressure. Their difference is the pressure difference across the body’s blood receiving process. The pacemaker serves mainly just as an input signal, affecting the timings of the heart pressures when irregularities occur, serving to force the function back to a normal beat.


### **Heart-RC Circuit Analog**
&nbsp;&nbsp;&nbsp;&nbsp;Modeling the heart as a RC circuit as explained by the two-element Windkessel Model \[3\]. This takes the volumetric flow from the heart as a time-dependent current input. The voltage as the pressure difference between arterial pressure and venous pressure. Resistance is modeled as the vascular resistance (in units of \[mmHg s/mL\]). And, capacitance is modeled as arterial compliance (in units of \[mL/mmHg\]). There is a slight limitation of this model, in that it can’t accurately describe aortic pressure and pressure in other specific locations \[4\]. This is okay though, as we just want to investigate overall blood pressure.

#### **Circuit Diagram:**
![Circuit Diagram]({{ "/assets/images/photos/circuit_diagram.png" | relative_url }}){:width="100%"}

With $$P_v$$ and $$C$$ as constant, the ODEs describing the system can be formulated.

**Kirchoff's Current Law:**

$$
Q_h(t) = Q_R(t) + Q_C(t)
$$

**Ohm's Law through resistor:**

$$
Q_R(t) = \frac{P(t) - P_v}{R} = \frac{p(t)}{R}
$$

**Flow through capacitor:**

$$
C = \frac{dV_b}{dP}
$$

$$
Q_C(t) = \frac{dV_b}{dt} = \frac{dV_b}{dP}\,\frac{dP}{dt} = C\,\frac{dp}{dt}
$$

**Substituting and solving gives:**

$$
Q_h(t) = \frac{p(t)}{R} + C\,\frac{dp}{dt}
$$

$$
\frac{dp}{dt} + \frac{1}{RC}\,p(t) = \frac{1}{C}\,Q_h(t)
$$

This is a linear, first-order, nonhomogeneous ODE. $$Q_h$$ is the forcing input with arterial pressure $$p$$ as the system state.

**Transfer Function:**

$$
\mathcal{L}\left[\frac{dp}{dt} + \frac{1}{RC}\,p(t) = \frac{1}{C}\,Q_h(t)\right] \text{ with } p(0),\ p'(0) = 0
$$

$$
Csp(s) + \frac{p(s)}{R} = Q_h(s)
$$

$$
G(s) = \frac{p(s)}{Q_h(s)} = \frac{R}{RCs + 1}
$$

$$
\text{Pole: } s_1 = \frac{-1}{RC}, \quad \text{Time constant: } \tau = RC
$$

**State Space:**

With $$x(t) = p(t)$$, $$u(t) = Q_h(t)$$, $$y(t) = p(t)$$

$$
\dot{x}(t) = \frac{-1}{RC}\,x(t) + \frac{1}{C}\,u(t), \quad y(t) = x(t)
$$

$$
\dot{x} = Ax + Bu;\ y = Cx + Du \;\rightarrow\; A = \left[\frac{-1}{RC}\right],\ B = \left[\frac{1}{C}\right],\ C = [1],\ D = [0]
$$

**Pressure decay between heartbeats:**

Inflow, $$Q_h(t) = 0$$:

$$
\frac{dp}{dt} = \frac{-p}{RC}
$$

$$
\int_{p(t_0)}^{p(t)} \frac{1}{p}\,dp = \frac{-1}{RC}\int_{t_0}^{t} dt
$$

$$
\ln\left(\frac{p(t)}{p(t_0)}\right) = -\frac{t - t_0}{RC}
$$

$$
P(t) = P_v + \left[P(t_0) - P_v\right]e^{-(t - t_0)/(RC)}
$$

The arterial pressure exponentially decays in between heartbeats in accordance with the above equation. Irregular/infrequent heartbeats can cause a larger decrease in pressure than what is healthy for a body, so the pacemaker helps bring back an ideal heartbeat pace to facilitate a regular heartbeat.

### **Block Diagram:**
![Block Diagram]({{ "/assets/images/photos/block_diagram.png" | relative_url }}){:width="100%"} 

The block diagram for this system corresponds pretty directly to the concepts and equations stated previously. The input begins as a flow rate input on the right, flowing through the heart, modelling an actual beat. This is transformed into arterial pressure, by limiting the flow with the compliance of the arteries and an integrator transforming it into our arterial pressure. This then loops back into the system, as arterial pressure decays at a rate inverse to the vascular resistance and arterial compliance, limiting the flow allowed to generate arterial pressure, and giving us our complete block diagram.

### **Parameter Estimation**
**Heart Rate:**
Varies widely based on differences in age and physical fitness. The average adult at rest has a normal heart rate between 60 and 100 beats per minute (BPM). We will use 75 BPM as a normal heart rate and 40 BPM as a slow heart rate \[5\], \[6\].


**Volumetric Flow Rate (Q):**
Average cardiac output ranges between 4-8 liters per minute for a person at rest \[7\], \[8\]. For the purpose of our model, we are most concerned with correcting bradycardia, which is associated with a low cardiac output. Thus, we will set Q=3 L/min to model the heart of someone with bradycardia.


**Vascular Resistance (R):**
A normal range of values for systemic vascular resistance (SVR) is 0.600 to 0.900 mmHg·s/mL. For the purposes of our model, we will assume a constant resistance equal to the midpoint of the normal range, 0.750 mmHg·s/mL, to isolate the effects of irregular heartbeats and pacemaker intervention \[9\].


**Arterial Compliance (C):**
Arterial compliance essentially refers to the elasticity of the body’s arteries. Arterial compliance ranges from 0.74 to 2.44 mL/mm Hg (mean, 1.57 +/- 0.38 mL/mm Hg). Bradycardia is typically associated with more compliant arteries. For our model, we will set arterial compliance to 2mL/mmHg \[10\].

**Venous Pressure (Pv):**
A normal central venous pressure reading is between 8 to 12 mmHg. A missed or slow heartbeat causes an increase in this value because no blood pumps out to the body, but blood is returning to the heart. For our model we will use Pv=12mmHg \[11\].

**Initial Arterial Pressure (P0):**
The initial arterial pressure is set to 120 mmHg, corresponding to a typical systolic blood pressure in healthy adults \[12\].

**Stroke Volume (SV):**
Stroke volume ranges between about 60-100mL, with the average value typically estimated at about 70mL. Stroke volume is not significantly altered with bradycardia \[13\], \[14\].


**Ejection Duration (Ts):**
Left ventricular ejection time (LVET) is the time during which blood is pumped out of the left ventricle during a heartbeat cycle. LVET varies based on age, heart rate, and other factors, with an estimated range of 292 ± 23 ms. For our model, we will set the ejection duration to 0.315 s, corresponding to the upper end of this reported interval \[15\].

**Minimum Pacing Rate:**
The minimum pacing rate defines the maximum allowable time between detected heartbeats before the pacemaker delivers a stimulus. Pacemakers are commonly programmed with a lower rate limit of 60 BPM. Bradycardia is generally defined as a resting heart rate below 60 BPM. Selecting 40 BPM for our slow heart rate and 60 BPM for our minimum pacing rate provides a sufficiently pronounced disturbance to investigate reduced cardiac output, decreased arterial pressure, and the effectiveness of pacemaker intervention. This is a simulation test condition, not a universal threshold for requiring a pacemaker \[16\], \[17\].

**Refractory Period (Tref):**
A person’s heartbeat is controlled by a system called the cardiac conduction system. The cardiac conduction system sends electrical signals across the heart, triggering the heart to beat and dictating the rate and rhythm at which the heart beats \[18\]. Once the cardiac conduction system sends an electrical signal across the heart, there is a period of time for which it cannot initiate another electrical signal. This period of time is called the refractory period. For an average adult, the refractory period lasts for about 300ms. For people with bradycardia, this value will be higher, around 375ms \[19\].

**Capture Rate:**
A capture rate of 100% is assumed to model ideal pacemaker operation and isolate the effects of heartbeat timing without introducing device failure \[20\].

**Simulation Time Step (dt):**
A time step of 0.001 s is selected to provide sufficient numerical resolution for the continuous-time state-space simulation using SciPy's lsim function \[21\].

**Model Parameters:**

- R = .750 mmHg·s/mL (Vascular resistance)
- C = 2 mL/mmHg (Arterial compliance)
- Pv = 12 mmHg (Venous pressure)
- P0 = 120 mmHg (Initial arterial pressure)
- SV = 70 mL (Stroke volume)
- Ts = .315 s (Ejection duration)
- HR = 75 BPM (Normal heart rate)
- HR_slow = 40 BPM (Slow heart rate)
- HR_pace = 60 BPM (Minimum pacing rate)
- T_ref = .375 s (Refractory period)
- Capture rate = 100% (Successful pacemaker stimulation)
- T = 20 s (Simulation duration)
- dt = 0.001 s (Simulation time step)
- t_start = 5 s (Start of abnormal rhythm)
- t_end = 15 s (End of abnormal rhythm)
- t_miss = 8 s (Missed heartbeat time)

### **Simulation Analysis and Results:**

To model the system described by our ODEs and state space model, we represent each heartbeat with a specific flow pulse $$q_b$$ at time $$t_k$$ with the following:

$$
Q_h(t) = \sum_{k=0}^{N} q_b(t - t_k)
$$


With stroke volume $$SV$$ and ejection duration $$T_s$$, this is the pulse function:

$$
q_b(\Delta t) =
\begin{cases}
\dfrac{2SV}{T_s}\sin^2\left(\dfrac{\pi \Delta t}{T_s}\right), & 0 \le \Delta t \le T_s \\
0, & \text{otherwise}
\end{cases}
$$


The integral of $$q_b$$ over time $$T_s$$ therefore equals $$SV$$ such that each beat ejects the same volume. The pacemaker was modeled as a simple controller that looks at the time since the most recent heartbeat. If a heartbeat doesn’t occur as often as it should, the pacemaker then generates an additional heartbeat, assuming the pacemaker excites the heart as expected. Each of these generated heartbeats is modeled as having the same blood flow as a regular heartbeat.

Blood flow is therefore not modeled as a continuous sinusoidal input function, but instead as short pulses over a specific duration of time. Each pulse is modeled as a sin squared function for a smooth increase and decrease in blood flow.

To investigate the cardiovascular system’s response to a given irregular heartbeat and pacemaker intervention, we developed a Python script to visualize what happens. We take the above analysis and models, to take blood flow as a time dependent input and we find the resulting arterial pressure.

We looked into 4 scenarios of a regular heartbeat, bradycardia, a missed heartbeat, and then bradycardia with pacemaker implementation. The goal of this was to be able to visualize what happens to arterial pressure using our model when irregular heartbeats happen.

The graph below shows the simulated response to the four conditions stated above. The left column shows the volumetric blood flow from each heart beat, the middle column shows where heartbeats occur (blue is regular, orange is pacemaker initiated), and the right column shows the arterial pressure using the models described above. The abnormal conditions were introduced between 5 and 15 seconds (the grey region).

![Simulation 1]({{ "/assets/images/photos/pacemaker_sim1.png" | relative_url }}){:width="100%"} 

Overall, the graphs above show how heartbeat timing can lead to a loss in arterial pressure, but that pacemaker intervention can help mitigate those negative effects. We also see that the longer there is no intervention, arterial pressure will continue to drop. Although the model is simplified, the graphs above clearly demonstrate how feedback control is important in pacemakers.

The graph below shows absolute arterial pressure for 4 key scenarios. The shaded region indicates the disturbance window. For uncorrected slow heartbeat, blood pressure falls below 40mmHg (out of healthy range). With correction via pacemaker, blood pressure remains above 60mmHg (within healthy range) at all times.

![Simulation 2]({{ "/assets/images/photos/pacemaker_sim2.png" | relative_url }}){:width="100%"} 

The graph below shows arterial pressure for missed heartbeat with and without pacemaker. Arterial pressure for regular heart beat included for reference. Missed beat occurs at approximately 8 seconds. Without pacemaker, arterial pressure falls below 50mmHg and at 10 seconds is approximately 10mmHg below reference. With pacemaker intervention, arterial pressure remains above 60mmHg and at 10 seconds is within 1mmHg of reference. 

![Simulation 3]({{ "/assets/images/photos/pacemaker_sim2.png" | relative_url }}){:width="100%"} 

## **Division of Labor**

Bilal Mahmood: Worked on creating the simulation for the heart as an RC circuit. Taking away the understanding that even abstract systems can be simplified in a way such that it can be simulated (human system to a circuit).

Ira Geller: Worked on creating the ODEs and state space model of the heart as an RC circuit. Taking away that pacemakers are one of the many devices in our lives that use system dynamics to drive a certain desirable output.

Yhanna Priester: Worked on finding realistic values for the various electric analogues to electric circuits for the heart and helped create the simulation. Taking away that it’s sometimes hard to simplify systems because coming up with realistic parameters poses many challenges.

Gabe Anagnoson: Worked on establishing the connection between RC circuits and the human heart. Also created the block diagram. Taking away that pacemakers are a really interesting engineering device and something I might want to work on in my career.

## **References**

\[1\] Wikipedia Contributors, “Heart,” Wikipedia, Mar. 1, 2019. [Online]. Available: [https://en.wikipedia.org/wiki/Heart](https://en.wikipedia.org/wiki/Heart).

\[2\] Mayo Clinic, “Pacemaker,” 2025. [Online]. Available: [https://www.mayoclinic.org/tests-procedures/pacemaker/about/pac-20384689](https://www.mayoclinic.org/tests-procedures/pacemaker/about/pac-20384689).

\[3\] N. Westerhof, J.-W. Lankhaar, and B. E. Westerhof, “The arterial Windkessel,” Medical & Biological Engineering & Computing, vol. 47, no. 2, pp. 131–141, Feb. 2009, doi: 10.1007/s11517-008-0359-2.

\[4\] Y. Shi, P. Lawford, and R. Hose, “Review of zero-D and 1-D models of blood flow in the cardiovascular system,” Biomedical Engineering Online, vol. 10, art. no. 33, Apr. 2011, doi: 10.1186/1475-925X-10-33.

\[5\] Cleveland Clinic, “Tachycardia,” [Online]. Available: [https://my.clevelandclinic.org/health/diseases/22108-tachycardia](https://my.clevelandclinic.org/health/diseases/22108-tachycardia).

\[6\] Mayo Clinic, “Bradycardia: Symptoms and causes,” [Online]. Available: [https://www.mayoclinic.org/diseases-conditions/bradycardia/symptoms-causes/syc-20355474](https://www.mayoclinic.org/diseases-conditions/bradycardia/symptoms-causes/syc-20355474).

\[7\] Cleveland Clinic, “Cardiac output,” [Online]. Available: [https://my.clevelandclinic.org/health/diagnostics/23344-cardiac-output](https://my.clevelandclinic.org/health/diagnostics/23344-cardiac-output).

\[8\] “Physiology, cardiac output,” StatPearls, Treasure Island, FL, USA: StatPearls Publishing. [Online]. Available: [https://www.ncbi.nlm.nih.gov/books/NBK470455/](https://www.ncbi.nlm.nih.gov/books/NBK470455/).

\[9\] “Right heart catheterization in clinical practice: A review of basic physiology and important issues relevant to interpretation,” American Journal of Cardiovascular Disease, vol. 13, pp. 122–137, 2023. [Online]. Available: [https://pmc.ncbi.nlm.nih.gov/articles/PMC10352814/](https://pmc.ncbi.nlm.nih.gov/articles/PMC10352814/).

\[10\] “Noninvasive method for determination of arterial compliance using Doppler echocardiography and subclavian pulse tracings: Validation and clinical application of a physiological model of the circulation,” Circulation, vol. 89, no. 6, pp. 2688–2699, Jun. 1994, doi: 10.1161/01.CIR.89.6.2688.

\[11\] “Physiology, central venous pressure,” StatPearls, Treasure Island, FL, USA: StatPearls Publishing. [Online]. Available: [https://pubmed.ncbi.nlm.nih.gov/30137777/](https://pubmed.ncbi.nlm.nih.gov/30137777/).

\[12\] Cleveland Clinic, “Blood pressure,” [Online]. Available: [https://my.clevelandclinic.org/health/diagnostics/17649-blood-pressure](https://my.clevelandclinic.org/health/diagnostics/17649-blood-pressure).

\[13\] Cardiovascular Physiology Concepts, “Cardiac output,” [Online]. Available: [https://cvphysiology.com/cardiac-function/cf002](https://cvphysiology.com/cardiac-function/cf002).

\[14\] “Physiology, stroke volume,” StatPearls, Treasure Island, FL, USA: StatPearls Publishing. [Online]. Available: [https://www.ncbi.nlm.nih.gov/books/NBK547686/](https://www.ncbi.nlm.nih.gov/books/NBK547686/).

\[15\] “Age- and sex-based normal reference ranges of the cardiac time intervals: The Copenhagen City Heart Study,” [Online]. Available: [https://pmc.ncbi.nlm.nih.gov/articles/PMC11946970/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11946970/).

\[16\] “An approach towards individualized lower rate settings for pacemakers,” Heart Rhythm O2, vol. 1, pp. 390–393, 2020, doi: 10.1016/j.hroo.2020.09.004.

\[17\] American Heart Association, “Bradycardia: Slow heart rate,” [Online]. Available: [https://www.heart.org/en/health-topics/arrhythmia/about-arrhythmia/bradycardia--slow-heart-rate](https://www.heart.org/en/health-topics/arrhythmia/about-arrhythmia/bradycardia--slow-heart-rate).

\[18\] National Heart, Lung, and Blood Institute, “How the heart beats,” [Online]. Available: [https://www.nhlbi.nih.gov/health/heart/heart-beats](https://www.nhlbi.nih.gov/health/heart/heart-beats).

\[19\] “Effect of bradycardia on dispersion of ventricular refractoriness,” 1985. [Online]. Available: [https://pubmed.ncbi.nlm.nih.gov/3984859/](https://pubmed.ncbi.nlm.nih.gov/3984859/).

\[20\] C.-P. Lau and C.-W. Siu, “Pacing technology: Advances in pacing threshold management,” Journal of Zhejiang University Science B, vol. 11, no. 8, pp. 634–638, Aug. 2010, doi: 10.1631/jzus.B1001016.

\[21\] SciPy Developers, “scipy.signal.lsim,” SciPy Documentation. [Online]. Available: [https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.lsim.html](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.lsim.html).