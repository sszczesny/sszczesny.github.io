---
title: "Generative Design Project"
order: 4
excerpt: "Designing a Skateboard Truck"
header:
  image: /assets/img/skateboardrendering.png
  teaser: /assets/img/skateboardrendering.png
gallery:
  - url: /assets/img/skateboardrendering.png
    image_path: /assets/img/skateboardrendering.png
    alt: "Final generatively designed skateboard truck assembly"
---

# Project Design Overview

The purpose of this project was to use generative design to design an efficient and lightweight skateboard truck hanger for an electric skateboard. This hanger serves to connect the wheels to the board, withstand rider and turning loads, and attach to a brushless DC motor. This component is typically made of metal and was designed in Fusion as such, but was printed out of nylon using the pSLS printer to evaluate its fit and functionality.

## Generative Design Process

### Original Assembly

Several steps were taken throughout the generative design process. The starting assembly consisted of the original skateboard truck and motor system with an unoptimized hanger. From the original assembly, preserve and obstacle geometries were carefully defined to determine which components of the original hanger needed to be included in the updated design and which areas needed to remain clear.

![Original Assembly](/assets/img/originalassembly.png)

*Figure 1. Original skateboard truck and motor assembly prior to generative design.*

### Preserve Geometry

The original hanger was split into several separate bodies to isolate the functional interfaces that needed to maintain their original geometry and dimensions.

The green preserve geometries selected were the ends of both axles, the pivot cup interface, the motor mounting plate, and the kingpin cutout and bushing seat. Preserving these geometries ensured that the newly generated hanger would remain compatible with the existing skateboard components. The original hanger was not preserved after the kingpin cutout and axles were saved to allow generative design to create a more efficient structure.

![Preserve Geometry](/assets/img/preserve.png)

*Figure 2. Preserve geometries selected to maintain the functional interfaces of the original skateboard truck.*

### Obstacle Geometry

Obstacle geometries were selected to prevent material from being generated in areas occupied by other components of the skateboard assembly. These included the wheels, motor, pulleys, belt, bushings, baseplate, and hardware.

![Obstacle Geometry](/assets/img/obstacles.png)

*Figure 3. Obstacle geometries defined for the skateboard truck generative design study.*

Additional obstacles were created to account for the surrounding space occupied by the skateboard deck and ground. These geometries helped limit the overall size of the generated hanger and prevent material from extending into areas that could interfere with the operation of the skateboard.

### Structural Loads and Constraints

Several forces were applied to the preserve geometries to simulate the loads that the hanger would experience during operation. These included forces associated with rider weight, turning, motor torque, belt tension, acceleration, and braking.

![Forces Applied](/assets/img/forces.png)

*Figure 4. Visualization of the forces applied to the preserve geometries in the generative design study.*

### Load Calculations and Assumptions

The forces applied throughout the generative design study were calculated to represent the loads that an electric skateboard truck would experience. Several assumptions were made about the weight of the rider, acceleration of the skateboard, and operation of the motor and belt system. It was assumed that the rider's mass was 90 kg.

#### Gravity and Rider Weight (Left and Right Vertical Loads)

Gravity was applied to account for the weight of the hanger itself. The weight of the rider was calculated using the equation F = mg. A rider mass of 90 kg resulted in a total force of 882.9 N. To account for uneven weight distribution during riding, a conservative assumption was made that the entire weight of the rider could be supported by a single truck. This force was divided evenly between the two wheels, resulting in 450 N per wheel. These forces were applied vertically at the ends of the axle to represent the loads transferred from the ground through the wheels.

#### Lateral Forces

Lateral forces were applied to account for the loads experienced by the hanger when the rider turns. A lateral acceleration of approximately 0.25g was assumed. Using the equation F = ma, the total lateral force was calculated to be 90 × 0.25 × 9.81 = 220.73 N. This force was divided evenly between the two wheels, resulting in approximately 110 N applied at each end of the axle.

#### Motor Weight

The weight of the brushless DC motor was also included because the motor mounting plate is integrated into the hanger. The mass of the motor was assumed to be approximately 0.9 kg. Using the equation F = mg, the weight of the motor was calculated to be 0.9 × 9.81 = 8.83 N, which was rounded to 9 N. This force was applied as a remote force at the approximate center of mass of the motor. Applying a remote force allowed the bending moment created by the distance between the motor's center of mass and the mounting plate to also be accounted for.

#### Motor Reaction Torque

A moment was applied to the motor mounting plate to account for the reaction torque created by the motor during operation. The torque required at the driven wheel was calculated using the equation τ = Fr. With a wheel diameter of 90 mm and a traction force of approximately 265 N, the torque at the wheel was calculated to be 265 × 0.045 = 11.93 N·m. A gear reduction ratio of 3:1 was initially assumed, resulting in a required motor torque of 11.93 / 3 = 3.98 N·m. This value was rounded to 4 N·m, or 4,000 N·mm, and applied as a moment about the rotational axis of the motor.

#### Belt Tension Forces

Forces were applied to account for the tension in the belt connecting the motor pulley to the driven wheel pulley. The pitch radius of the motor pulley was calculated using the equation r = Np / (2π), where N is the number of teeth on the pulley and p is the pitch of the belt. Using an initially assumed 12-tooth motor pulley and a belt pitch of 5 mm, the pitch radius was calculated to be 9.55 mm.

The difference between the tension in the tight and slack sides of the belt was calculated using the equation τ = (T_tight − T_slack)r. Using the calculated motor torque of 4,000 N·mm, the difference in tension was determined to be 4,000 / 9.55 = 419 N. A slack-side tension of 50 N was assumed, resulting in a tight-side tension of 469 N.

Assuming the two sides of the belt were approximately parallel, the total force acting on each pulley was calculated by adding the tight-side and slack-side tensions. This resulted in a force of 469 + 50 = 519 N, which was rounded to 520 N. Two remote forces were applied at the approximate centers of the motor pulley and driven wheel pulley in opposite directions to represent the belt pulling the two pulleys toward each other.

#### Traction Force

A traction force was applied to account for the friction transferred from the ground to the driven wheel during acceleration and braking. An acceleration of approximately 0.3g was assumed. Using the equation F = ma, the traction force was calculated to be 90 × 0.3 × 9.81 = around 267 N. Since the skateboard is driven by a single motor and wheel, the entire traction force was applied to the driven wheel. This was applied as a remote force at the approximate point of contact between the wheel and the ground to account for the moment created by the radius of the wheel. The direction of this force was adjusted between the acceleration and braking load cases.

*Table 1. Forces and moments applied in the generative design study.*

| Force | Magnitude | Location Applied | Rationale |
| --- | --- | --- | --- |
| Gravity | 9.81 m/s² | Entire model | Accounts for the weight of the hanger. |
| Left Vertical Axle Load | 450 N | Left axle | Represents rider weight and dynamic loading. |
| Right Vertical Axle Load | 450 N | Right axle | Represents rider weight and dynamic loading. |
| Left Lateral Axle Load | 110 N | Left axle | Represents lateral loading during turning. |
| Right Lateral Axle Load | 110 N | Right axle | Represents lateral loading during turning. |
| Motor Weight | 9 N | Motor mounting plate (remote force at motor body) | Accounts for the weight of the motor. |
| Motor Reaction Torque | 4 N·m | Motor mounting plate | Represents the reaction torque produced by the motor. |
| Motor Pulley Belt Force | 520 N | Motor mounting plate (remote force at motor pulley) | Represents the force exerted by the belt on the motor pulley. |
| Driven Pulley Belt Force | 520 N | Driven axle (remote force at driven pulley) | Represents the opposing belt force on the wheel pulley. |
| Traction Force | 267 N | Driven axle (remote force) | Represents the force generated during acceleration and braking. |

#### Load Cases and Safety Factor

Four load cases were created to represent acceleration, braking, left turns, and right turns, with the directions of the relevant forces and moments adjusted for each case. This allowed the generative design study to consider multiple riding conditions rather than optimizing the hanger for a single loading scenario. A minimum safety factor of 2 was selected to account for uncertainty in the estimated loads and operating conditions. Fixed constraints were applied at the pivot cup interface and the kingpin and bushing seat to represent the support provided by the baseplate.

### Design Objectives and Materials

The objective of the generative design study was to minimize the mass of the hanger while maintaining a minimum factor of safety of 2. Two materials were selected for comparison: Aluminum AlSi10Mg and Stainless Steel 17-4 PH. The manufacturing method was set to unrestricted to allow Fusion to generate efficient geometries without being limited by traditional manufacturing methods.

### Design Iterations

Some issues in early iterations included interference with the large wheel pulley that would restrict motion and interference along the side of the baseplate. To address the issues identified in the initial design, additional clearance was incorporated into the obstacle geometries before running another generative design study. Obstacle offsets were used to increase the space around components that needed clearance for rotation or movement. This allowed Fusion to redistribute material around these components rather than manually removing material from the generated hanger.

![Hanger Interference with Assembly](/assets/img/interference.png)

*Figure 5. Example of interference between the generated hanger and the existing assembly, resolved by increasing the obstacle offset.*

The updated design was then evaluated within the original assembly to ensure that the hanger could accommodate the existing components and their intended movement.

## Generative Design Results

### Material Comparison and Assembly Evaluation

The initial generative design study produced two converged outcomes, one for each material. Both outcomes met the minimum factor of safety requirement but differed in mass, displacement, and overall geometry.

*Table 2. Comparison of the final generative design outcomes for aluminum and stainless steel.*

| Property | Aluminum AlSi10Mg | Stainless Steel 17-4 PH |
| --- | --- | --- |
| Mass (kg) | 0.16 | 0.48 |
| Minimum Safety Factor | 2.288 | 5.713 |
| Maximum von Mises Stress (MPa) | 104.916 | 105.025 |
| Volume (mm³) | 58,948 | 61,476 |

### Aluminum Hanger Design

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cffed0f2c436433fae?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

*Interactive CAD Model 1. Generatively designed aluminum hanger.*

### Stainless Steel Hanger Design

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfc736013a86caf9fb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

*Interactive CAD Model 2. Generatively designed stainless steel hanger.*

![Aluminum Hanger Stress Distribution](/assets/img/stressview.png)

*Figure 6. Stress distribution of the generatively designed aluminum hanger.*

The stress view for the aluminum design is shown above, with low to ideal stress values at all points. Overall, the hanger will withstand bending, shear, and torsional forces. Bending in the weight of the rider, shear in the turning forces. Motor reaction torque is an example of the torsional loading. Generative design was able to consider all of these types of forces. 

Visually, the aluminum and stainless steel designs are very similar. The stainless steel design is three times as heavy as the aluminum design but has a much higher minimum safety factor. They have similar values for maximum von Mises stress. The aluminum design was selected for further development due to its lower mass while still meeting the minimum factor of safety requirement. The generated hanger was inserted into the original skateboard assembly to evaluate its fit with the existing components. Although the design met the structural requirements of the study, several areas of interference and insufficient clearance were identified around the pulleys, bushings, and baseplate.

## pSLS Printing and Physical Assembly

### pSLS Printing

After the final generative design was selected and evaluated for interference, it was printed using the pSLS printer. Although the printed hanger does not have the same material properties as a typical metal truck, powder printing was an efficient way to reproduce the complex details and curvature of the generated model.

![Printed Generatively Designed Hanger](/assets/img/IMG_7231.jpeg)

*Figure 7. Final generatively designed skateboard truck hanger printed in nylon using the pSLS printer.*

### Physical Assembly and Fit Testing

The printed hanger was then assembled with the physical electric skateboard components. It successfully fit into the pivot cup and accommodated both wheels. The kingpin fit through the preserved cutout, and the motor was bolted onto the motor mounting plate without issue. The belt and pulleys had sufficient clearance for movement, and no issues were found during assembly.

![Physical Assembly and Fit Testing](/assets/img/IMG_7208.jpeg)

*Figure 8. Printed hanger assembled with the existing skateboard truck and motor components.*

The generative design was also carefully considered for tool accessibility. All of the bolts on the motor mounting plate had sufficient clearance for an Allen key to access them. The nylon powder print worked well for evaluating this fit and functionality, but testing with aluminum or stainless steel would be more accurate because they have less flexibility during installation.

![Allen Key Clearance](/assets/img/allenkey.jpeg)

*Figure 9. Demonstration of sufficient Allen key clearance for accessing the motor mounting bolts.*

### Functional Testing

The assembled hanger was tested to evaluate the movement of the belt-driven system and the turning motion of the skateboard truck. Both tests demonstrated that the printed hanger provided sufficient clearance for the observed movements of the existing components.

![Belt and Pulley Rotation Test](/assets/img/gif1.gif)

*Figure 10. Demonstration of belt and pulley rotation with the printed hanger installed.*

![Skateboard Truck Turning Clearance Test](/assets/img/turninggif.gif)

*Figure 11. Demonstration of clearance between the printed hanger and surrounding components during turning.*

## Final Design

### 3D Rendering of Assembly

![Skateboard Truck Final Rendering](/assets/img/skateboardrendering.png)

*Figure 12. Rendering of the final generatively designed hanger integrated into the electric skateboard truck assembly.*

### Final Physical Assembly

![Skateboard Truck Final Physical Assembly](/assets/img/IMG_7208.jpeg)

*Figure 13. Final physical assembly of the printed hanger with the existing electric skateboard components.*

## Discussion

Generative design worked well with powder bed fusion because it allowed the complex curves that Fusion created to be tested physically. Generative design is a new technology that has been increasingly used in the aerospace and automotive industries. One specific commercial example where generative design has been used to reduce the number of components in an assembly is by NASA, which launched a telescope in 2024 using mounting brackets that had been designed by Autodesk's generative design tools. This was useful for them because of aerospace requirements for lightweight structures. Learn more about this technology [here!](https://digitaldesignnetwork.org/news/modern-uses-of-generative-design/)

Overall, generative design made the design process much more efficient for this project. It is very useful for a project that has specific constraints and goals, where changes are not anticipated down the road. It was difficult when mistakes were made and the simulation had to be rerun. It took around 30 minutes for my model to run, so I can't imagine the time it takes for larger projects. You also have to be very specific about the constraints because it tends to have a mind of its own. I would love to use generative design again, but for simple and constrained projects.

## CAD Assembly

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf8ffc333467d4bede?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

*Interactive CAD Model 3. Aluminum hanger integrated into the electric skateboard truck and motor assembly.*
