*Author: Djaafar Saad-Saoud*
## Preface
This document describes the design and development of an improved vaccine access mechanism for the SMILE carrier. Initial design generation was completed in collaboration with Naythan. Subsequent work was carried out independently by the author.
# Design Exploration
## Improvement Brief
After discussing SMILE with our partner Kitty, a few key problems were mentioned.
“Thermal sealing: Every joint is a potential ‘cold bridge’. Ensure the cooler remains airtight”.
“Handling/access features”
“Door mechanism: ensure that it stays shut, but remains easy to open”
To tackle these problems, we decided to work on the vaccine delivery mechanism. Ensuring vaccines remain viable at the point of administration is as critical as keeping them cold during transit. A poorly designed access mechanism can undermine an otherwise well-insulated carrier, leaving lids open too long, making retrieval cumbersome, or allowing warm air to infiltrate the device. In particular, I was concerned about making the access point airtight, and self-closing, whilst being easy to access and use.
## Exploration
We researched different ways of accessing objects that exists, e.g. gumball machines, lipstick screw mechanism, pez dispenser, fridge etc. and drew many concept sketches of different delivery mechanisms. Out of these we drew improved sketches of some of the designs.

<img width="264" height="348" alt="image" src="https://github.com/user-attachments/assets/8803758d-a98d-49c3-8b73-ecc20091c04d" />

These were scored across three different criteria: Usability, Insulation, and Manufacturability. The overall scores were used to decide which designs to explore further. 
| Design | Usability | Insulation | Manufacturability | Overall | Notes |
|---|---|---|---|---|---|
| Magnetic Flap | 4 | 5 | 3 | 12/15 | Easy to use. Well insulated — only row semi-exposed when opened. Self-closing via springs, gravity, rubber gasket, and magnetism. More difficult to manufacture. |
| Shutter | 5 | 2 | 4 | 11/15 | Very easy to use, lift from knob and drops under gravity. Easy to manufacture. Poor insulation — entire row exposed, though self-closing. |
| Lantern Caddy | 4 | 3 | 4 | 11/15 | Potentially easier than any door mechanism. Stopper provides user restriction. No spring — can be 3D printed in one piece. |
| Window | 4 | 1 | 5 | 10/15 | Easy to use. Very easy to manufacture. Poor insulation — entire row exposed. |
| Archimedes Screw | 2 | 5 | 1 | 8/15 | Excellent thermal insulation — rotates hole to column, exposes one vial at a time. Difficult to use and manufacture; must be repeated for each column. |
| Launchpad | 1 | 4 | 2 | 7/15 | Well insulated. Spring-loaded hinged flaps for single-unit access. Very difficult to use and manufacture. |

We decided to separate at this stage to explore more designs individually.
# Design Development
## Shutter Design
Some time was dedicated to relearning SolidWorks prior to beginning CAD work. To consolidate this and become familiar with the 3D printing workflow, a simple door dropper design was modelled using the dimensions of the existing SMILE device. This served as a practical introduction to translating CAD geometry into manufacturable prints.
A key constraint identified at this stage was that 3D printing requires each layer to be supported by material below it, meaning overhanging geometry cannot be produced without support structures. This imposes significant constraints on design geometry and must be considered from the outset of any CAD work.
The first print was unsuccessful due to a nozzle clog, resulting in a failed and unusable part. Clearing the clog and restarting the print represented a significant time cost, as each print run takes considerable time to complete. The second print was successful and produced a usable component.
