---
title: "Microfluidics"
order: 6
excerpt: "uFluidics Device Design"
header:
  image: /assets/img/resin.jpeg
  teaser: /assets/img/resin.jpeg
gallery:
  - url: /assets/img/resin.jpeg
    image_path: /assets/img/resin.jpeg
    alt: "placeholder image 1"
---

# Project Overview

The purpose of this design was to use pinch flow fractionation (PFF) to design and print microfluidic devices that can separate different side particles. The concepts of PFF were used to design a mold in Fusion and resin print this mold. A microfluidic device would be made by casting the mold with polydimethylsiloxane before sealing it with glass. 

## Introduction

Pinch flow fractionation is a technique to increase the distance between particle populations. It works by predicting the streamlines of particles exited a pinched point with mathematical relationships. Buffer fluid pushes particles towards one wall in the pinched section, with larger particles further from the wall than smaller particles. As the channel gets wider, the particles spread more apart, and their positions can be predicted. Enhanced pinch flow fractionation is used to increase the distance between particle populations by using dividers to remove particle-free area, forming a sink path and an enhancing path. 

One specific instance of an application that requires sorting small particles is in the medical field, where exosomes were isolated from blood plasma for non-invasive cancer biopsies. They used PFF because of the simple setup with no chemicals required. It also was gentler on the cells which avoided damage. Traditional particle filters can have issues with clogging, which won't happen with PFF. Learn more about this [here](https://pubmed.ncbi.nlm.nih.gov/41789499/). 

## Design

The design of the resin mold involved many decisions, such as choosing the outlet boundaries and the snake-like structure. 

![left side of CAD](/assets/img/cad_dimensions1.png)

*Table 1: Values selected for pinch and broadening section*

| Dimension | Value | Explanation |
| --- | --- | --- |
| Channel Height | 0.3mm | Height that allows enough clearance for large particles. |
| Pinch Width | 0.6 mm | 2:1 recommended Pinch Width to Channel Height ratio. Laminar Flow requirement requires a large enough ratio, but too high decreases separation.  |
| Device width | 19mm | Maximum possible with 3 mm bonding clearance, increases separation |
| Inlet angle | 60 degrees | Recommended for converging inlet streams |
| Pinch distance | 8mm | Required spacing from pinch to snake entrance so streamlines can spread out as they transition regions, but be close enough to capture particles |

The points plotted on the Fusion sketch are the theoretical positions of the 2 particles (each with a minimum and maximum size). The positions of this were parameterized to changed based on the values inputted for Table 1. 

![right side of CAD](/assets/img/cad_dimensions2.png)

*Table 2: Snake Position Values*

| Dimension | Value | Explanation |
| --- | --- | --- |
| Narrow enhancing width | 2.75 mm| |

The final theoretical particle positions were included in the sketch for reference. The outlet positions were based on these locations. The top outlet position was the average of the top particle positions. The middle outlet was made in a similar manner, but with more clearance, making it wider. 

## Instructions and Discussion

After the CAD was completed, the mold was printed with Clear V5 Resin. After the print was complete, it was washed for 5 minutes on the print bed, before being removed from the bed and washed for another 5 minutes. One of the most important steps was to leave the device to dry by leaning it upside down for 30 minutes before curing. This helped to prevent the IPA from pooling inside the device while drying, and keep the mold intact. It was also necessary to avoid any contact with the inside of the uncured mold. 

![Microfluidics Mold](/assets/img/resinmold.jpeg)

After the drying, the part was cured for 60 seconds with no heat. Support material was then removed. 

![Plasma Treating](/assets/img/Plasma-Treating-Image.jpg)



![Microfluidics Device](/assets/img/resin.jpeg)

After the microfluidic device was casted and assembled, it could be tested. This was done by inserting it into the testing setup as shown. The outlet flow rates were set to the values calculated based on the flow model, which are equal to the width of the given outlet divided by the width of the entire device (19mm).  

![Setup](/assets/img/fluidsetup.jpeg)

The testing revealed that the particles start to separate, but then don't separate enough and are sucked into the same channel. To solve this problem, the outlet buffer rate flow was increased  and the top flow rate was decreased. As you can see at the end of the video, this starts to pull the larger particles in the right direction, but is not effective for all particles. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/iJv1x9GGce8?si=K7HiHYpHvqlduRbh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

I believe to avoid this problem you should make the snake drop off less deep, and in future iterations I would investigate this value. Another issue with my device was the positioning of the outlets. 
