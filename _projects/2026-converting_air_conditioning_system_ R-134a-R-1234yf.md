---
layout: project
title: Air Conditioning System Conversion
description: Converting from R-123a to R-1234yf
featured: true   # change to true to always show this project on your home page
image: /assets/images/air-conditioning-diagram.png
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

For MAE 2210 Thermodynamics, we have been asked to convert an automobile air-condition system from R-134a to R-1234yf. In this system, the evaporator cooling capacity must remain the same while operating at the same evaporator temperature. Furthermore, it is assumed that both refrigerants operate under steady-state, have negligible pressure losses in the evaporator, condenser, and connecting lines, the expansion valve is isenthalpic, the compressor isentropic efficiency is 75%, and changes in kenetic and potential energy are negligible. Additionally, saturated vapor enters the compressor with zero suction superheat and saturated liquid leaves the condenser with zero liquid subcooling. The R-123a data has been supplied as well as the property tables for R-1234yf. Below is a simple diagram of the full sequence:

<img src="/assets/images/air-conditioning-diagram.png" alt="Air Conditioning Diagram" width="800" height="800">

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

| Quantities                      | State 1                | State 2                           | State 2s       | State 3                  | State 4                           |
|---------------------------------|------------------------|-----------------------------------|----------------|--------------------------|-----------------------------------|
| Pressure (bar)                  | 3.73 bar               | 13.02 bar                         |        -       | 13.02 bar                | 3.73 bar                          |
| Temperature & Phase Description | 5 degC Saturated Vapor | Saturated Liquid-Vapor (X=0.9722) |        -       | 50 degC Saturated Liquid | Saturated Liquid-Vapor (X=0.3959) |
| Enthalpy (kJ/kg)                | 366.5200 kJ/kg         | 395.9317 kJ/kg                    | 388.5788 kJ/kg | 269.8500 kJ/kg           | 296.8500 kJ/kg                    |
| Entropy (kJ/kg*K)               | 1.5987 kJ/kg*K         |                 -                 |        -       |             -            |                 -                 |
| Specific Volume (m^3/kg)        | 0.0483 m^3/kg          |                 -                 | 1.5987 kJ/kg*K |             -            |                 -                 |

<h2>Comparison of R-1234yf to R-123a</h2>




<h2>R-123a and R-1234yf Performance Comparison Chart</h2>

| Quality                                                    | R-123a       | R-1234yf      |
|------------------------------------------------------------|--------------|---------------|
| Refrigeration Effect (q,e) (kJ/kg)                         | 129.20 kJ/kg | 96.67 kJ/kg   |
| Compressor Power (W,c = m(h,2-h,1)) (kW)                   | 1.79 kW      | 1.9776 kW     |
| Cooling Coefficent of Performance (COP = Q,c / W,c)        | 3.63         | 3.2868        |
| Condenser Heat-Rejection Rate (Q,c = Q,e + W,c) (kW)       | 8.29 kW      | 8.4776 kW     |
| Compressor inlet volumetric Flow Rate (V,1 = mv,1) (m^3/h) | 10.19 m^3/h  | 11.6676 m^3/h |

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
