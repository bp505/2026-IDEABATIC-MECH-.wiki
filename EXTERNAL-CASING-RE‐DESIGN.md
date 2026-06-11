#  V2 Design Review

A significant proportion of this project involved redesigning the previous V2 IDEABATIC SMILE Go cooler. An initial review of the existing design identified several structural, manufacturing, material, and size-related issues that limited the durability, manufacturability, and long-term usability of the product.

##  Structural Issues

The V2 cooler used a highly segmented external shell with relatively thin wall sections. While this helped reduce overall weight, several disadvantages were identified:


<img width="442" height="560" alt="image" src="https://github.com/user-attachments/assets/76bdd816-9f12-463e-b6c3-b9714be48d30" />
<img width="492" height="397" alt="Screenshot 2026-06-10 130133" src="https://github.com/user-attachments/assets/5dee93b6-e20b-49de-b8f5-3f602479a280" />

Thin wall sections reduced the stiffness and durability of the cooler when manufactured using FDM 3D printing.
The shell was prone to cracking, layer separation, and localised damage under repeated loading and impact.
The segmented design required multiple parts to be assembled using adhesive bonding and pop rivets.
Thin wall sections often deformed during assembly, resulting in panel buckling, poor surface finish, and dimensional inaccuracies.
Metallic pop rivets created thermal bridges through the insulated enclosure, reducing thermal performance.

##  Material Issues

The V2 prototype was primarily manufactured from PLA.

Although PLA is easy to print and produces dimensionally accurate parts, several drawbacks were identified for a field-deployed vaccine carrier:

PLA is relatively brittle and has poor impact resistance compared to engineering polymers such as PETG, ABS, ASA, and Nylon.
To avoid brittle fracture, the V2 design relied on thin walls to transfer impacts into the insulation foam.
Repeated impacts can damage the insulation foam, reducing the service life of the cooler.

<img width="492" height="397" alt="IMG_7433(2)" src="https://github.com/user-attachments/assets/a7509b1f-7160-49f7-a7bf-9857269f5117" />

Increasing wall thickness improves stiffness but can cause the shell to crack under larger impacts.

<img width="492" height="397" alt="IMG_7435(2)" src="https://github.com/user-attachments/assets/a86a0f98-9b75-47e6-8269-94acb1d7166c" />

PLA is hygroscopic and can absorb moisture over time, reducing its mechanical performance.
PLA has poor resistance to prolonged UV exposure and elevated temperatures.
PLA is less resistant to cleaning chemicals and environmental exposure than materials intended for outdoor use.

##  Size and Manufacturing Issues





The overall dimensions of the cooler also presented manufacturing challenges.

The external shell exceeded the build volume of many common desktop 3D printers.
As a result, the shell had to be divided into several smaller parts before manufacture.
This increased assembly complexity and introduced additional failure points.
Additional joints reduced structural integrity and created more opportunities for thermal leakage.
Manufacturing larger sub-assemblies would improve structural performance but would require access to larger-format printers.

These issues formed the basis for the V3 redesign, which focused on improving durability, reducing part count, simplifying manufacture and assembly, and selecting materials better suited to field use.

# V3 Redesign Approach

##  CAD Platform and Design Philosophy

The original SMILE Go design was developed in Onshape. This was initially chosen because it is a cloud-based CAD platform that is freely available and allows multiple users to collaborate from anywhere in the world.

The original intention was that the design could be modified and manufactured directly by local teams in the target country.

As the project developed, this philosophy changed slightly. Instead of allowing unrestricted modification of the design, IDEABATIC would act as the product designer and specification authority. Under this approach, IDEABATIC would define the geometry, materials, manufacturing methods, assembly procedures, and performance requirements of the SMILE Go cooler. The product could then be manufactured locally using the supplied documentation and instructions.

This change allowed the CAD model to be migrated from Onshape to SOLIDWORKS. Although this reduced accessibility for direct editing, SOLIDWORKS provided more powerful modelling, assembly, and analysis tools, making it more suitable for the redesign work undertaken during this project.

The transition to SOLIDWORKS introduced several new design challenges. Existing CAD files had to be converted, reassembled, and reviewed to fully understand the interaction between the structural, thermal, and manufacturing features of the cooler. During this process, several limitations of the V2 design were identified, forming the basis for the V3 redesign.

The primary objectives of the V3 redesign were:

Improve structural durability and impact resistance.
Reduce the number of individual parts and assembly operations.
Improve manufacturability using widely available additive manufacturing methods.
Improve suitability for production in low-resource environments.
Increase product robustness and service life.
Maintain compatibility with the existing thermal architecture and vaccine storage system.


The primary modifications were to integrate the seperate components into 3 primary subassemblies, the upper, lower, and carousel tp reduce the compexity of the manufacture of the product, and elimanate the need of extre fasteners and tools. 

this however lead to drawbacks regarding the physical footprint of the model, The V2 cooler has a footprint of 280x280 which execeds the maximum print bed size of many commonly avalable printers, e.g the Creality Ender Ender 3 / ender 5 with a bed size of 235x235x300 and the Bambu A1/P2/X2 with  256x256x256, the first consideration is to determine what the cooler should be scaled down to fit. 
Recently, Bambu Lab printers have grwon quickly in popularity owing to the cost effective nature of the printers, fast print speeds and ease of use, and are found almost ubiquitusly in workshops around the world, hence the choice to design the V3 cooler to fit a 256x256x256 bed.


## Reducing Part Count and Printer Compatibility

The primary modification made during the V3 redesign was to integrate the large number of individual components used in the V2 design into three primary sub-assemblies: the upper shell, lower shell, and carousel assembly.

This significantly reduced manufacturing complexity, simplified assembly, and eliminated the need for many of the additional fasteners, tools, and assembly operations required by the V2 design.

However, this approach introduced a new challenge. Combining multiple components into larger sub-assemblies increased the overall footprint of the printed parts.

The V2 cooler has an external footprint of approximately 270 × 270 mm, which exceeds the build volume of many commonly available desktop 3D printers. Examples include:

* Creality Ender 3 / Ender 5: 235 × 235 × 300 mm
* Bambu Lab A1, P1 and X1 series: 256 × 256 × 256 mm


<img width="316" height="316" alt="image" src="https://github.com/user-attachments/assets/8388010f-4ae7-44d5-b61b-b377b540b840" />
*Bambu Lab H2

<img width="316" height="316" alt="image" src="https://github.com/user-attachments/assets/a96a281e-c7d3-4c7a-b30a-b37c5d1b22ee" />
*Creality Ender 3 

<br><br>

As a result, one of the first design decisions was determining the target build volume that the redesigned cooler should fit within.

In recent years, Bambu Lab printers have become increasingly popular due to their relatively low cost, high print speeds, reliability, and ease of use. As a result, they are now commonly found in universities, makerspaces, workshops, and small manufacturing facilities around the world.
For this reason, the V3 cooler was designed around the constraints of a 256 × 256 × 256 mm build volume, allowing it to be manufactured on the majority of modern Bambu Lab printers while still remaining compatible with many other desktop FDM systems.
To achieve this, the cooler footprint was reduced from 270 × 270 mm to 253 × 253 mm, allowing the major sub-assemblies to fit within the 256 × 256 mm build volume of common desktop 3D printers.

The internal carousel dimensions were maintained wherever possible to preserve vaccine storage capacity and ensure compatibility with the existing ice-pack system. Maintaining compatibility with existing components was considered important in order to minimise redesign work and allow direct comparison with previous iterations of the cooler.

As a consequence of reducing the overall external dimensions while maintaining the internal volume, the thickness of the insulating layer was reduced slightly. This introduces the possibility of increased thermal leakage and a reduction in thermal performance. However, as the thermal architecture of the cooler was largely unchanged, the expected impact was considered relatively small and was accepted as a trade-off in order to improve manufacturability and accessibility of the design.

## Structural Redesign

The V2 cooler relied on relatively thin external walls and a series of internal vertical webs to provide structural support. Under lateral impacts, the design philosophy was for the external shell to flex and transfer a significant proportion of the impact load into the insulating foam, which would then absorb and distribute the forces throughout the structure.

While this approach reduced the likelihood of brittle fracture of the external shell, it also resulted in repeated loading of the insulation material. Over time, compression and degradation of the foam could reduce the durability and service life of the cooler. This was considered an undesirable failure mode for a product intended for repeated field use. As a result, the V3 design adopted a different structural philosophy. Rather than relying on the insulation foam as a load-bearing component, the external shell was redesigned to absorb and distribute the majority of impact loads.

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/0c2bb567-9b2e-4a2e-a70d-9d47719b720d" />

<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/d1f7aad2-2527-4ff0-aed4-10d1cd5324a0" />

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/0b9f2062-3ac1-4866-a394-0616a198138d" />


## Investigation of Alternative Manufacturing Methods

After completing the initial structural redesign, the next question was whether 3D printing was actually the best manufacturing method for the cooler.

Discussions with Kitty highlighted that the long-term aim of the project was for the cooler to be manufactured locally in the country of deployment. This opened up the possibility of using manufacturing methods other than FDM 3D printing.

One concern with the existing design was that large FDM printed parts can be vulnerable to cracking along layer lines, particularly when subjected to repeated impacts. While increasing the wall thickness improves stiffness and strength, it does not completely remove the weaknesses associated with layer adhesion. For this reason, alternative manufacturing methods were investigated. One option considered was vacuum forming the external shell from a polymer sheet such as ABS, HDPE, or HIPS. The idea was to use a thin formed shell attached to an internal support structure, similar to the construction of many commercial suitcases and protective cases.

<img width="500" height="500" alt="424-800" src="https://github.com/user-attachments/assets/30f8455a-aec1-4c32-8f7a-0ecd05caafb3" />

This approach offered several potential advantages:

* Improved surface finish.
* Reduced print time and material usage.
* No layer adhesion weaknesses.
* Better impact resistance from the use of ductile sheet materials.

Following discussions with technicians in the Dyson Centre, it became clear that the approach also introduced several challenges.

Vacuum forming requires a mould to be manufactured before any parts can be produced. The available materials within the department were limited, and suitable vacuum-forming equipment was less common than desktop 3D printers. In addition, adopting this approach would require a substantial redesign of the internal structure and assembly method.

Given the project timescale and the goal of making the cooler as accessible as possible to manufacture, the decision was made to continue with additive manufacturing.

Although the vacuum-forming concept was not taken forward, the investigation was still useful. It highlighted many of the limitations of FDM printing and helped guide the material selection and structural design decisions used in the final V3 cooler.


we therefore pivoted back to 3D printed methods instead. To achieve this, the wall thickness was increased from 1 mm to 3 mm and the internal web structure was replaced with reinforcing ribs. The ribbed structure provides improved stiffness and resistance to deformation while maintaining a relatively low mass. In addition, the thicker shell improves impact resistance, reduces panel flexing during handling and assembly, and provides greater protection for the underlying insulation material.

The adoption of a thicker, more structurally capable external shell introduced a new challenge: selecting a material capable of absorbing impact loads without brittle fracture while remaining suitable for low-cost manufacture using commonly available additive manufacturing processes.

Unlike the V2 design, which relied on shell flexibility and load transfer into the insulation foam, the V3 shell would be required to withstand the majority of impact forces directly. Material properties such as impact resistance, environmental durability, manufacturability, UV resistance, and long-term performance therefore became critical design considerations.



To identify the most suitable material for the V3 cooler, a comparative material analysis was undertaken.


[Material selection for 3D.pdf](https://github.com/user-attachments/files/28799536/Material.selection.for.3D.pdf)


<img width="896" height="616" alt="Screenshot 2026-06-10 161401" src="https://github.com/user-attachments/assets/63acee4c-fb0b-4cfa-9d81-e304386fcbc1" />

Following the investigation of the available manufacturing methods, additive manufacturing was selected as the most practical solution for the V3 cooler. The next stage of the design process was therefore to identify a suitable material for the redesigned shell.

A material study was undertaken comparing PLA, PETG, ABS, ASA, TPU, and Nylon against a range of criteria including impact resistance, environmental durability, manufacturability, UV resistance, and suitability for operation in the hot and humid environments expected during field deployment.

Of the materials considered, ASA emerged as the most suitable option. It offers significantly improved UV and weather resistance compared to ABS, superior environmental durability compared to PLA and PETG, and good impact resistance while remaining compatible with standard FDM manufacturing processes. As the cooler is intended for outdoor use in regions with high temperatures, humidity, and prolonged sunlight exposure, these properties were considered particularly important.

The primary drawback of ASA is that it is more challenging to print than materials such as PLA or PETG, typically requiring an enclosed printer and tighter process control. However, the improvement in long-term durability and environmental resistance was considered sufficient to justify its selection as the preferred material for the V3 cooler.


### Challenges Manufacturing with ASA

Although ASA was identified as the preferred material for the V3 cooler, manufacturing the redesigned shell proved more difficult than initially anticipated.

Unlike PLA and PETG, ASA generally requires an enclosed printer and good ventilation in order to produce reliable prints. The material is more susceptible to warping during printing and produces fumes which are unsuitable for poorly ventilated environments. As a result, not all of the available printers within the Engineering Department were suitable for manufacturing the redesigned components.

A considerable amount of time was spent contacting technicians and visiting various laboratories and workshops across the department in search of suitable printing facilities. While several labs possessed printers capable of handling large parts, many lacked the enclosure or ventilation required for ASA printing. Conversely, some enclosed printers were available, but their build volumes were insufficient for the redesigned cooler components.

This highlighted an interesting practical challenge: although ASA appeared to be the most suitable material from an engineering perspective, access to suitable manufacturing equipment became the limiting factor rather than the material itself.

After discussions with several technicians and research groups, suitable facilities were eventually identified within the Hopkinson Laboratory. The laboratory possessed a dual-extruder Prusa XL system capable of printing ASA components within the required build volume while providing the environmental control necessary for reliable manufacture.

The availability of the Prusa XL ultimately allowed the redesigned components to be manufactured in the preferred material, validating the earlier material selection process and enabling prototype testing to proceed using the intended shell material rather than a substitute.


Although a suitable printer was eventually identified within the Hopkinson Laboratory, manufacturing the cooler in ASA proved more challenging than anticipated.

Compared to materials such as PLA and PETG, ASA is considerably less forgiving to print. Successful manufacture requires careful control of build plate adhesion, chamber temperature, cooling, and print settings. Large components are particularly susceptible to warping and detachment from the print bed during long print runs.

The initial print attempt was unsuccessful due to the use of an incorrect build plate surface. A smooth build plate was used instead of the textured plate recommended for ASA, resulting in poor first-layer adhesion. During the print, sections of the component detached from the build plate, ultimately causing the print to fail and requiring maintenance to the printer before further attempts could be made.

Following discussions with the laboratory technicians, the print setup was revised and a textured build plate was used for the second attempt. Adhesion was significantly improved and the print proceeded much more successfully.

This experience highlighted one of the major drawbacks of ASA as a manufacturing material. Although it offers excellent environmental durability and mechanical performance, it requires considerably greater process control than materials such as PLA or PETG. In practice, this means that while ASA may be the technically superior material, successful manufacture is more dependent on access to suitable equipment, correct print settings, and operator experience.

# Final Model

<img width="400" height="500" alt="2" src="https://github.com/user-attachments/assets/623d0b62-9a60-4be1-b15f-b53c00dd8b82" />

<img width="400" height="500" alt="Untitled Project (3)" src="https://github.com/user-attachments/assets/24d1d08f-c3ae-4d14-a5f7-55fa2b58092d" />

<img width="400" height="500" alt="IMG_7455(4)" src="https://github.com/user-attachments/assets/108386ab-c82c-4802-aa72-498a96d9b088" />



<img width="400" height="500" alt="IMG_7475(4)" src="https://github.com/user-attachments/assets/b9e678d3-ee10-437a-86d8-c88398d9bf1e" />

<img width="450" height="450" alt="IMG_7477(4)" src="https://github.com/user-attachments/assets/67916e7e-0cf4-4553-9dd8-ce9b58323257" />

<img width="400" height="500" alt="IMG_7480(4)" src="https://github.com/user-attachments/assets/4976aca1-d031-47e0-91e4-176edc6f39c4" />

The V3 redesign successfully addressed the primary limitations identified in the V2 cooler. Part count was reduced, structural robustness was improved, assembly complexity was reduced, and a more suitable engineering polymer was selected for field deployment. While challenges were encountered during manufacture, the final design demonstrated the feasibility of producing a robust, locally manufacturable vaccine carrier using widely available additive manufacturing technologies.
