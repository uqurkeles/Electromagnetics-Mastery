# References — Course Source Map

> Bibliographic and scope index, **not redistributed textbook files**. Possession in the ChatGPT project does not imply public redistribution rights. Editions and exact source page numbers are checked at lesson time. Avoid linking unauthorized scans.

## Core mathematical and field theory
- Matthew N. O. Sadiku, *Elements of Electromagnetics*, 7th ed. **Primary framework: chapters 1–14**.
- David M. Pozar, *Microwave Engineering*, 4th ed. RF, line theory, waves, networks, S-parameters.

## PCB, SI and PI
- Eric Bogatin, *Signal and Power Integrity – Simplified*, 3rd ed. Physical R/L/C, traces, reflections, crosstalk, differential signals, S-parameters, PDN.
- Howard W. Johnson & Martin Graham, *High-Speed Digital Design: A Handbook of Black Magic*. Measurement, transmission lines, layer stacks, vias and connectors.
- Howard W. Johnson & Martin Graham, *High-Speed Signal Propagation: Advanced Black Magic*. Advanced lossy digital channel models.
- Larry D. Smith & Eric Bogatin, *Principles of Power Integrity for PDN Design – Simplified*. PDN impedance, via/capacitor mounting, planes and return transitions.
- Clayton R. Paul, *Inductance: Loop and Partial*. Loop/partial inductance, PCB interconnects, via and connector modeling.

## EMI/EMC design and troubleshooting
- Henry W. Ott, *Electromagnetic Compatibility Engineering*. Grounding, shielding, PCB, cables, filtering, design practices.
- Clayton R. Paul, *Introduction to Electromagnetic Compatibility*, 2nd ed. Coupling models, cable theory, SI and conducted/radiated emissions.
- Tim Williams, *EMC for Product Designers*, 5th ed. Product-specific EMC planning, measurements, test setups and compliance context; standards references may be dated.
- Patrick G. André & Kenneth Wyatt, *EMI Troubleshooting Cookbook for Product Designers*. Practical pre-compliance debugging, probe construction, emissions/immunity troubleshooting.

## Application-specific complementary sources (as needed)
- Robert W. Erickson & Dragan Maksimović, *Fundamentals of Power Electronics* — converters, magnetics and filter-system interaction.
- Constantine A. Balanis, *Antenna Theory: Analysis and Design* — advanced antenna/RF topics.
- High-voltage engineering and insulation references — select appropriate source during EM-09.
- Manufacturer notes from TI, Analog Devices, Würth Elektronik, Keysight, Tektronix, Rohde & Schwarz.
- MIT OpenCourseWare electromagnetics open textbooks and course notes.

## Standards index: verify the current edition and applicability
- General commercial: CISPR 11, CISPR 16, CISPR 32/35; IEC 61000-4 and -6 families; IEC 61326-1.
- Defense/aviation: MIL-STD-461, MIL-STD-464, RTCA DO-160, MIL-STD-704, MIL-STD-1275.
- Automotive: CISPR 25, ISO 11452, ISO 7637, ISO 10605, ISO 16750, UNECE R10.
- PCB/safety/drives: IPC-2221/2222, IPC-2152, IPC-6012, IPC-A-600/A-610, IEC 60664, IEC 61800-3, IEC 61800-5-1, IEC 62368-1.
- Standards are frequently paywalled or revised; this list is **not** an assertion that their text is available, applicable or current.

## Tools
ANSYS Maxwell, HFSS / 3D Layout, SIwave, Q3D Extractor, Circuit, Icepak; optional EMC Plus/CST; Altium; LTspice; Python/PyAEDT; openEMS; scikit-rf. FEMM and MATLAB/Simulink are optional historical tools, not required in the learner's current EM/Magnetics workflow. Select solvers by assumptions, frequency, geometry, licenses and error budget.

## Source availability checked 2026-12-27

The 11 project PDFs correspond to Sadiku, Pozar, Bogatin SPI, Johnson/Graham high-speed design and propagation (two books), Smith/Bogatin PDN, Paul Inductance, Paul EMC, Ott EMC, Williams EMC and André/Wyatt troubleshooting. Presence checked in the private project; edition checks made on available title/metadata for relevant works. Further application sources listed above are optional references, not claims of local PDF access. No PDF copied here. Check section/page and standard applicability at the lesson that uses it.

## Working method
For each lesson maintain a reference map (book/edition/chapter/section; tool document; standard/edition); distinguish source-derived results, calculations, simulated observations and unverified assumptions. Source PDFs remain in private learning context and are **not uploaded to public GitHub**.
