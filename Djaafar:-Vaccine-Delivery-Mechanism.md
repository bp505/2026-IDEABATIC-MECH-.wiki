*Author: Djaafar Saad-Saoud*
## Preface
This document describes the design and development of an improved vaccine access mechanism for the SMILE carrier. Initial design exploration was completed in collaboration with Naythan. Subsequent work was carried out independently by the author.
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

<img width="836" height="374" alt="image" src="https://github.com/user-attachments/assets/412babf8-d8b4-4011-bcf6-63addc28ed9c" />

## Magnetic Flap Mechanism
The magnetic flap design was selected for further development based on its evaluation score of 12/15 - the highest of all designs considered. Its key advantages are strong thermal insulation, self-closing action under the combined effect of torsional springs and gravity, and an airtight seal achieved through a rubber gasket and magnetic strip closure.
### Torsional Springs
To achieve reliable self-closing, torsional springs were investigated. Springs are available in a range of angles: 45°, 60°, 90°, 120°, and 180°, and at low cost (£0.22 per unit, with further savings at bulk quantities). Stainless steel was selected for durability.
A key design consideration is the relationship between the spring's rest angle and the hinge angle. If the two are equal, the door will close but sit slack in the neutral position, risking partial opening and heat ingress. An appropriate pre-load is therefore necessary. However, excessive pre-load causes the door to snap shut and increases the force required to open it, compromising usability. Spring stiffness is governed by wire diameter and number of coils, both of which must be selected carefully. To evaluate this, a mixed set of springs was procured to trial different diameters and assess ease of opening empirically.
### Refrigerator design
The use of magnetic seals in refrigerators provided useful precedent for this design. Up until the mid-1950s, refrigerators did use mechanical door handles and latches but shifted to magnetic seals.
1)	Superior airtight seal - This is a huge benefit. A mechanical latch only holds the door close at a single point, whereas a magnetic strip runs around the entire perimeter, applying uniform pressure all the way around. This prevents heat entering through corners and provides much better insulation.
2)	Safety - For my pre-tensioned design, carelessness could result in hurting fingers when shut. A rubbery seal is softer, so the user won’t hurt their fingers. Also prevents fingers getting trapped, which is possible with mechanical latch.
Fridge door seal gaskets are soft to compress and conform to imperfections. Inside the rubber sleeve, there is a flexible strip of permanent magnet, such as barium-ferrite, and the main body frame of the fridge is made of steel.
### Method exploration
Initially, my design involved placing magnetic strips on the top flap and a ferrous material, such as a steel frame or adhesive backed steel strips, on the bottom flap. However, to improve the attraction, I updated my design to utilise magnets on both sides, so that there is a north-south pole matched pair of magnetic strips.
As I was investigating how to make the rubber gasket, I came across silicone caulk. It is possible to make a negative mould out of PLA, then coating the inside with a mould release agent, simply using household items like Vaseline or cooking spray, then using 100% silicone caulk and smoothing flat with a scraper, and letting it cure overnight into a squishy rubber gasket. However, when looking at the dimensions of my gasket, it is far too small to make in this way. It is hard to get 1mm thick consistently around the entire surface and to make the compressed hourglass shape.

<img width="290" height="259" alt="image" src="https://github.com/user-attachments/assets/66a68139-587a-4b6c-bd91-79243a1d8c65" />

3D printing however, is reproducible and consistent, so I found the most suitable 3D-printable material to be TPU. The Dyson centre 3D printers did not use TPU, and after running around the department, I found one printer that did use TPU, however it needed repairs so was not usable. Regardless, after discussing with technicians, printing out of TPU would not be suitable for my rubber gasket. 
Printing using TPU would pull the object when passing through layers. There will be a very poor finish. Due to its small size and thickness, cross-sectional shape, and being hollow, it would be very impractical to print without internal scaffolding, at which point it will be too solid. All of these means the airtight seal will be very negatively affected. Furthermore, after feeling a spool of TPU, it is too hard for what I need and would not be suitable for an airtight seal. 
I observed an airtight seal for a fluids experiment in the mechanics lab that used rubber sheeting, and this appeared to be the most suitable option. It is soft, airtight, can be cut in the exact shape of the frame, and straightforward to reproduce both here and in Cameroon.
### Cardboard Prototype
I decided to make a cardboard prototype to visualise how everything will fit together in 3D. I used the dimensions of last years’ Ideabatic model. I cut the design using a knife and stuck parts together using a hot glue gun. My cardboard prototype design had the opening curving along the top edge and onto the top face.

<img width="763.5" height="336" alt="image" src="https://github.com/user-attachments/assets/cd081d35-93ec-4a1e-9ca7-187ecf8097f8" />

### CAD Prototype and 3D Print
For my CAD model, I matched my dimensions to Ben’s new main body design, so that it is possible to assimilate into one product. I noticed he had a horizontal bar on one of the top edges of the main body, and although this was not for the delivery mechanism, I thought this could easily be replicated to another edge and therefore be used for the delivery mechanism. The top face of the main body, excluding the section where the cooling container is accessed is very narrow so it wouldn’t be practical or useful to have the opening extend to the top face. To incorporate Ben’s design, I decided to alter my design to hinge about the top bar and close onto the side under the action of gravity and springs. I also designed recesses for magnetic strips and the central insulating material (foam) container.

<img width="606" height="502" alt="image" src="https://github.com/user-attachments/assets/e3cf233e-24ae-4e92-8b87-1fad40f66bd1" />

3D printing was difficult as they were very frequently occupied in this period, and each print takes a very long time. I managed to 3D print mine after some days checking the Dyson centre. After 3D printing, I cut and stuck adhesive-backed magnetic strips into the recesses.

<img width="794" height="388" alt="image" src="https://github.com/user-attachments/assets/aaa936cf-8409-4fbe-b3c8-d0683e689c84" />

Following this, I measured and cut out the rubber sheeting for both components into the correct shape using hand tools. I wiped down the surfaces of the magnetic strips using isopropanol, then smeared impact glue across the four surfaces I would bond, spreading the glue evenly using a small wooden spatula. After leaving some time for the glue to dry, the pieces are stuck together, and pressure is applied using a heavy block and bodyweight. I then left some parts under a heavy block for a few hours to strengthen the adhesive further.

<img width="826" height="280" alt="image" src="https://github.com/user-attachments/assets/e9db4ae5-608a-499e-9740-5b9b040375a5" />

The top surface of my 3D print features two small holes designed to insert torsional springs. . The appropriate angle to use would be 45° as 90° is the rest position. I would have liked to print a combination of the lid with my access mechanism to be able to test the different spring diameters and select the most appropriate spring to ensure it self-closes well but remains easy to open. However, such a print would take approximately a day, and there was a bottleneck with access to 3D printers at this stage, so I was unable to print this combination.

<img width="800" height="538" alt="image" src="https://github.com/user-attachments/assets/e866b82e-30fa-4a95-96b5-91091a3d46ad" />

The total costing for my entire door mechanism is shown below.
| Component | Cost |
|---|---|
| 3D print | £3.00 |
| Springs | £0.44 |
| Magnetic material | £2.10 |
| Rubber sheeting | £1.20 |
| **Total** | **£6.74** |