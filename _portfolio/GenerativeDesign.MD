---
title: "Generative Design Project"
order: 4
excerpt: "Designing a Skateboard Truck"
header:
  image: /assets/img/skateboardrendering.png
  teaser: /assets/img/skateboardrendering.png

---

# Project Design Overview

The purpose of this project was to use Generative Design to design an efficient and lightweight skateboard truck hanger for an electric skateboard. This hanger serves to connect the wheels to the board, endure rider and turner loads, and attach to a brushless DC motor. This component is typically a metal component, and will be designed in Fusion as such, but will be printed with the pSLS printer. 

## Generative Design Steps 

Several steps were taken throughout this design process. The starting assembly was the original skateboard truck and motor system with an unoptimized truck, as seen in the figure below. From the original assembly, preserve geometries were carefully designed for which components of the original hanger should be included in the updated design. 

The green preserve geometries selected were the ends of the axle, the pivot cup interface, the motor mounting plate, and the kingpin cutout. 

## pSLS print and assembly

After the optimal generative design option was chosen and proven to have no interferences, it was powder printed. Although this does not demonstrate the proper material properties of a typical metal truck, it was an efficient way to print all of the details and curvature of the model.

![Hanger Print](/assets/img/powderprint.jpeg)

The hanger was then assembled with the physical electric skateboard components. It successfully fit into the pivot point and wheels. The kingpin fit and the motor mounting plate was bolted on without issue. The belt and gears had proper clearance for movement. No issues were found during assembly. 

![Physical Assembly Test](/assets/img/powderassembly.jpeg)

![GIF of belt turning](/assets/img/gif1.gif)
![GIF of clearance during turning motion](/assets/img/turninggif.gif)

### Off-the-Shelf Parts

| Part | Quantity |
| --- | --- |
| Stepper Motor | 1 |
| Lead Screw | 1 |
| Linear Rod | 1 |
| Motor Coupler | 1 |
| Arduino | 1 |
| Limit Switch | 1 |
| RGB LED | 1 |
| Start/Pause Button | 1 |
| Syringe | 1 |

### 3D-Printed Parts

| Part | Material |
| --- | --- |
| Motor Mounting Plate | ABS |
| Carriage | PLA |
| Custom End Support | PLA |
| End Support for Syringe Tip | PLA |
| End Support | PLA |

## 3D Rendering of Assembly
![Syringe Final Rendering](/assets/img/skateboardrendering.png)

## Final Assembly
![Syringe Final Assembly Photo](/assets/img/syringe_image.png)

## CAD Model
Aluminum Design


<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cffed0f2c436433fae?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

Stainless Steel Design
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfc736013a86caf9fb?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

Aluminum Assembly
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfed87c06666428efa?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>


