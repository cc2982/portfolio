---
layout: project
title: Ithaca Pedestrian Bridge
description: Building a lightweight pedestrian bridge across a narrow gorge.
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge-images/topphoto.jpg
imagealt:
---

For MAE 2020 Statics and Mechanics of Solids, we have been asked to design a lightweight pedestrian bridge across a narrow gorge. This bridge must support pedestrians safely while minimizing the amount of material used. Thermal expansion is not considered, the 30 kN load is uniformly distributed across the top of the bridge, and ridged. Each of the members are straight connected by idealized pin joints, and the truss is symmetrical about the centerline of the bridge. Below is a table outlining the design requirements:

| **Parameter**                         | **Design specification**  |
|---------------------------------------|---------------------------|
| Bridge span                           | 12 m                      |
| Truss height                          | 2.0-3.0 m                 |
| Bridge width                          | 2.0 m                     |
| Maximum vertical load                 | 30 kN                     |
| Minimum factor of safety              | 2.0                       |
| Maximum Allowable vertical deflection | 25 mm                     |
| Support conditions                    | Pin and roller            |
| Structural configuration              | Planar, pin-jointed truss |

<h2>Initial Design</h2>
To start, I decided to go with a Pratt Truss design since it is very common and mainstream, especially for a standard pedestrian bridge. Additionally, since it is common, the design is tried and true, and contractors should already have experience with a design like this. Below is a drawing of the design, with a pin and roller support. Each node/pin is labeled with a letter. 

![Initial Design]({{ "/assets/images/bridge-images/initial-truss-sketch.jpg" | relative_url }})
![Air Conditioning System]({{ "/assets/images/air-conditioning-diagram.jpg" | relative_url }})

<h2>Analysis of Loads</h2>
In order to determine which material to use, I first had to analyze the total load on the bridge. We know about the 30 kN pedestrian load (2.5 kN/m) but we must also consider the self weight. To do this, I separated these two loads, drew diagrams explaining these loads, and then created free body diagrams for each of the nodes.

![Weight Diagrams]({{ "/assets/images/bridge-images/Weightdiagram.jpg" | relative_url }})

For the pedestrian load, it is evenly distributed across the whole length of the bridge. Since the unit force per length is 2.5 kN/m and each member is 2 m, I split each member in half, (as shown in the top right with blue pen), and found that each node carries 5 kN with the nodes at the supports carrying 2.5 kN. Since the load is on the bottom, this force is only applied to the bottom nodes.
For self-weight, we assume that each of the nodes supports half of a member's weight. Below is a chart describing the self-weight at each node:

| Node   | Applied Load       |
|--------|--------------------|
| A      | 5 kN + (Ws+Wa)/2   |
| B      | Ws+Wa              |
| C      | 5 kN + (3Ws)/2     |
| D      | (3Ws+Wa)/2         |
| E      | 5 kN + (3Ws+Wa)/2  |
| F      | 3Ws/2              |
| G      | 5 kN + (3Ws+2Wa)/2 |
| H      | (3Ws+Wa)/2         |
| I      | 5 kN + (3Ws+Wa)/2  |
| J      | Ws+Wa              |
| K      | 5 kN + (3Ws)/2     |
| L      | 5 kN + (Ws+Wa)/2   |

Please note that Ws is the weight force of the straight members and Wa is the weight force of the diagonal members. 

<h2>Analysis of Nodes</h2>
To find the reaction forces, we can consider the truss as one body, and sum the applied forces with the weights of the members. By symmetry, we see that R<sub>A</sub>=R<sub>B</sub>=1/2(30kN+6W<sub>A</sub>+15<sub>S</sub>)
By exploding the truss and considering each of the nodes itself and members as just forces in tension, we have this diagram where we can find each of the internal forces:
![nodefbd](/assets/images/bridge-images/nodeFBD.jpg)
(The member forces are blue, external loads are purple, and the reaction forces are red)

For each of the nodes, I consider each one individually to find the forces at each one. They are listed in the order I found them.

**A**
![nodea]({{ "/assets/images/bridge-images/NodeA.jpg" | relative_url }})

**C**
![nodefbd]({{ "/assets/images/bridge-images/NodeC.jpg" | relative_url }})

**B**
![nodefbd]({{ "/assets/images/bridge-images/NodeB.jpg" | relative_url }})

**E**
![nodefbd]({{ "/assets/images/bridge-images/NodeE.jpg" | relative_url }})

**D**
![nodefbd]({{ "/assets/images/bridge-images/NodeD.jpg" | relative_url }})

**F**
![nodefbd]({{ "/assets/images/bridge-images/NodeF.jpg" | relative_url }})

**G**
![nodefbd]({{ "/assets/images/bridge-images/NodeG.jpg" | relative_url }})

<h2>Internal Member Forces</h2>
By symmetry, nodes H, I, J, K, and L are exactly the same, only reflected across the midline of the bridge. From this analysis, each of the internal loads of the members are tabulated below:

| Member | Internal Load                             | Equal Member |
|--------|-------------------------------------------|--------------|
| AB     | $\sqrt{2}$(12.5kN+(5Wa/2)+7Ws (Compression) | JL           |
| AC     | 12.5kN+(5Wa/2)+7Ws (Tension)              | KL           |
| CE     | 12.5kN+(5Wa/2)+7Ws (Tension)              | IK           |
| BC     | 5kN+3Ws/2 (Tension)                       | JK           |
| BE     | $\sqrt{2}$(7.5kN+(9Wa/2)+(3Ws/2)) (Tension) | IJ           |
| BD     | 20kN+5Wa+(25Ws/2) (Compression)           | HJ           |
| ED     | 2.5kN+3Ws+Wa (Compression)                | HE           |
| EG     | 20kN+(23Ws/2)+4Wa (Tension)               | GI           |
| DG     | $sqrt{2}$ (2.5kN+(3Ws/2)+(Wa/2) (Tension)   | GH           |
| DF     | 22.5kN+(13Wa/2)+14Ws (Compression)        | FH           |
| GF     | 3Ws/2 (Tension)                           |              |

Since we have the equations for the internal force of each member based on the weight force of the straight and diagonal members, we can plug these into Desmos and have sliders for the member weight forces. 

<h2>Material Selection</h2>
Looking at the possible materials, High Strength Low Allow Steel, specifically ASTM-A913 Grade 450 has the best yield strength to density ratio. ASTM-A913 Grade 450 has a yield stress of 450 MPa, so with a factor of safety of 2, the member stress must not exceed 225 MPa. After tabulating the force values into Desmos, we see that the members with the highest internal forces are FH and DF. To note, the weights of both types of members is 7860 kg/m<sup>3</sup>(A)(L)(g), where A is the cross sectional area (which is the same for both types of members), L is the respective length of the member, and g is the gravitational acceleration in m/s<sup>2</sup>. 

<h2>Cross-section Shape</h2>
Looking to cross sectional shapes, which will be same for both types of members, we start with American Standard S Shapes. In order to reduce weight, I first try S75X8.5, where the mass per length is 8.5 kg/m. In Desmos, I set up the force functions divided by the cross sectional area. (I would use 8.5 kg/m since this is a more accurate value than using the density and cross sectional area. From this we find that the highest stress, which is on members DF and FH is, is 24.6 MPa, which is much lower than the maximum stress of 225 MPa. Below is a diagram of S75X8.5:

![crosssection]({{ "/assets/images/bridge-images/crosssection.jpg" | relative_url }})
In order to confirm this shape, I need to use the method of virtual work or the unit-load method to analyze the maximum deflection. After performing this analysis using a unit load at node G, I find the equation:

![crosssection]({{ "/assets/images/bridge-images/virtualwork.jpg" | relative_url }})
By plugging in values for the materials I've selected, I find a deflection of 1.315 mm, which is much lower than the maximum 25 mm of deflection.

<h2>Mass Calculation</h2>
Since we have 15 straight sections and 6 diagonal sections, we can find the total mass by adding together all of the weights of each member:
Total mass = (15)(2m)(8.5kg/m) + (6)(2$\sqrt{2}$m)(8.5kg/m) = 399.25 kg x 2 trusses = 789.50 kg

<h2>Final Summary</h2>
In order to reduce weight as much as possible, I chose the strongest steel, ASTM-A913 Grade 450, which has a high yield strength compared to to its density. The cross sectional shape of Standard American S Shaped S75X8.5 is more than strong enough for our given parameters. Anything stronger would be unnecessary and just add more weight. The calculations become much simpler when both types of members have the same cross sectional areas and the height of the truss is 2m. Keeping the bridge as short as possible will not only reduce materials but make pedestrians more comfortable. The factor of safety is has been reached, where for this design is 9.13.
