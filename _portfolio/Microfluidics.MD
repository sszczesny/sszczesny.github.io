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
    alt: "Completed microfluidic device"
---

# Project Overview

The purpose of this design was to use pinched flow fractionation (PFF) to design and print microfluidic devices that can separate different-sized particles. The concepts of PFF were used to design a mold in Fusion and print the mold using resin. A microfluidic device was then made by casting polydimethylsiloxane (PDMS) in the mold before sealing it with glass.

## Introduction

Pinched flow fractionation is a technique used to increase the distance between particle populations. It works by predicting the streamlines of particles exiting a pinched section using mathematical relationships. Buffer fluid pushes particles toward one wall in the pinched section, with the centers of larger particles farther from the wall than those of smaller particles. As the channel gets wider, the particles spread farther apart, and their positions can be predicted. Enhanced pinched flow fractionation (EPFF) is used to further increase the distance between particle populations by using a divider to redirect particle-free fluid, forming a sink path and an enhancing path.

One specific application that requires sorting small particles is in the medical field, where exosomes were isolated from blood plasma for non-invasive cancer biopsies. PFF was used because of its simple setup, with no chemicals required. It was also gentler on the biological particles, which helped avoid damage. Traditional particle filters can have issues with clogging, which PFF can help mitigate. Learn more about this [here](https://pubmed.ncbi.nlm.nih.gov/41789499/).

This device will separate particles of 53-63 microns and 125-150 microns. A potential real life application of a device like this would be sorting biological samples that are similar sized. 

## Design

The design of the resin mold involved many decisions, such as choosing the outlet boundaries and the dimensions of the snake-like structure. All of the values selected in the following tables were parameterized in Fusion to have an impact on final particle separation. Once the recommended values were inputted, each value was altered until the highest amount of particle separation was achieved. The ratio of enhancing resistance to sink resistance was also optimized. Fusion made this process much easier as opposed to Excel or hand calculations. 

![Left side of CAD](/assets/img/cad_dimensions1.png)

*Figure 1: Dimensioned CAD sketch showing the inlets, pinched section, broadening section, and theoretical particle positions.*

*Table 1: Values selected for the pinch and broadening sections.*

| Dimension | Value | Explanation |
| --- | --- | --- |
| Channel height | 0.3 mm | Provides enough clearance for the large particles. |
| Pinch width | 0.6 mm | Follows the recommended 2:1 pinch width-to-channel height ratio. The ratio must be large enough to support the intended flow conditions, but increasing the pinch width too much decreases particle separation. |
| Broadening width | 19 mm | Maximum possible width while maintaining a 3 mm bonding clearance on each side, which increases particle separation. |
| Inlet angle | 60 degrees | Recommended angle for converging inlet streams. |
| Pinch-to-snake distance | 8 mm | Provides enough spacing between the pinch and snake entrance for the streamlines to spread out as they transition between regions, while keeping the snake close enough to capture the particles. |

The points plotted on the Fusion sketch represent the theoretical positions of the two particle populations, each with a minimum and maximum particle size. These positions were parameterized to change based on the values entered in Table 1.

![Right side of CAD](/assets/img/cad_dimensions2.png)

*Figure 2: Dimensioned CAD sketch showing the snake-like structure, theoretical enhanced particle positions, and outlet channel geometry.*

*Table 2: Values selected for the snake geometry.*

| Dimension | Value | Explanation |
| --- | --- | --- |
| Narrow enhancing width | 2.75 mm | Increases hydraulic resistance while maintaining 0.3 mm of theoretical clearance between the largest particle and the snake. |
| Narrow enhancing length | 25 mm | Increased to increase theoretical particle separation |
| Wide enhancing width | 10 mm | Chosen to balance the expansion of particle trajectories with hydraulic resistance. |
| Wide enhancing length | 8.25 mm | Selected to balance the snake geometry with the available outlet space. |
| Snake thickness | 1.5 mm | Large enough to provide sufficient bonding area. |
| Sink width | 7.5 mm | Determined by the enhancing width and snake thickness. |

The final theoretical particle positions were included in the sketch for reference. The outlet positions were based on these locations. The top outlet position was determined by averaging the small particle positions. The middle outlet was designed in a similar manner for the large particle positions but with added clearance, making it wider for particles that fall flow. The buffer outlet was the center of the remaining outlet space that wasn't taken up by the first two outlets. From the Fusion model, the equations predicted a minimum separation of approximately 1.7 mm between the particle populations. The top outlet had a width of 2.594mm, the second outlet had a width of 6.645mm, and the bottom outlet had a width of 9.761mm. A resistance ratio achieved in this configuration was 2.331. Pinched and broad setions were optimized to facilitate the greatest particle separation. 

## Manufacturing Instructions

### Mold Design and Resin Printing

It was important to use resin printing over other manufacturing methods because of its ability to create high-resolution, smooth parts. These molds have very small details that must be precisely printed, or the particle separation will not perform as predicted.

Because this mold was used for casting PDMS, the voids in the final device were modeled as solid features. For the inlets and outlets, 1 mm diameter posts were extruded just above the top of the mold to create holes that would be compatible with the microfluidic barbs.

After the CAD was completed, the mold was printed with Clear V5 Resin. After the print was complete, it was washed for 5 minutes on the print bed before being removed from the bed and washed for another 5 minutes.

One of the most important steps was to leave the mold to dry by leaning it upside down for 30 minutes before curing. This helped prevent the IPA from pooling inside the mold while drying and kept the mold intact. It was also necessary to avoid any contact with the inside of the uncured mold.

After drying, the part was cured for 60 seconds without heat. Support material was then removed.


![Microfluidics Mold](/assets/img/resinmold.jpeg)

*Figure 3: Resin-printed mold used to cast the PDMS microfluidic device.*

### PDMS Casting and Assembly

After the mold was resin-printed, my professor used it to create the microfluidic device out of PDMS. The molds are coated with parylene, a thin polymer coating, that acts as a protective layer between the resin mold and PDMS. It prevents curing inhibition, improves demolding, and helps preserve the features of the mold. The PDMS base and curing agent were mixed at a ratio of 10:1 and then degassed to remove air bubbles and avoid defects. The liquid PDMS was then poured into the resin-printed mold and cured overnight. Once it was fully cured, the PDMS was carefully removed from the resin mold.

The device was not yet complete because the open side of the channels needed to be sealed. The glass slide and PDMS surfaces were prepared for bonding through a plasma treatment process. The two surfaces were then brought into contact to seal the channels.

![Plasma Treating](/assets/img/plasma.jpg)

*Figure 4: Plasma treatment process used to prepare the PDMS and glass surfaces for bonding.*

![Microfluidics Device](/assets/img/resin.jpeg)

*Figure 5: Completed microfluidic device after casting and assembly.*

## Testing and Results

After the microfluidic device was cast and assembled, it could be tested. This was done by inserting it into the testing setup, as shown below. The inlet syringes pushed in the buffer solution and particle solution. The outlet flow rates were set to values calculated based on the flow model. The fraction of the total flow rate for each outlet was calculated by dividing the width of its collection region by the width of the broadening section (19 mm). The results were examined and recorded. 

![Setup](/assets/img/fluidsetup.jpeg)

*Figure 6: Experimental setup used to test particle separation in the microfluidic device.*

Testing revealed that the particles started to separate but did not separate enough and were pulled into the same channel. To address this problem, the buffer outlet flow rate was increased, and the top outlet flow rate was decreased. As shown at the end of the video, this started to pull the larger particles in the correct direction but was not effective for all particles.

<iframe width="560" height="315" src="https://www.youtube.com/embed/iJv1x9GGce8?si=K7HiHYpHvqlduRbh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

*Video 1: Testing of the microfluidic device and the effects of adjusting the outlet flow rates on particle separation.*

## Discussion

### Future Design Improvements

I believe that reducing the depth of the snake's vertical drop could help address this problem, and in future iterations, I would investigate this dimension. Another issue with my device was the positioning of the outlets. There wasn't enough room for the top outlet to accept the particles. Separation occured, but not as much as my calculations predicted. The outlets were designed under the separation I predicted, and widening the top outlet may have helped for the actual testing situation. 

### Accommodating a Wider Range of Particle Sizes

For future applications, this design could accommodate a wider range of particle sizes, but changes would need to be made to the dimensions. The pinch width and channel height would need to be adjusted based on the particle sizes. The theoretical particle positions would also need to be recalculated, and the outlet positions would be altered to match them. Another way to scale up and increase the separation efficiency would be to have two filtering devices back to back. 

### Minimum Particle Size Limitations

Some factors that limit the minimum particle size include the smoothness of the mold and printer resolution. One limiting factor is the surface roughness of the channels. For this project, our particles could not be smaller than the approximate surface roughness of 50 microns.

## CAD Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf0929dcb08d6776a6?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>


### Citations
Sources not linked in text are sourced from the course instructions, the article Separation Enhancement in pinched flow fractionation from DTU library, or the American Chemical Society article on Pinched Flow Fractionation. 
