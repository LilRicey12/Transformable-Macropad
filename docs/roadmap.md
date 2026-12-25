# Transformable Macropad — Development Roadmap

**Status:** Phase I — M0 in progress  
**Scope:** 4 development phases, 14 core milestones, optional stretch-goal track  
**Schedule:** Milestone-driven; no fixed completion deadlines

## 1. Roadmap Purpose and Development Philosophy

This roadmap translates the requirements and success criteria in the [project brief](project-brief.md) into independently verifiable engineering milestones. The brief defines what the finished product must accomplish; this document describes how development will progress.

The roadmap is a living document. Tasks, dependencies and acceptance criteria may be revised as research, testing and experimental evidence improve our understanding. Changes to core product requirements should be reflected in the project brief, not introduced silently through the roadmap.

Development principles:

- Introduce complexity incrementally and preserve previously validated functionality.
- Research just in time: learn enough to attempt the next task, build, test, correct misconceptions and deepen understanding.
- Prefer low-level firmware implementation where practical; investigate deeper abstractions as needed. Implementing an entire USB stack from scratch is not a completion requirement.
- Develop and validate subsystems independently before integrating them.
- Treat documentation, engineering decisions and experimental results as continuous deliverables, not work deferred until closeout.
- Use a microcontroller module on the final custom PCB rather than integrating the bare microcontroller IC and its support circuitry.
- Keep automated physical testing infrastructure, advanced macros and decorative lighting outside the critical path.
- Balance development with university commitments; completion is determined by evidence rather than calendar deadlines.

## 2. Roadmap Overview

| Phase | Milestone | Primary outcome | Status |
| --- | --- | --- | --- |
| I | M0 — Project planning and initial research | Established scope, roadmap and working development environment | In progress |
| I | M1 — USB HID proof of concept | One physical button produces one intended keystroke | Not started |
| I | M2 — Programmable input | Host can reassign the button at runtime | Not started |
| I | M3 — Persistent configuration | Reassigned functionality survives power loss | Not started |
| II | M4 — Firmware development | Scalable multi-key firmware and two persistent profiles | Not started |
| II | M5 — Companion software | Functional Windows profile management and configuration application | Not started |
| II | M6 — Mechanical prototyping | Physical proof of ergonomics and transformation mechanism | Not started |
| II | M7 — Physical position sensing | Reliable endpoint detection and automatic profile selection | Not started |
| II | M8 — Integrated proof of concept | All core subsystems operate together on prototype hardware | Not started |
| III | M9 — Custom PCB design | Fabrication-ready custom PCB design | Not started |
| III | M10 — Final mechanical design | Fabrication-ready enclosure compatible with the PCB | Not started |
| III | M11 — Fabrication and assembly | Complete assembled device | Not started |
| IV | M12 — System validation | Evidence that every core requirement is satisfied | Not started |
| IV | M13 — Project closeout | Reproducible, documented final product and release | Not started |

### 2.1 Milestone Dependencies

```mermaid
flowchart TD
    subgraph P1["Phase I — Foundations"]
        M0["M0 Planning"] --> M1["M1 USB HID"]
        M1 --> M2["M2 Programmable input"]
        M2 --> M3["M3 Persistent configuration"]
    end
    subgraph P2["Phase II — Subsystem development"]
        M4["M4 Firmware"]
        M5["M5 Companion software"]
        M6["M6 Mechanical prototyping"]
        M7["M7 Position sensing"]
        M8["M8 Integrated proof of concept"]
        M4 --> M7
        M6 --> M7
        M4 --> M8
        M5 --> M8
        M6 --> M8
        M7 --> M8
        M4 -.->|Full application integration| M5
    end
    M3 --> M4
    M3 --> M5
    M0 -.->|Early mechanical work permitted| M6
    M3 --> M8
    subgraph P3["Phase III — Product engineering"]
        M9["M9 Custom PCB"]
        M10["M10 Final mechanical CAD"]
        Review["Joint electrical and mechanical design review"]
        M11["M11 Fabrication and assembly"]
        M9 --> Review
        M10 --> Review
        Review --> M11
    end
    M8 --> M9
    M8 --> M10
    subgraph P4["Phase IV — Validation and completion"]
        M12["M12 System validation"] --> M13["M13 Project closeout"]
    end
    M11 --> M12
```

Solid arrows represent primary milestone dependencies; dashed arrows indicate permitted early work or an integration dependency rather than a requirement to finish the entire preceding milestone. Mechanical exploration can start during Phase I once physical requirements are established. M5 backend work can begin independently of M4, with final integration dependent on the firmware's complete profile interface. M9 and M10 are iterative and neither may be released for fabrication until their compatibility is verified.

### 2.2 Milestone Tracking

Each milestone includes an objective, prerequisites, learning objectives, development tasks, deliverables and completion criteria. A checked task records completed work; a milestone is complete only when its completion criteria have supporting evidence.

Update this roadmap as milestones progress. Record actual engineering decisions and troubleshooting in [session logs](../session-logs/), technical concepts in [learning notes](Learning-Notes/), and experimental procedures and results in [testing](../testing/). Retain relevant evidence when refactoring firmware, changing designs or repeating tests.

## 3. Phase I — Foundations

By the end of Phase I, one physical button can generate keyboard input, be reassigned by Windows and retain its configuration after disconnection. This validates the core technological foundation before introducing additional keys, profiles, a hinge or a GUI.

### M0 — Project Planning and Initial Research

**Objective:** Establish a clear direction and acquire enough technical understanding to confidently begin firmware development.

#### Prerequisites

- Initial project concept and available development equipment.

#### Learning Objectives

- Selected microcontroller architecture, capabilities and limitations.
- USB device identification and enumeration fundamentals; distinction between HID keyboard communication and general-purpose data communication.
- Firmware compilation, flashing and debugging workflow.

#### Development Tasks

- [x] Establish repository structure.
- [x] Define project purpose and scope.
- [x] Establish functional and physical requirements.
- [x] Define success criteria.
- [ ] Complete and review the development roadmap.
- [ ] Identify the capabilities and limitations of the selected microcontroller module.
- [ ] Research USB HID fundamentals.
- [ ] Establish the initial firmware development environment.
- [ ] Identify components required for the first breadboard prototype.
- [ ] Document initial conceptual sketches.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Project brief and roadmap | `docs/` |
| Technical research notes | `docs/Learning-Notes/` |
| Conceptual sketches | `design/mechanical/` |
| Planning session documentation | `session-logs/` |

#### Completion Criteria

- The project scope, requirements and roadmap are established.
- The firmware development environment is operational.
- The microcontroller and first-prototype components are identified, with sufficient technical research to start M1.

### M1 — USB HID Proof of Concept

**Objective:** Develop a minimal breadboard and firmware prototype that generates keyboard input from one physical button using a hardcoded assignment.

#### Prerequisites

- M0 completed; firmware development environment operational.
- Microcontroller module, breadboard and physical button available.

#### Learning Objectives

- GPIO configuration; internal and external pull-up and pull-down resistors.
- Mechanical switch bounce, debouncing, edge versus level detection.
- USB HID descriptors, reports, keycodes, press and release behaviour.
- Low-level implementation where practical, without requiring a complete custom USB stack.

#### Development Tasks

- [ ] Establish a basic breadboard circuit with one button.
- [ ] Verify physical button state detection.
- [ ] Investigate and implement debouncing.
- [ ] Implement press-edge detection.
- [ ] Establish USB HID keyboard functionality on Windows.
- [ ] Transmit a hardcoded keyboard input (e.g., A).
- [ ] Verify the corresponding keyboard release.
- [ ] Test repeated and prolonged physical presses and idle behaviour.
- [ ] Document the circuit, firmware and test results.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Prototype firmware | `firmware/` |
| Breadboard schematic | `design/schematics/` |
| Prototype photographs | `media/breadboard/` |
| HID and input processing notes | `docs/Learning-Notes/` |
| Test procedures and results | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Windows recognizes the microcontroller as a keyboard.
- One physical press produces exactly one intended keystroke, including correct release.
- Holding the button does not repeat its assignment; releasing the button produces no unintended keystroke.
- Repeated presses register correctly and no unintended keyboard input occurs while idle.

### M2 — Programmable Input

**Objective:** Allow the Windows host to dynamically reassign the single physical button without changing or reflashing the firmware. At this milestone the mapping may remain volatile; permanent storage is reserved for M3.

#### Prerequisites

- M1 completed, including reliable debouncing and USB HID output.

#### Learning Objectives

- Host-to-device communication; USB interfaces and endpoints.
- Data encoding, serialization and minimal protocol design.
- Command parsing and validation; runtime modification of firmware state.
- Host-side hardware communication and command-line interfaces (CLI).

#### Development Tasks

- [ ] Research available host-to-device communication methods and select an appropriate method.
- [ ] Establish a basic communication channel between Windows and the microcontroller.
- [ ] Transmit and receive a simple test message.
- [ ] Replace the hardcoded assignment with a configurable variable.
- [ ] Establish a minimal configuration protocol and implement firmware-side command parsing.
- [ ] Develop a simple host-side command-line program for configuration.
- [ ] Demonstrate runtime key reassignment (e.g., A to B).
- [ ] Investigate invalid commands and communication failures.
- [ ] Document the protocol and test results.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Configurable firmware | `firmware/` |
| Initial CLI program | `software/` |
| Configuration protocol documentation | `docs/` |
| Technical learning notes | `docs/Learning-Notes/` |
| Communication test results | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- The host can transmit configuration data to the device.
- The physical button can be reassigned without reflashing and multiple consecutive changes work.
- USB keyboard functionality remains operational while configuring the device.
- Invalid configuration messages do not corrupt the current assignment.
- Normal keyboard operation does not depend on the CLI remaining open.

**Scope note:** The CLI is a development and debugging tool, not the final application. Its underlying communication logic should be reusable in M5. No GUI, multiple profiles or permanent storage is required here.

### M3 — Persistent Configuration

**Objective:** Ensure the programmable button retains its applied functionality after complete power loss.

#### Prerequisites

- M2 completed; reliable host communication and runtime key reassignment.

#### Learning Objectives

- Volatile versus non-volatile memory; microcontroller memory architecture.
- Read, write and erase operations for the available non-volatile storage.
- Storage endurance and write limitations.
- Data integrity, configuration validation and startup behaviour.

#### Development Tasks

- [ ] Investigate available non-volatile storage and select an appropriate method.
- [ ] Implement writing configuration data to persistent memory.
- [ ] Implement reading and validating configuration data during startup.
- [ ] Establish a default configuration for uninitialized memory.
- [ ] Investigate invalid or corrupted stored configurations.
- [ ] Avoid unnecessary memory write operations.
- [ ] Test retention across repeated power cycles and configuration changes.
- [ ] Document the storage implementation and results.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Persistent configuration firmware | `firmware/` |
| Memory learning notes | `docs/Learning-Notes/` |
| Storage implementation documentation | `docs/` |
| Power-cycle and retention tests | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Configurations survive complete power loss and the correct mapping loads at startup.
- Configurations can be repeatedly modified and stored.
- Uninitialized or invalid stored data is handled safely.
- Standalone operation requires no host-side program.
- Previously validated M1 and M2 functionality remains operational.

**Phase I exit condition:** Demonstrate a single programmable button with persistent configuration and independent USB keyboard operation.

## 4. Phase II — Subsystem Development

Develop firmware, software and mechanical subsystems in parallel when their prerequisites allow. Switch between disciplines without losing progress. M8 is the integration checkpoint: all core functionality must work on prototype hardware before committing to final fabrication design.

### M4 — Firmware Development

**Objective:** Expand the single-button prototype into a scalable multi-key firmware architecture with two persistent profiles.

#### Prerequisites

- Phase I completed; reliable input processing, runtime reassignment and persistent storage.

#### Learning Objectives

- Scalable GPIO input architectures; direct connections versus switch matrices.
- Embedded software architecture, modular programming, subsystem interfaces and non-blocking design.
- Data structures and memory management; finite state machines.
- HID modifier keys, overlapping inputs and simultaneous key combinations.

#### Development Tasks

- [ ] Refactor single-button firmware into reusable modules.
- [ ] Investigate methods of interfacing multiple switches.
- [ ] Implement independent debouncing and press-edge detection for multiple buttons.
- [ ] Develop a data structure for individual key assignments.
- [ ] Implement simultaneous key combinations and disabled keys.
- [ ] Investigate overlapping physical presses and shared modifiers; avoid stuck keys.
- [ ] Develop a data structure for complete profiles.
- [ ] Expand persistent storage to hold two applied profiles.
- [ ] Implement profile selection using simulated physical states.
- [ ] Expand the configuration protocol to transmit complete profiles.
- [ ] Validate existing and new functionality.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Modular multi-key firmware | `firmware/` |
| Updated breadboard schematics | `design/schematics/` |
| Configuration protocol and firmware architecture documentation | `docs/` |
| Technical learning notes | `docs/Learning-Notes/` |
| Functional test results | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Multiple physical buttons work independently and support a single key, key combination or disabled assignment.
- Holding a button does not repeat its assignment, and modifiers release correctly.
- Two complete profiles can be configured and retained through power loss.
- Simulated state changes select the appropriate mappings.
- Previous functionality remains operational and key count can change without substantial redesign.
- Overlapping input behaviour has been investigated and the supported behaviour documented.

**Scope note:** Three or four representative breadboard buttons and a simulated state input are sufficient for development. Final key count and a physical hinge are not prerequisites.

### M5 — Companion Software Development

**Objective:** Develop a standalone Windows configuration application that manages a local profile library and explicitly applies two selected profiles to the device.

#### Prerequisites

- Phase I completed; functional host-to-device communication.
- Configuration protocol sufficiently defined. Backend work may begin before M4 is complete; full integration requires the complete profile interface from M4.

#### Learning Objectives

- Application architecture and separation of frontend and backend.
- Object-oriented design, data structures, serialization and deserialization.
- Persistent file storage; hardware communication interfaces.
- Input validation, error handling, software unit and integration testing.
- Event-driven application development.

#### Development Tasks

**M5.1 — Communication backend**

- [ ] Refactor M2 CLI communication logic into reusable modules shared by the CLI and eventual GUI where practical.
- [ ] Implement device detection and connection management.
- [ ] Implement complete profile transmission.
- [ ] Handle disconnections and communication failures.
- [ ] Determine whether configuration readback is necessary.

**M5.2 — Profile management**

- [ ] Establish a profile data structure and local persistent storage.
- [ ] Implement creation, deletion, renaming and editing of profiles.
- [ ] Support individual keys, key combinations and disabled keys.
- [ ] Associate one profile with each physical configuration.
- [ ] Validate configurations before transmission.
- [ ] Develop automated backend unit tests for profile operations, serialization and validation; test communication logic with appropriate isolated substitutes where practical.

**M5.3 — Graphical interface**

- [ ] Select an application framework.
- [ ] Establish the application's layout and user experience.
- [ ] Develop the graphical interface with AI assistance.
- [ ] Connect the interface to the independently testable backend.
- [ ] Implement the explicit Apply Configuration action.
- [ ] Display connection status and configuration errors.
- [ ] Refine the application's professional appearance.
- [ ] Perform application-to-device integration tests.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Communication backend, profile management and GUI | `software/` |
| Software architecture documentation | `docs/` |
| Technical learning notes | `docs/Learning-Notes/` |
| Automated software tests | `testing/automated/` |
| Integration tests and results | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Profiles can be created, edited, renamed and deleted, and the library persists after closing the application.
- All supported key assignments are configurable.
- One profile can be associated with each physical configuration; only the two applied profiles are stored on the device.
- Device configurations change only through explicit Apply.
- Invalid configurations and communication failures are handled appropriately.
- The device remains functional after the application closes.
- The application has a professional, intuitive interface; core backend functionality is independently testable and basic automated unit tests pass.

**Scope note:** The initial application does not require profile duplication, import/export or advanced macros. Device configuration readback remains an implementation decision. AI-assisted frontend development is permitted; the primary learning focus is backend functionality and system integration.

### M6 — Mechanical Prototyping

**Objective:** Build a physical, mechanically functional prototype with representative switches and keycaps but without requiring integrated electronics. Establish ergonomics and a viable transformation mechanism before final PCB and enclosure design.

#### Prerequisites

- Physical requirements established; access to prototyping materials and CAD software.
- No dependency on completed firmware or companion software; early work may begin during Phase I.

#### Learning Objectives

- Parametric CAD, mechanical assemblies and joints.
- Dimensional tolerances, clearances and ergonomic design.
- Hinge mechanisms, positional retention and mechanical play.
- Material properties, additive manufacturing, fatigue and wear.
- Cable routing through moving assemblies.

#### Development Tasks

**M6.1 — Ergonomics and dimensions**

- [ ] Measure natural finger reach during mouse operation and establish acceptable mouse clearance.
- [ ] Build inexpensive physical mock-ups (e.g., cardboard).
- [ ] Investigate mechanical switches and keycap dimensions.
- [ ] Determine the number and arrangement of keys.
- [ ] Evaluate both configurations and establish preliminary dimensions.

**M6.2 — Mechanical mechanism**

- [ ] Investigate hinge, locking and detent mechanisms.
- [ ] Develop preliminary CAD models and fabricate experimental physical mechanisms.
- [ ] Evaluate rotational movement, endpoint retention and mechanical play.
- [ ] Investigate electrical cable routing between arms.
- [ ] Evaluate candidate position sensor mounting locations.
- [ ] Test stability during key actuation.

**M6.3 — Mechanical design validation**

- [ ] Fabricate and assemble a representative mechanical prototype with actual switches, keycaps and functioning hinge.
- [ ] Evaluate physical ergonomics and mouse clearance.
- [ ] Test repeated transformations and transportation practicality.
- [ ] Refine the design based on experimental results.
- [ ] Establish mechanical constraints for custom PCB development.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Conceptual sketches and experimental CAD models | `design/mechanical/` |
| Mechanical design constraints | `docs/` |
| Prototype photographs | `media/construction/` |
| Mechanical testing results | `testing/experiments/` |
| CAD and mechanical learning notes | `docs/Learning-Notes/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Key count, placement and preliminary dimensions are established.
- A physical representative prototype demonstrates practical ergonomics in both configurations.
- A viable transformation mechanism with stable endpoints has been demonstrated.
- A viable method of routing electrical connections between arms has been identified.
- Mechanical constraints are sufficiently defined to begin subsequent PCB development.

**Scope note:** This milestone is about discovering and proving the physical design. A professionally finished enclosure and fully integrated custom PCB are not required until Phase III.

### M7 — Physical Position Sensing

**Objective:** Replace simulated state inputs with a reliable physical sensing mechanism that selects the appropriate stored profile at each endpoint.

#### Prerequisites

- M4 profile selection functionality established.
- M6 mechanism sufficiently developed to investigate sensor placement; candidate sensing components available.

#### Learning Objectives

- Mechanical versus contactless sensing; Hall effect sensors, magnets, limit switches and rotary position sensors.
- Sensor selection, electrical interfacing, placement and tolerances.
- Signal conditioning, noise immunity and state machine integration.

#### Development Tasks

- [ ] Investigate candidate position sensing methods and compare size, reliability, complexity and mechanical compatibility.
- [ ] Develop independent breadboard experiments for promising candidates.
- [ ] Determine suitable sensor placement within the mechanical assembly.
- [ ] Implement physical endpoint detection and integrate sensor inputs into firmware.
- [ ] Retain the previous active profile during intermediate positions until the opposite endpoint is reached.
- [ ] Establish startup behaviour when neither endpoint is detected.
- [ ] Investigate ambiguous or invalid sensor readings.
- [ ] Test repeated transformations in both directions.
- [ ] Document selected sensing method, reasoning and test results.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Sensor research and comparison | `docs/Learning-Notes/` |
| Sensor circuit schematics | `design/schematics/` |
| Sensor mounting prototypes | `design/mechanical/` |
| Integrated sensing firmware | `firmware/` |
| Sensor validation results | `testing/experiments/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Both endpoints are reliably detected.
- Intermediate positions retain the previous profile; reaching the opposite endpoint changes it.
- Repeated transformations do not cause unintended profile changes.
- Startup behaviour and handling of invalid sensor states are defined and validated.
- The sensing mechanism is compatible with the mechanical design and its electrical requirements are established for PCB development.

### M8 — Integrated Proof of Concept

**Objective:** Demonstrate all core electrical, firmware, mechanical and software functionality together before committing to custom PCB fabrication and final enclosure design.

#### Prerequisites

- M4 multi-key firmware and persistent profiles completed.
- M5 functional companion software completed.
- M6 functional mechanical prototype and established dimensions completed.
- M7 physical position sensing completed.

#### Learning Objectives

- System integration and subsystem interface management.
- Integration testing and cross-disciplinary troubleshooting.
- Preliminary performance measurements; electrical and mechanical compatibility.

#### Development Tasks

- [ ] Connect physical switches from the mechanical prototype to the prototype electronics.
- [ ] Integrate the position sensor into the mechanical prototype.
- [ ] Connect complete firmware to the companion application.
- [ ] Configure and explicitly apply two distinct profiles.
- [ ] Verify automatic profile switching during transformation.
- [ ] Verify standalone operation and configuration retention after power loss.
- [ ] Investigate integration-related bugs and limitations.
- [ ] Conduct preliminary input latency measurements.
- [ ] Review component selection and electrical requirements.
- [ ] Establish interfaces and constraints necessary for final PCB and enclosure design.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Integrated functional prototype | Physical assembly |
| Complete prototype schematics | `design/schematics/` |
| Integrated firmware | `firmware/` |
| Functional companion application | `software/` |
| Integration test results | `testing/experiments/` |
| Prototype demonstrations | `media/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- All core electronic and software functionality operates together.
- Transformation changes profiles at the intended endpoints and retains the previous profile in between.
- Both profiles can be configured in the application and persist through power loss.
- Standalone operation is demonstrated.
- No unresolved critical functional issues remain.
- Electrical and mechanical requirements are sufficiently established to begin final design.

**Scope note:** External breadboards, temporary wiring and unfinished surfaces are acceptable. This is the first fully functional physical prototype, not the finished product.

**Phase II exit condition:** Demonstrate all core functionality in an integrated prototype, with key count, component selection and mechanical constraints sufficiently established for final design. The custom PCB and finished enclosure are not yet required.

## 5. Phase III — Product Engineering

Translate proven subsystem designs into a polished product. PCB and mechanical CAD must converge through compatibility checks; fabrication may require iteration.

### M9 — Custom PCB Design

**Objective:** Design fabrication-ready custom PCB hardware incorporating the validated electronics, a microcontroller module and established mechanical constraints.

#### Prerequisites

- M8 completed.
- Final key count, arrangement, selected components and position sensing validated.
- Mechanical dimensions and mounting constraints established. Coordinate iteratively with M10.

#### Learning Objectives

- PCB design software, schematic capture, symbols and footprints.
- PCB layer structure, trace routing and width, ground planes, power distribution and decoupling.
- USB signal integrity as applicable to the module and connector implementation.
- Electrical/design rule checks, design for manufacturing and assembly, PCB fabrication.

#### Development Tasks

**M9.1 — Schematic development**

- [ ] Select PCB design software and learn schematic capture.
- [ ] Determine the number of PCBs and inter-arm electrical connections.
- [ ] Establish integration of the selected microcontroller module; direct bare-IC integration is out of scope.
- [ ] Design power distribution and USB connections as applicable.
- [ ] Incorporate switch and sensor circuitry.
- [ ] Include appropriate programming/debugging connections and test access.
- [ ] Complete electrical rule checking.

**M9.2 — PCB layout**

- [ ] Establish board dimensions and mounting locations.
- [ ] Verify footprints against component datasheets and actual parts where practical.
- [ ] Position switches according to the validated mechanical layout.
- [ ] Place remaining components and route electrical connections.
- [ ] Establish ground planes and power distribution.
- [ ] Review applicable USB routing requirements.
- [ ] Consider test point placement.
- [ ] Complete design rule checking.

**M9.3 — Manufacturing preparation**

- [ ] Review manufacturer capabilities and constraints.
- [ ] Verify compatibility with M10, including component heights, connector access and mounting holes.
- [ ] Review schematic and layout against validated prototype circuitry.
- [ ] Generate Gerber and drill files and any required manufacturing documentation.
- [ ] Produce a bill of materials.
- [ ] Inspect fabrication files before ordering.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Electrical schematics | `design/schematics/` |
| PCB source and fabrication files | `design/pcb-layout/` |
| Bill of materials | `docs/` |
| PCB design learning notes | `docs/Learning-Notes/` |
| Design review documentation | `testing/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- All validated prototype circuitry is represented in the PCB design.
- Component footprints and electrical connections have been verified.
- Electrical and design rule checks pass or justified exceptions are documented.
- PCB is compatible with final mechanical CAD.
- Fabrication files are complete, inspected and ready for submission following the joint review.

**Scope note:** A microcontroller module is a confirmed design decision. Board count, interconnections, PCB software and exact layout remain engineering decisions.

### M10 — Final Mechanical Design

**Objective:** Refine M6's validated mechanical prototype into a professional, fabrication-ready enclosure incorporating the custom PCB hardware.

#### Prerequisites

- M6, M7 and M8 completed.
- M9 board dimensions and component placement sufficiently established. M9 and M10 develop alongside each other; neither is finalized without compatibility review.

#### Learning Objectives

- Advanced parametric CAD and tolerance analysis.
- PCB/enclosure integration, fasteners, mounting and design for assembly.
- 3D printing orientation, material selection and surface finish.
- Mechanical stress, reinforcement and industrial design.

#### Development Tasks

**M10.1 — Internal integration**

- [ ] Import or model PCB geometry within CAD.
- [ ] Establish PCB mounting locations and verify switch/keycap clearances.
- [ ] Accommodate the microcontroller module and position sensors.
- [ ] Establish accessible USB-C connector placement.
- [ ] Finalize internal and inter-arm wiring routes and strain relief.

**M10.2 — External design**

- [ ] Refine enclosure geometry and finalize hinge and positional retention.
- [ ] Minimize mechanical play and establish a cohesive visual design.
- [ ] Select materials and surface finish.
- [ ] Incorporate anti-slip features.
- [ ] Consider accessibility for assembly and maintenance.

**M10.3 — Fabrication preparation**

- [ ] Verify component clearances, tolerances and interference in both physical configurations.
- [ ] Print experimental sections where necessary.
- [ ] Verify compatibility with M9 PCB design.
- [ ] Generate final printable files.
- [ ] Establish assembly procedures.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Final CAD source, printable files and complete assembly model | `design/mechanical/` |
| Mechanical bill of materials and assembly instructions | `docs/` |
| Mechanical design review | `testing/` |
| Technical learning notes | `docs/Learning-Notes/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- All electronics fit within the enclosure; mounting locations and clearances verified.
- Both physical configurations are free from unintended interference.
- Hinge, sensors and inter-arm wiring are accommodated.
- Professional appearance requirements are addressed.
- The planned hardware can be assembled, and fabrication files are ready following joint M9/M10 review.

#### Joint M9/M10 Fabrication Gate

- [ ] Confirm board outline, mounting holes, switch spacing, component heights and enclosure geometry agree.
- [ ] Confirm connector access, sensor mounting, hinge movement and inter-arm wiring clearances.
- [ ] Confirm electrical and mechanical design reviews are documented.
- [ ] Verify manufacturing files and bills of materials before release to fabrication.

### M11 — Fabrication and Assembly

**Objective:** Manufacture custom PCBs and mechanical components, bring up the hardware independently and integrate the finished physical device.

#### Prerequisites

- M9 and M10 completed; electrical and mechanical compatibility and fabrication files reviewed.
- Required components identified; procure components as needed during fabrication.

#### Learning Objectives

- PCB ordering, manufacturing, soldering and board bring-up.
- Electrical inspection, continuity and short-circuit testing.
- 3D printing, post-processing and mechanical assembly.
- Hardware troubleshooting, manufacturing defects and design iteration.

#### Development Tasks

**M11.1 — Fabrication**

- [ ] Submit reviewed PCB fabrication files.
- [ ] Order required electronic and mechanical components.
- [ ] Print enclosure and mechanical components.
- [ ] Inspect fabricated parts for defects and verify dimensions.
- [ ] Perform necessary surface finishing and post-processing.

**M11.2 — PCB assembly and bring-up**

- [ ] Inspect unpopulated boards and test for unintended shorts and continuity issues.
- [ ] Populate and solder incrementally.
- [ ] Verify power distribution before installing the microcontroller module.
- [ ] Install and test the module.
- [ ] Verify switch and sensor circuitry.
- [ ] Flash validated firmware.
- [ ] Confirm PCB functionality independently of the enclosure.

**M11.3 — Final assembly**

- [ ] Assemble the transformation mechanism.
- [ ] Install PCBs, switches and position sensors.
- [ ] Establish inter-arm electrical connections and verify wiring clearances and strain relief.
- [ ] Install keycaps and anti-slip components.
- [ ] Complete enclosure assembly.
- [ ] Perform preliminary functional testing and address fabrication/assembly issues.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Fabricated and assembled PCBs and mechanical components | Physical hardware |
| Fully assembled macropad | Physical product |
| Updated BOM and assembly instructions | `docs/` |
| PCB bring-up test results | `testing/experiments/` |
| Construction photographs and videos | `media/construction/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- Custom PCBs are fabricated, assembled and electrically functional.
- Mechanical components are fabricated and successfully assembled.
- Electronics are fully enclosed and integrated.
- Both physical configurations operate correctly.
- Core firmware and software remain operational on the custom hardware.
- No critical fabrication or assembly issues remain; the device is ready for comprehensive validation.

**Scope note:** First-pass fabrication success is not assumed. If a design problem is discovered, document it, return to M9 or M10, revise the design and refabricate as necessary.

**Phase III exit condition:** Complete a physically assembled and functional macropad using the custom PCB and professional enclosure, ready for final validation.

## 6. Phase IV — Validation and Completion

Demonstrate that the final assembled device meets the project brief, then preserve reproducible designs, evidence and lessons learned.

### M12 — System Validation

**Objective:** Verify the finished macropad against every core requirement and success criterion in the project brief, recording reproducible evidence.

#### Prerequisites

- M11 completed; fully assembled device and functional application.
- No unresolved critical assembly issues.

#### Learning Objectives

- Requirements-based validation and traceability.
- Experimental design, performance measurement, reliability and repeatability.
- Boundary testing, failure analysis and engineering acceptance criteria.

#### Development Tasks

**M12.1 — Functional validation**

- [ ] Test every physical key with individual assignments, combinations and disabled mappings.
- [ ] Test prolonged and repeated physical presses; verify modifier release.
- [ ] Test profile creation, editing, renaming and deletion.
- [ ] Verify explicit configuration application and persistent storage.
- [ ] Test standalone operation on another compatible Windows computer without companion software installed or running.
- [ ] Test communication failures and unexpected disconnections.

**M12.2 — Electrical and performance validation**

- [ ] Measure input latency and evaluate input reliability and repeatability.
- [ ] Verify stable power delivery.
- [ ] Test USB-C to USB-A and USB-C to USB-C cable operation.
- [ ] Investigate unintended or missed inputs.
- [ ] Verify operation through repeated power cycles.

**M12.3 — Mechanical validation**

- [ ] Test repeated transformations and verify intermediate-position profile retention.
- [ ] Evaluate hinge stability, mechanical play and inter-arm electrical connectivity.
- [ ] Inspect wiring after repeated transformations.
- [ ] Verify resistance to sliding during normal actuation.
- [ ] Evaluate ergonomics, mouse clearance and transportation practicality.
- [ ] Inspect the finished product's appearance, alignment, enclosure protection and build quality.

**M12.4 — Requirements review**

- [ ] Review every core requirement and success criterion in the project brief.
- [ ] Record supporting evidence in a requirements traceability matrix.
- [ ] Identify and resolve failed requirements.
- [ ] Repeat relevant tests after modifications.
- [ ] Complete the final validation report.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Functional, performance and mechanical test results | `testing/experiments/` |
| Requirements traceability matrix and final validation report | `testing/` |
| Development session logs | `session-logs/` |

#### Completion Criteria

- All core functional and physical requirements have supporting evidence.
- Performance meets the acceptance criteria established during development.
- No unresolved critical defects remain.
- Validation procedures and results are documented and reproducible.
- The finished device demonstrates both intended workflows.

**Scope note:** Manual functional and mechanical endurance testing, basic automated software unit testing and AD3 measurements where applicable are core work. A Raspberry Pi hardware testing station or servo-actuated fixture is optional. Establish quantitative latency, endurance and reliability targets during research and validation planning rather than imposing arbitrary values now. A mandatory multi-week everyday-use trial is not required.

#### Example Requirements Traceability Matrix

The final matrix should cover all FR, PR and SC identifiers in the project brief. These examples illustrate the intended format; results remain pending until tests are performed.

| Requirement | Validation method | Evidence | Result |
| --- | --- | --- | --- |
| FR-03 — One execution per press | Repeated and prolonged physical presses | Pending | Pending |
| FR-06 — Intermediate state retention | Transformation in both directions | Pending | Pending |
| FR-08 — Persistent profiles | Disconnect and reconnect | Pending | Pending |
| PR-08 — Surface stability | Normal key actuation | Pending | Pending |
| PR-12 — Mechanical play | Hinge inspection and measurement | Pending | Pending |

### M13 — Project Closeout

**Objective:** Finalize documentation, preserve engineering knowledge and ensure the completed device is relatively easy to reproduce.

#### Prerequisites

- M12 completed; core requirements satisfied and validation results documented.
- Final hardware, firmware and companion software operational.

#### Learning Objectives

- Technical documentation and engineering design reproducibility.
- Hardware/software version management.
- Project evaluation and retrospective analysis.

#### Development Tasks

**M13.1 — Technical documentation**

- [ ] Finalize electrical schematics, PCB source and fabrication files.
- [ ] Finalize mechanical CAD and printable files.
- [ ] Complete the bill of materials.
- [ ] Document hardware assembly procedures.
- [ ] Document firmware compilation and flashing.
- [ ] Document companion software installation and usage.
- [ ] Identify all dependencies and required tools.

**M13.2 — Repository closeout**

- [ ] Review repository organization, learning notes and session logs.
- [ ] Verify documentation links and file references.
- [ ] Finalize the project brief to reflect the actual completed product.
- [ ] Update the roadmap to record actual development progress.
- [ ] Produce final photographs and demonstration videos.
- [ ] Finalize the README.
- [ ] Create a versioned GitHub release.

**M13.3 — Project reflection**

- [ ] Compare the original concept with the finished product.
- [ ] Evaluate major engineering decisions and successful development practices.
- [ ] Identify mistakes and opportunities for improvement.
- [ ] Summarize technical knowledge gained and potential future extensions.
- [ ] Write a personal project reflection.

#### Deliverables

| Deliverable | Location |
| --- | --- |
| Final README | `README.md` |
| Completed project brief, roadmap, BOM and reproduction instructions | `docs/` |
| Final design files | `design/` |
| Final firmware and application source | `firmware/ and software/` |
| Final validation report | `testing/` |
| Final photographs and demonstrations | `media/final/` |
| Project reflection | Final session log and README |
| Versioned release | GitHub Releases |

#### Completion Criteria

- Repository accurately represents the completed product.
- Another person can reasonably reproduce it using the documentation and design files.
- All core requirements have documented validation evidence.
- Final firmware and software versions are identifiable.
- Personal project reflection is complete.
- Incomplete stretch goals do not prevent closure.

## 7. Optional Stretch-Goal Track

Stretch goals may be explored when core functionality is stable or when they offer useful independent learning opportunities. They must not block a core milestone or project completion.

| ID | Optional work | Suggested entry point |
| --- | --- | --- |
| SG-01 | Automated electronic key actuation and independent USB output verification | After M4; extend after M8 if useful |
| SG-02 | Mechanical actuation and transformation endurance fixture | After M6/M7; adapt to final hardware if desired |
| SG-03 | Reusable Raspberry Pi and AD3 embedded testing infrastructure | Independently of the core path; integrate when appropriate |
| SG-04 | Configurable decorative LED/RGB lighting | After core firmware, communication and application functionality are established |
| SG-05 | Advanced timed keystroke sequences | After the core simultaneous-combination model is validated |

Automated software backend unit tests in M5 are core development work, not part of the optional hardware testing station.

## 8. Current Next Step

Complete M0: review this roadmap, identify and research the selected microcontroller, establish the firmware development environment, prepare the first breadboard prototype, and record initial conceptual sketches and the planning session.

The next implementation target is intentionally small: one button producing one intended keystroke on Windows.

