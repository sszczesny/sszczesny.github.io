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
    alt: "placeholder image 1"
---

# Project Design Overview

The purpose of this project was to use Generative Design to design an efficient and lightweight skateboard truck hanger for an electric skateboard. This hanger serves to connect the wheels to the board, withstand rider and turning loads, and attach to a brushless DC motor. This component is typically made of metal and was designed in Fusion as such, but was printed using the pSLS printer to evaluate its fit and functionality.

## Generative Design Process

### Original Assembly

Several steps were taken throughout the generative design process. The starting assembly consisted of the original skateboard truck and motor system with an unoptimized hanger. From the original assembly, preserve and obstacle geometries were carefully defined to determine which components of the original hanger needed to be included in the updated design and which areas needed to remain clear.

### Preserve Geometry

The original hanger was split into several separate bodies to isolate the functional interfaces that needed to maintain their original geometry and dimensions.

The green preserve geometries selected were the ends of both axles, the pivot cup interface, the motor mounting plate, and the kingpin cutout and bushing seat. Preserving these geometries ensured that the newly generated hanger would remain compatible with the existing skateboard components.

### Obstacle Geometry

Obstacle geometries were selected to prevent material from being generated in areas occupied by other components of the skateboard assembly. These included the wheels, motor, pulleys, belt, bushings, baseplate, and hardware.

![Obstacle Geometry](/assets/img/obstacles.png)


Additional obstacles were created to account for the surrounding space occupied by the skateboard deck and ground. These geometries helped limit the overall size of the generated hanger and prevent material from extending into areas that could interfere with the operation of the skateboard.

### Structural Loads and Constraints

Several forces were applied to the preserve geometries to simulate the loads that the hanger would experience during operation. These included forces associated with rider weight, turning, motor torque, belt tension, and acceleration and braking.

| Force | Magnitude | Location Applied | Rationale |
| --- | --- | --- | --- |
| Gravity | 9.81 m/s² | Entire model | Accounts for the weight of the hanger. |
| Left Vertical Axle Load | 450 N | Left axle | Represents rider weight and dynamic loading. |
| Right Vertical Axle Load | 450 N | Right axle | Represents rider weight and dynamic loading. |
| Left Lateral Axle Load | 110 N | Left axle | Represents lateral loading during turning. |
| Right Lateral Axle Load | 110 N | Right axle | Represents lateral loading during turning. |
| Motor Weight | [Confirm magnitude] | Motor mounting plate (remote force at motor body) | Accounts for the weight of the motor. |
| Motor Reaction Torque | 4 N·m | Motor mounting plate | Represents the reaction torque produced by the motor. |
| Motor Pulley Belt Force | 520 N | Motor mounting plate (remote force at motor pulley) | Represents the force exerted by the belt on the motor pulley. |
| Driven Pulley Belt Force | 520 N | Driven axle (remote force at driven pulley) | Represents the opposing belt force on the wheel pulley. |
| Traction Force | 267 N | Driven axle (remote force) | Represents the force generated during acceleration and braking. |

Fixed constraints were applied at the pivot cup interface and the kingpin and bushing seat to represent the support provided by the baseplate.

Four load cases were created to account for different combinations of acceleration, braking, and turning:

- Acceleration and turning to the right
- Acceleration and turning to the left
- Braking and turning to the right
- Braking and turning to the left

The direction of the relevant forces and moments was adjusted for each load case.

### Design Objectives and Materials

The objective of the generative design study was to minimize the mass of the hanger while maintaining a minimum factor of safety of 2. Two materials were selected for comparison: Aluminum AlSi10Mg and Stainless Steel 17-4 PH.

The manufacturing method was set to unrestricted to allow Fusion to generate efficient geometries without being limited by traditional manufacturing methods.

## Generative Design Results

### Initial Design and Assembly Evaluation

The initial generative design study produced two converged outcomes, one for each material. Both outcomes met the minimum factor of safety requirement but differed in mass, displacement, and overall geometry.

The aluminum design was selected for further development due to its lower mass while still meeting the minimum factor of safety requirement.

The generated hanger was inserted into the original skateboard assembly to evaluate its fit with the existing components. Although the design met the structural requirements of the study, several areas of interference and insufficient clearance were identified around the pulleys, bushings, and baseplate.

### Design Iterations

To address the issues identified in the initial design, additional clearance was incorporated into the obstacle geometries before running another generative design study.

Obstacle offsets were used to increase the space around components that needed clearance for rotation or movement. This allowed Fusion to redistribute material around these components rather than manually removing material from the generated hanger.

The updated design was then evaluated within the original assembly to ensure that the hanger could accommodate the existing components and their intended movement.

*CAD model of the generatively designed aluminum hanger.*

### Stainless Steel Hanger Design

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfc736013a86caf9fb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

*CAD model of the generatively designed stainless steel hanger.*

### Aluminum Hanger Assembly

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfed87c06666428efa?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

## pSLS Printing and Physical Assembly

### pSLS Printing

After the final generative design was selected and evaluated for interference, it was printed using the pSLS printer. Although the printed hanger does not have the same material properties as a typical metal truck, powder printing was an efficient way to reproduce the complex details and curvature of the generated model.

![Hanger Print](/assets/img/IMG_7231.jpeg)

*Figure 1. Final generatively designed skateboard truck hanger printed using the pSLS printer.*

### Physical Assembly and Fit Testing

The printed hanger was then assembled with the physical electric skateboard components. It successfully fit into the pivot cup and accommodated both wheels. The kingpin fit through the preserved cutout, and the motor was bolted onto the motor mounting plate without issue.

The belt and pulleys had sufficient clearance for movement, and no issues were found during assembly.

![Physical Assembly Test](/assets/img/IMG_7208.jpeg)

*Figure 2. Printed hanger assembled with the existing skateboard truck and motor components.*

### Functional Testing

The assembled hanger was tested to evaluate the movement of the belt-driven system and the turning motion of the skateboard truck. Both tests demonstrated that the printed hanger provided sufficient clearance for the observed movements of the existing components.

![GIF of belt turning](/assets/img/gif1.gif)

*Figure 3. Demonstration of belt and pulley rotation with the printed hanger installed.*

![GIF of clearance during turning motion](/assets/img/turninggif.gif)

*Figure 4. Demonstration of clearance between the printed hanger and surrounding components during turning.*

## Discussion

<!-- Add discussion here. -->

## Final Design

### 3D Rendering of Assembly

![Skateboard Truck Final Rendering](/assets/img/skateboardrendering.png)

*Figure 5. Rendering of the final generatively designed hanger integrated into the electric skateboard truck assembly.*

### Final Physical Assembly

![Skateboard Truck Final Assembly](/assets/img/IMG_7208.jpeg)

*Figure 6. Final physical assembly of the printed hanger with the existing electric skateboard components.*

## CAD Assembly

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cffed0f2c436433fae?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

*CAD model of the aluminum hanger integrated into the electric skateboard truck and motor assembly.*

Overall, generative design made the design process much more efficient for this project. It is very useful for a project that has specific constraints and goals. It was difficult when mistakes were made and the simulation had to re-run. 
