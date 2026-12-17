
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

Pinched flow fractionation is a technique used to increase the distance between particle populations. It works by predicting the streamlines of particles exiting a pinched point using mathematical relationships. Enhanced pinched flow fractionation is used to further increase the distance between particle populations by using a divider to form a sink path and an enhancing path.

One specific application that requires sorting small particles is in the medical field, where exosomes were isolated from blood plasma for non-invasive cancer biopsies. PFF was used because of its simple setup, with no chemicals required. It was also gentler on the particles, which helped avoid damage. Learn more about this [here](https://pubmed.ncbi.nlm.nih.gov/41789499/).

## Design

The design of the resin mold involved many decisions, such as choosing the outlet boundaries and the dimensions of the snake-like structure.

![Left side of CAD](/assets/img/cad_dimensions1.png)

*Figure 1: Dimensioned CAD sketch showing the inlets, pinched section, broadening section, and theoretical particle positions.*

![Right side of CAD](/assets/img/cad_dimensions2.png)

*Figure 2: Dimensioned CAD sketch showing the snake-like structure and outlet channel geometry.*

## Instructions

After the CAD was completed, the mold was printed with Clear V5 Resin. After the print was complete, it was washed for 5 minutes on the print bed before being removed from the bed and washed for another 5 minutes. One of the most important steps was to leave the device to dry by leaning it upside down for 30 minutes before curing. This helped prevent the IPA from pooling inside the device while drying and kept the mold intact. It was also necessary to avoid any contact with the inside of the uncured mold.

![Microfluidics Mold](/assets/img/resinmold.jpeg)

*Figure 3: Resin-printed mold used to cast the PDMS microfluidic device.*

After drying, the part was cured for 60 seconds without heat. Support material was then removed.

![Plasma Treating](/assets/img/Plasma-Treating-Image.jpg)

*Figure 4: Plasma treatment process used to prepare the PDMS and glass surfaces for bonding.*

![Microfluidics Device](/assets/img/resin.jpeg)

*Figure 5: Completed microfluidic device after casting and assembly.*

## Testing and Results

After the microfluidic device was cast and assembled, it could be tested. This was done by inserting it into the testing setup, as shown below. The outlet flow rates were set to values calculated based on the flow model. The fraction of the total flow rate for each outlet was calculated by dividing the width of its collection region by the width of the broadening section (19 mm).

![Setup](/assets/img/fluidsetup.jpeg)

*Figure 6: Experimental setup used to test particle separation in the microfluidic device.*

Testing revealed that the particles started to separate but did not separate enough and were pulled into the same channel. To address this problem, the buffer outlet flow rate was increased, and the top outlet flow rate was decreased. As shown at the end of the video, this started to pull the larger particles in the correct direction but was not effective for all particles.

<iframe width="560" height="315" src="https://www.youtube.com/embed/iJv1x9GGce8?si=K7HiHYpHvqlduRbh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

*Video 1: Testing of the microfluidic device and the effects of adjusting the outlet flow rates on particle separation.*

## Discussion

I believe that reducing the depth of the snake's vertical drop could help address this problem, and in future iterations, I would investigate this dimension.
