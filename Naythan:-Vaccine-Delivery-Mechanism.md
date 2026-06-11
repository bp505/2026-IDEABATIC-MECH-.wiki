**Author:** Naythan Win Aung\
**Collaborators:** Djaafar Saad-Saoud

## Overview

This report documents the development of a vaccine retrieval mechanism for the SMILE GO vaccine carrier as part of the IDEABATIC project. The existing SMILE GO platform provides passive cooling for vaccine transport in remote environments, however opportunities remained to improve how healthcare workers access and dispense vaccines during use.

My contribution focused on the vaccine retrieval and dispensing mechanism. Working initially alongside Djaafar during concept generation, I explored a range of concepts intended to improve usability whilst maintaining thermal performance, manufacturability and reliability. Rather than immediately refining an existing design, the project deliberately maintained a broad design scope to avoid design fixation and encourage exploration of alternative solutions.

The work began with an investigation into spring-loaded access mechanisms before expanding into self-closing doors, passive mechanical systems and ultimately alternative retrieval strategies that removed the need for a conventional door altogether. This process led to the development of a lantern-style retrieval mechanism that simplifies vaccine access through a lift-and-retrieve interaction whilst minimising moving parts and assembly complexity.

This document serves as a technical handover for future development of the vaccine retrieval mechanism, summarising the design process, key findings, prototype development and recommendations for future work.

## Understanding the Problem

The SMILE GO vaccine carrier is intended for use in last-mile vaccination campaigns, where healthcare workers may be operating in busy, noisy and highly distracting environments. Discussions with our industry partner Kitty Liao highlighted that field use is not simply a matter of transporting vaccines from one location to another. The product must also be practical to operate when there are many parents and children waiting, informal queues forming, and limited time for each vaccination.

<img width="712" height="423" alt="image" src="https://github.com/user-attachments/assets/2259fbaa-49c5-46d3-97f8-2687250ecbb2" />

This made the vaccine retrieval mechanism an important area for improvement. If the mechanism is confusing, slow or easy to misuse, the healthcare worker is forced to divide attention between the patient, the vaccine, the cooler and the surrounding environment. In this context, even a small usability issue can become significant. A mechanism that works in a controlled engineering setting may still fail to support the user effectively in the field.

The retrieval mechanism also affects thermal performance. Each time vaccines are accessed, the cold storage region is disturbed and warm air can enter the system. Therefore, the design challenge was not simply to make vaccines easier to remove, but to balance ease of access with thermal protection and reliability.

From this, the key problem was framed as:

> How can the SMILE GO vaccine storage and dispensing mechanism be improved for safe, efficient and intuitive use?

This led to several design criteria for evaluating possible solutions:

| Criterion | Reason |
|---|---|
| Ease of use | The mechanism should be understandable with minimal training. |
| User error prevention | The design should guide the user towards correct operation. |
| Thermal protection | Vaccine exposure and heat ingress should be minimised. |
| Quick retrieval | Vaccines should be accessible during high-throughput campaigns. |
| Quick replacement | Reloading should not be overly slow or fiddly. |
| Default closed position | The system should naturally return to a thermally protected state. |
| Manufacturability | The design should be realistic to prototype and potentially produce locally. |
| Durability | The mechanism should withstand repeated use cycles. |
| Disassembly | Future users should be able to clean, repair or replace components. |

These criteria were used to compare early concepts and helped ensure that the work remained focused on the needs of the healthcare worker rather than only the mechanical novelty of the design.

## Exploring Solutions

The early design stage was deliberately kept broad. Rather than assuming that the solution had to be a conventional door, Djaafar and I explored a range of ways that vaccines could be accessed, dispensed, protected and replaced. This was done to avoid design fixation and to make sure that the final direction was chosen because it addressed the user need, not simply because it resembled the existing SMILE GO mechanism.

The main question guiding this stage was from earlier:

> How can the SMILE GO vaccine storage and dispensing mechanism be improved for safe, efficient and intuitive use?

The concepts were generated through quick sketching and informal discussion of products and mechanisms we saw in our everyday lives. The aim was not to produce polished CAD models immediately, but to rapidly explore different interaction principles: sliding, lifting, rotating, spring-loading, flapping and dispensing one item at a time. Below is an example of some of the existing products that provided design inspiration.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/a97cc12e-8a4c-4aac-88d9-65bb5e50fae1" />

### Initial Sketches and Concept Generation

These ideas were intentionally varied. Some concepts, such as the magnetic flap, were closer to conventional access doors and prioritised insulation. Others, such as the Archimedes screw and launchpad, explored more controlled dispensing of individual vaccines. The lantern concept was more unusual because it challenged whether side-door access was necessary at all.

<table>
  <tr>
    <td align="center">
      <img width="220" alt="Shutter Door" src="https://github.com/user-attachments/assets/00ac6707-5d99-4bc9-93d7-94e22beaa7db" />
    </td>
    <td align="center">
      <img width="220" alt="Magnetic Flap" src="https://github.com/user-attachments/assets/f5857875-dfaf-4ca8-928e-e2e9fb0e2c75" />
    </td>
    <td align="center">
      <img width="220" alt="Window" src="https://github.com/user-attachments/assets/5b908e9d-757a-4b18-ac9e-035aed66fc32" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="220" alt="Archimedes Screw" src="https://github.com/user-attachments/assets/c5242921-dd0c-40c0-967a-7fd16c2c0135" />
    </td>
    <td align="center">
      <img width="220" alt="Launchpad" src="https://github.com/user-attachments/assets/d275a374-de08-493c-867a-a44428d4e78b" />
    </td>
    <td align="center">
      <img width="220" alt="Lantern Caddy" src="https://github.com/user-attachments/assets/1f25cfc3-00f1-4841-8572-4622ab0402d3" />
    </td>
  </tr>
</table>

To compare the concepts, we scored each design against three core criteria: usability, insulation and manufacturability. These were chosen because they captured the main trade-off in the vaccine retrieval mechanism. A highly insulated mechanism would not be useful if it was difficult to operate, while a very simple mechanism would not be suitable if it exposed too much of the vaccine chamber.

| Design | Usability | Insulation | Manufacturability | Overall | Notes |
|---|---:|---:|---:|---:|---|
| Magnetic Flap | 4 | 5 | 3 | 12/15 | Strong thermal seal, but more complex to manufacture and assemble |
| Shutter Door | 5 | 2 | 4 | 11/15 | Very simple and easy to use, but exposes a full row of vaccines |
| Lantern Caddy | 4 | 3 | 4 | 11/15 | Simple retrieval, no spring required, good manufacturability |
| Window | 4 | 1 | 5 | 10/15 | Very easy to manufacture, but poor insulation |
| Archimedes Screw | 2 | 5 | 1 | 8/15 | Good thermal control, but mechanically complex and difficult to use |
| Launchpad | 1 | 4 | 2 | 7/15 | Controlled dispensing, but difficult to operate and manufacture |

The magnetic flap scored highest overall, mainly due to its strong thermal sealing potential. However, it required additional components such as springs, magnets and sealing elements. The lantern caddy scored slightly lower, but offered a strong balance between simplicity, usability and manufacturability. This made it worth exploring further, especially because it avoided many of the failure points associated with door and spring mechanisms.

At this stage, Djaafar continued developing the magnetic flap concept, while I chose to investigate alternative self-closing mechanisms and later the lantern mechanism in more detail.

### Challenging the Original Brief

Early discussions with Kitty and Oliver suggested that a spring-loaded access door could be a useful direction for improving the vaccine retrieval system. This was a sensible starting point because a door could reduce thermal leakage, while a spring could help return the mechanism to a closed position after use.

However, I wanted to avoid assuming that the best solution had to be a spring-loaded door. From the start, Djaafar and I deliberately kept the design brief broad to avoid design fixation. The problem was not simply "how do we design a better door?", but rather "how do we help healthcare workers access vaccines quickly, safely and intuitively while maintaining thermal performance?"

This led me to challenge two assumptions:

- Does the mechanism need a spring?
- Does the mechanism need a conventional door at all?

---

### Spring Mechanisms

One early route was to investigate whether the access door and spring could be produced as a single 3D printed component. This was attractive because it could reduce assembly steps and avoid relying on separate bought-in parts such as metal springs, hinges or fasteners.

I researched several 3D printed spring and compliant mechanism designs, including examples from online videos and previous prototype work. The main appeal was manufacturability: if the spring behaviour could be built into the printed part, the mechanism would be easier to assemble and potentially more suitable for local manufacture.

However, the main concern was durability. 3D printed polymers can deform over time under repeated or sustained loading. For a vaccine carrier, this is a serious issue because the access mechanism may be opened and closed many times during field use. If the printed spring creeps or plastically deforms, the door may no longer close properly, compromising both usability and thermal sealing.

For this reason, I concluded that 3D printed springs were useful for early exploration, but risky as the main closing mechanism for a field-ready product.

<img width="536" height="577" alt="image" src="https://github.com/user-attachments/assets/2d9aaa09-503c-4a86-afca-0fece5824cef" />

*3D printed spring mechanism explored during early prototyping. Although promising for reducing assembly complexity, long-term creep and deformation were concerns.*

---

### Self-Closing Door Investigation

After questioning the reliability of 3D printed springs, I began looking for passive mechanisms that could close using geometry and gravity instead. This investigation was partly inspired by mechanisms observed in everyday environments.

One useful example came from a self-closing gate in the University Library. The gate returned to its closed position without an obvious spring mechanism. Instead, the geometry of the hinge caused the gate to lift slightly when opened, so gravity naturally drove it back into the closed position.

I simplified this principle into a small 3D printed proof-of-concept model to test whether passive self-closing behaviour could be achieved without a spring. Although this mechanism was not used in the final design, it was a useful design exercise because it showed that closing behaviour could potentially be achieved through geometry rather than extra components.

<img width= "800" height="390" alt="image" src="https://github.com/user-attachments/assets/d7a3b316-28a8-4bbf-aba9-11506746c377" />

*Self-closing mechanism investigation. The observed University Library gate inspired a simplified 3D printed prototype to explore passive closure without springs.*

The most important outcome of this stage was not the door mechanism itself, but the shift in design thinking. Rather than trying to improve a spring-loaded door, I began questioning whether a door was required at all. This helped lead to the lantern caddy concept, where the vaccine carousel is lifted directly rather than accessed through a side door.

## Development of the Lantern Concept

### Why the Lantern?

Following concept evaluation, I chose to investigate the lantern caddy mechanism further. Although it was not expected to provide the strongest thermal seal, it offered a strong balance between usability, manufacturability and user error prevention.

The main advantage was that it challenged the need for a conventional side door. Instead of opening a flap, operating a spring or using a more complex dispensing system, the user simply lifts the carousel using an integrated handle. This creates a clear interaction: lift, retrieve, and replace.

It was also attractive because it required no springs, hinges or complex assemblies, reducing both part count and potential failure points. Similar lift-out retrieval systems were identified in larger medical storage products, suggesting the interaction was already familiar in healthcare contexts. The design question then became whether this principle could be scaled down and integrated into the SMILE GO cooler.

<img width="407" height="592" alt="image" src="https://github.com/user-attachments/assets/ccd57425-5f47-494e-bd3a-86aefec8c0fe" />

### Rapid Prototype Validation

Before developing a complete redesign, I retrofitted the lantern concept onto an existing SMILE GO prototype. This allowed the core interaction to be tested quickly without reprinting the full cooler body.

The aim was to answer a simple feasibility question: does the lift-and-retrieve interaction feel practical within the SMILE GO form factor? The retrofit confirmed that the carousel could be lifted and replaced in a controlled way, giving confidence to develop the concept further in CAD.

<img width="776" height="607" alt="image" src="https://github.com/user-attachments/assets/f3267621-411c-409d-8141-7d5b4ede4327" />

This stage also highlighted the importance of material choice. Standard PLA felt relatively brittle around the handle, where bending loads are concentrated. PLA Tough Plus produced a noticeably more robust prototype and was more suitable for repeated handling.

### CAD Development

<img width="800" height="565" alt="image" src="https://github.com/user-attachments/assets/91c8043a-3f12-444e-a3e1-688ee61bab00" />

Following proof-of-concept testing, I developed the lantern caddy in CAD and integrated it with the existing carousel architecture. The handle was incorporated directly into the carousel, reducing the need for additional components and simplifying assembly.

The CAD model was designed around the constraints of the wider SMILE GO system, including the chassis geometry, carousel position and cooling element. This was important because the retrieval mechanism could not be designed in isolation; it had to remain compatible with the external structure being developed by Ben.

### Final Design

<img width="1181" height="567" alt="image" src="https://github.com/user-attachments/assets/cbdd34c6-eb19-48f2-91c1-7f61e07e307a" />

The final prototype integrated the handle directly into the carousel, creating one clear user interaction point. The mechanism naturally returns to its closed position under gravity, removing the need for springs and reducing mechanical complexity.

A stopper feature was added to prevent the carousel from being accidentally removed completely, helping guide correct operation and reduce user error. The carousel also remains in contact with the cooling element during retrieval, which should help maintain thermal performance, although this requires further experimental validation.

Overall, the lantern caddy should be treated as a proof-of-concept prototype. It demonstrates a promising retrieval strategy based on intuitive operation, low part count and manufacturability, but further integration and testing would be required before deployment.

## Evaluation

The lantern caddy was evaluated against five criteria that were most relevant to the vaccine retrieval mechanism: ease of use, thermal protection, manufacturability, reliability and user error prevention.

<img width="600" height="385" alt="image" src="https://github.com/user-attachments/assets/f5ae9cf1-f4fe-4ce4-aaba-326faf332009" />

| Criterion | Score | Comment |
|---|---:|---|
| Ease of use | 4/5 | The user interaction is simple: lift, retrieve and replace. Although further validation and field testing is required.|
| Thermal protection | 3/5 | The mechanism reduces exposure compared with fully open access, but detailed thermal testing is still required. |
| Manufacturability | 4.5/5 | The part can be 3D printed with minimal additional components. |
| Reliability | 4/5 | The design has few moving parts and avoids springs, hinges and latches. |
| User error prevention | 3.5/5 | The integrated handle and stopper feature help guide correct use. But these have room for improvement.|

The main strength of the lantern caddy is that it simplifies the vaccine retrieval process while reducing mechanical complexity. By removing the need for springs or a hinged door, the design has fewer failure points and is easier to manufacture and assemble.

The main limitation is that thermal performance has not yet been experimentally validated. The prototype demonstrates mechanical feasibility, but future work should measure temperature changes during repeated retrieval cycles to determine whether the concept maintains suitable vaccine storage conditions.

Overall, the lantern caddy should be treated as a promising proof-of-concept rather than a final validated product. It demonstrates a potentially useful direction for future development, especially where usability, manufacturability and reliability are prioritised.

## Repository Contents

The relevant files for this work are stored in the project repository. The exact folder names may be updated as the repository is finalised, but future teams should be able to find the lantern mechanism files in the sections below.

| Folder / File | Description |
|---|---|
| `20260610-Naythan_Lantern_Design.zip` | CAD files for the final SMILE GO assembly and lantern caddy mechanism - zipped and ready for download. |
| `Interim/` | Interim presentation material showing earlier concept development and design evaluation. |
| `Proposal/` | Initial project proposal, early design criteria and team division. |

If a future team continues this work, the most useful starting point is the final CAD assembly, since this shows how the lantern concept is intended to fit within the wider SMILE GO architecture.

## Future Work

The lantern caddy mechanism requires further development before it could be considered field-ready.

The most important next step is full system integration. Due to 3D printing time constraints, the final lantern mechanism was not integrated into a complete fully printed chassis during the project. Now that CAD geometry exists, a future team should print and assemble the complete system to check fit, tolerances and user interaction.

Thermal testing is also essential. The current prototype demonstrates the mechanical concept, but the effect of lifting the carousel on vaccine chamber temperature has not been quantified. Future testing should measure temperature rise during repeated retrieval cycles and compare this with alternative door-based mechanisms.

Further improvements should include:

- Adding a locking feature for transport
- Testing repeated lifting cycles for wear and durability
- Checking whether the stopper feature is strong enough under misuse
- Testing the mechanism with representative vaccine vial sizes
- Conducting user trials with healthcare workers or simulated users
- Comparing PLA Tough+ with PETG, ASA or other more field-suitable materials

Manufacturing recommendations from this project:

- Bambu P2S printers gave the most reliable and high-quality prints.
- PLA Tough+ performed noticeably better than standard PLA for handle durability.
- Sport Mode was useful for rapid prototyping, giving faster prints without a severe quality penalty.
- Extreme Mode was less useful, as quality reduction became more noticeable.
- Low infill is suitable for early fit checks, but higher infill should be used around the handle and load-bearing regions.

## Lessons Learned

A key lesson from this work was the value of challenging the initial framing of the problem. Early discussions suggested a spring-loaded door as a possible solution, but investigating the underlying user need led to a broader question: whether a spring or door was needed at all. This helped shift the project towards a simpler lift-out retrieval mechanism.

The project also reinforced the importance of learning from everyday objects. Inspiration came not only from formal medical products, but also from mechanisms observed in daily life, such as the self-closing gate in the University Library. This encouraged a more open design process and helped identify passive mechanical solutions that reduced part count.

Rapid prototyping was particularly valuable. Retrofitting the lantern idea onto an existing SMILE GO prototype allowed the concept to be tested quickly before investing time in detailed CAD. This reduced development risk and gave confidence that the interaction was feasible.

The main practical limitation was manufacturing time. Large 3D prints created a serious bottleneck, especially when prints failed or when multiple team members required access to the same printers. Future teams should plan print queues early and use small-scale prototypes wherever possible before committing to full-size prints.

Finally, conflicting CAD workflow with Onshape vs Solidworks had a major effect on progress. Imported or converted geometry was often harder to modify than native feature-based SolidWorks models. For future development, it would be worth rebuilding critical parts as clean, editable SolidWorks files so that dimensions, tolerances and interfaces can be changed more easily.
