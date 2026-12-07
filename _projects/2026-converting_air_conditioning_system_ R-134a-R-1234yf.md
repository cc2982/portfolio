---
layout: project
title: Air Conditioning System Conversion
description: Converting from R-123a to R-1234yf
featured: true   # change to true to always show this project on your home page
image: /assets/images/air-conditioning-diagram.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

For MAE 2210 Thermodynamics, we have been asked to convert an automobile air-condition system from R-134a to R-1234yf. In this system, the evaporator cooling capacity must remain the same while operating at the same evaporator temperature. Furthermore, it is assumed that both refrigerants operate under steady-state, have negligible pressure losses in the evaporator, condenser, and connecting lines, the expansion valve is isenthalpic, the compressor isentropic efficiency is 75%, and changes in kenetic and potential energy are negligible. Additionally, saturated vapor enters the compressor with zero suction superheat and saturated liquid leaves the condenser with zero liquid subcooling. The R-123a data has been supplied as well as the property tables for R-1234yf. Below is a simple diagram of the full sequence:


![Air Conditioning System]({{ "/portfolio/assets/images/air-conditioning-diagram.jpg" | relative_url }}){: .inline-image-l}


![Air Conditioning System](/portfolio/assets/images/air-conditioning-diagram.jpg)

<h2>Pressure:</h2>
Since the refrigerant is a saturated vapor at State 1 and the evaporator exit temperature is T<sub>e</sub>=5°C, we can use the R-1234yf Temperature Table to find the evaporator pressure

<p align="center">P<sub>e</sub>(T<sub>e</sub>) = P<sub>e</sub>(5°C) = 3.73 bar.</p>

Because the pressure does not change between the expansion valve and compressor,

<p align="center">P<sub>e</sub> = P<sub>1</sub> = P<sub>4</sub> = 3.73 bar.</p>

After the compressor does work to the refrigerant, it goes to the condenser, which is at T<sub>c</sub> = 50°C. Since it is a saturated liquid, we use the same R-1234yf table and see that the pressure at the evaporator is 

<p align="center">P<sub>c</sub>(T<sub>c</sub>) = P<sub>c</sub>(50°C) = 13.02 bar.</p>
Because the pressure does not change between the compressor and expansion valve,
<p align="center">P<sub>c</sub> = P<sub>3</sub> = P<sub>2</sub> = 13.02 bar.</p>

The compression ratio for this compressor-expansion valve system is 
<p align="center">r<sub>p</sub> = P<sub>2</sub>/P<sub>1</sub> = 13.02 bar/3.73 bar = 3.49.</p>

<h2>State Quantities:</h2>
**State 1:**
These values can be found directly from the R-1234yf table where R-1234yf as a saturated vapor at 5°C has the properties:
<p align="center">h<sub>1</sub> = h<sub>f,1</sub> = 366.52 kJ/kg, v<sub>1</sub> = 0.0482 m<sup>3</sup>/kg, s<sub>1</sub> = 1.5987 kJ/kg*K.</p>

**State 3:**
We know that State 3 is at 50°C and the refrigerant is a saturated liquid. Thus, the enthalpy can be taken from the table as
<p align="center">h<sub>3</sub> = h<sub>g,3</sub> = 269.8 kJ/kg.</p>

**State 4:**
From the system description, the expansion valve is isenthalpic, meaning
<p align="center">h<sub>4</sub> = h<sub>3</sub> = 269.8 kJ/kg.</p>
In order to find the quality of the liquid-vapor mixture at State 4, we must use the equation
<p align="center">h<sub>4</sub> = h<sub>f,4</sub>+X(h<sub>g,4</sub>-h<sub>f,4</sub>).</p>
Using substitution from the table,
<p align="center">269.85 kJ/kg = 206.5002 kJ/kg + X(366.5150 kJ/kg-206.5002 kJ/kg), where X = 0.3959 or 39.59%.</p>

**State 2s:**
Since State 2 has is not isentropic and the isentropic compressor efficiency is 
<p align="center">&mu;<sub>c</sub>=75%,</p>
we need to first consider an isentropic State 2 before the actual State 2. When State 2 is considered to be isentropic,
<p align="center">s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/kg*K.</p>

Going to the R-1234yf Property Tables, we see that we need to interpolate to find our missing values:

| s<sub>g</sub> (kJ/kg*K)  | s<sub>f</sub> (kJ/kg*K) | h<sub>g</sub> (kJ/kg) | h<sub>f</sub> (kJ/kg) | P (bar) |
|--------------------------|-------------------------|-----------------------|-----------------------|---------|
| 1.2309 kJ/kg*K           | 1.6092 kJ/kg*K          | 269.7354 kJ/kg        | 391.9461 kJ/kg        |13.00 bar|
|                          |                         |                       |                       |13.02 bar|
| 1.2338 kJ/kg*K           | 1.6093 kJ/kg*K          | 270.7084 kJ/kg        | 392.2233 kJ/kg        |13.20 bar|

After interpolation, the values become as such:

| s<sub>g</sub> (kJ/kg*K)  | s<sub>f</sub> (kJ/kg*K) | h<sub>g</sub> (kJ/kg) | h<sub>f</sub> (kJ/kg) | P (bar)   |
|--------------------------|-------------------------|-----------------------|-----------------------|-----------|
| 1.2309 kJ/kg*K           | 1.6092 kJ/kg*K          | 269.7354 kJ/kg        | 391.9461 kJ/kg        | 13.00 bar |
| 1.2312 kJ/kg*K           | 1.6092 kJ/kg*K          | 269.8337 kJ/kg        | 391.9738 kJ/kg        | 13.02 bar |
| 1.2338 kJ/kg*K           | 1.6093 kJ/kg*K          | 270.7084 kJ/kg        | 392.2233 kJ/kg        | 13.20 bar |

Since s<sub>2s</sub> = 1.5987 kJ/kg*K, the refrigerant at State 2 is still in a saturated liquid-vapor mixture. Thus, we need to find the quality to solve for h<sub>2s</sub>:
<p align="center">X = (s<sub>2s</sub> - s<sub>g</sub>)/(s<sub>f</sub> - s<sub>g</sub>) = 0.9722 = 97.22%.</p>

Using the formula:
<p align="center">h<sub>2s</sub> = h<sub>g,2</sub> + X(h<sub>f,2</sub> - h<sub>g,2</sub>),</p>

we find that:
<p align="center">h<sub>2s</sub> = 269.8337 kJ/kg + 0.9722(391.9738 kJ/kg - 269.8337 kJ/kg) = 388.5788 kJ/kg.</p>

**State 2**

Since the isentropic effencicy is
<p align="center">&mu;<sub>c</sub>=75%,</p>

We can solve for h<sub>2</sub> with
<p align="center">&mu;<sub>c</sub> = 0.75 = (h<sub>2s</sub> - h<sub>1</sub>)/(h<sub>2</sub> - h<sub>1</sub>) = (388.5788 kJ/kg - 366.5200 kJ/kg)/(h<sub>2</sub> - 366.5200 kJ/kg),</p>

where 
<p align="center">h<sub>2</sub> = 395.9317 kJ/kg.</p>

Below is a consolidated chart of the values from above:
<h2>R-1234yf State Table</h2>

| Quantities                          | State 1                | State 2                           | State 2s       | State 3                  | State 4                           |
|-------------------------------------|------------------------|-----------------------------------|----------------|--------------------------|-----------------------------------|
| Pressure (bar)                      | 3.73 bar               | 13.02 bar                         |        -       | 13.02 bar                | 3.73 bar                          |
| Temperature & Phase Description (°C)| 5°C Saturated Vapor    | Saturated Liquid-Vapor (X=0.9722) |        -       | 50°C Saturated Liquid    | Saturated Liquid-Vapor (X=0.3959) |
| Enthalpy (kJ/kg)                    | 366.5200 kJ/kg         | 395.9317 kJ/kg                    | 388.5788 kJ/kg | 269.8500 kJ/kg           | 296.8500 kJ/kg                    |
| Entropy (kJ/kg*K)                   | 1.5987 kJ/kg*K         |                 -                 | 1.5987 kJ/kg*K |             -            |                 -                 |
| Specific Volume (m<sup>3</sup>/kg)  | 0.0483 m<sup>3</sup>/kg|                 -                 | 1.5987 kJ/kg*K |             -            |                 -                 |

<h2>Comparison of R-1234yf to R-123a</h2>

To calculate the refrigeration effect at the evaporator q<sub>e</sub>,
<p align="center">q<sub>e</sub> = h<sub>1</sub> - h<sub>4</sub> = 366.5200 kJ/kg - 296.8500 kJ/kg = 96.67 kJ/kg.</p>

To find the compressor power W<sub>c</sub>, we need to find the mass flow rate m. Since we need the evaporator cooling capacity to equal Q<sub>e</sub> = 6.50 kW,
<p align="center">m = Q<sub>e</sub>/q<sub>e</sub> = 6.50 kW/96.67 kJ/kg = 0.06724 kg/s.</p>

The compressor power W<sub>c</sub> can be found with 
<p align="center">W<sub>c</sub> = m(h<sub>2</sub> - h<sub>1</sub>) = 0.06724 kg/s(395.9317 kJ/kg - 366.5200 kJ/kg) = 1.9776 kW.</p>

The cooling coefficient of performance (COP) equals the evaporator cooling capacity over the compressor power where
<p align="center">COE<sub>R</sub> = Q<sub>e</sub>/W<sub>c</sub> = 6.50 kW/1.9776 kW = 3.2868.</p>

The condenser-heat-rejection rate is calculated by adding the compressor power to the evaporator cooling capacity:
<p align="center">Q<sub>c</sub> = Q<sub>e</sub> + W<sub>c</sub> = 6.50 kW + 1.9776 kW = 8.4776 kW.</p>

The compressor inlet volumetric flow rate V<sub>1</sub> is found by
<p align="center">V<sub>1</sub> = m(v<sub>1</sub>) = (0.06724 kg/s)(0.0482 m<sup>3</sup>/kg) = 0.003241 m<sub>3</sub>/s = 11.6676 m<sub>3</sub>/h</p>

Below is a table of the values from above:
<h2>R-123a and R-1234yf Performance Comparison Chart</h2>

| Quality                                                                                | R-123a       | R-1234yf                     |
|----------------------------------------------------------------------------------------|--------------|------------------------------|
| Refrigeration Effect (q<sub>e</sub>) (kJ/kg)                                           | 129.20 kJ/kg | 96.67 kJ/kg                  |
| Mass Flow Rate (kg/s)                                                                  |0.05031 kg/s  | 0.06724 kg/s                 |
| Compressor Power (W<sub>c</sub> = m(h<sub>2</sub>-h<sub>2</sub>)) (kW)                 | 1.79 kW             | 1.9776 kW             |
| Cooling Coefficient of Performance (COP = Q<sub>e</sub>/W<sub>c</sub>)                 | 3.63                | 3.2868                |
| Condenser Heat-Rejection Rate (Q<sub>c</sub> = Q<sub>e</sub> + W<sub>c</sub>) (kW)     | 8.29 kW             | 8.4776 kW             |
| Compressor Inlet Volumetric Flow Rate (V<sub>1</sub> = m<sub>1</sub>) (m<sup>3</sup>/h)|10.19 m<sup>3</sup>/h|11.6676 m<sup>3</sup>/h|

<h2>Evaluation</h2>

The required refrigerant mass flow rate increases by 33.65%, where R-123a only needs 0.05031 kg/s while R-1234yf requires 0.06724 to operate at 6.50 kW evaporator cooling capacity.
The compressor inlet volumetric flow rate increases 14.50%, where R-123a flows at a rate of 10.19 m<sup>3</sup>/h where R-1234yf flows at a rate of 11.6676 m<sup>3</sup>/h.
If the compressor speed and volumetric efficiency are the same between both refrigerants,
<p align="center">V<sub>1</sub> = &mu;<sub>v</sub>V<sub>d</sub>N.</p>
Taking the ratio for both refrigerants,
<p align="center">V<sub>d,1234yf</sub> / V<sub>d,123a</sub> = V<sub>1,1234yf</sub> / V<sub>1,123a</sub> = 11.6676 m<sup>3</sup>/h / 10.19 m<sup>3</sup>/h = 1.145.</p>
Hence, the compressor displacement would need to be increased by a factor of 1.145.
The compressor power required increased from 1.79 kW to 1.9776 kW, a 10.48% increase. More energy is needed to power the compressor.
The coefficient of performance decreases from 3.63 to 3.2868, a 9.45% decrease. The new refrigerant is worse at absorbing energy per compressor work than the old refrigerant. 
The condenser heat-rejection requirement changes from 8.29 kW to 8.4776 kW, a 2.26% increase, thus, more energy must be removed from the refrigerant in the condenser.
The compressor and condenser pressure decreases from 13.189 bar to 13.02 bar, about 0.169 bar. The expansion valve and evaporator pressure increases from 3.626 bar to 3.73 bar, about 0.104 bar.
<br>
<br>
By changing the refrigerant, the compressor would need to become "stronger" since more energy is required to produce the same cooling capacity and maintain the same evaporator temperature (from 8.29 kW to 8.4776 kW). Additionally, the car's radiator would need to displace more heat than before (from 8.29 kW to 8.4776 kW). Also, the required mass flow rate of R-1234yf is greater than R-123a, meaning, most likely, the system's low and high pressure lines may need to be increased in diameter to account for the additional refrigerant. While R-1234yf may have reduced environmental impact, it requires more energy to operate, and has a lower coefficient of performance of 3.2868 when compared to R-123a which has a COP of 3.63.
