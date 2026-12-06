---
layout: project
title: Air Conditioning System Conversion
description: Converting from R-123a to R-1234yf
featured: true   # change to true to always show this project on your home page
image: /assets/images/air-conditioning-diagram.png
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

For MAE 2210 Thermodynamics, we have been asked to convert an automobile air-condition system from R-134a to R-1234yf. In this conversion, it is assumed that both refrigerants operate under steady-state, have negligible pressure losses in the evaporator, condenser, and connecting lines, the expansion valve is isenthalpic, the compressor isentropic efficiency is 75%, and changes in kenetic and potential energy are negligible. Below is a simple diagram of the full sequence:

![Air Conditioning Diagram]({{ "/assets/images/air-conditioning-diagram.png" | relative_url }}){: .inline-image-r style="width: 200px"}

<h2>R-1234yf State Table</h2>

| Quantities                      | State 1                | State 2                           | State 2s       | State 3                  | State 4                           |
|---------------------------------|------------------------|-----------------------------------|----------------|--------------------------|-----------------------------------|
| Pressure (bar)                  | 3.73 bar               | 13.02 bar                         |        -       | 13.02 bar                | 3.73 bar                          |
| Temperature & Phase Description | 5 degC Saturated Vapor | Saturated Liquid-Vapor (X=0.9722) |        -       | 50 degC Saturated Liquid | Saturated Liquid-Vapor (X=0.3959) |
| Enthalpy (kJ/kg)                | 366.5200 kJ/kg         | 395.9317 kJ/kg                    | 388.5788 kJ/kg | 269.8500 kJ/kg           | 296.8500 kJ/kg                    |
| Entropy (kJ/kg*K)               | 1.5987 kJ/kg*K         |                 -                 |        -       |             -            |                 -                 |
| Specific Volume (m^3/kg)        | 0.0483 m^3/kg          |                 -                 | 1.5987 kJ/kg*K |             -            |                 -                 |

<h2>R-123a and R-1234yf Performance Comparison</h2>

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
