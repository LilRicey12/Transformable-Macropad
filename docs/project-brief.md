# Transformable Macropad — Project Brief

**Project status:** Planning and research  
**Project type:** Personal engineering project  
**Initial target platform:** Windows

## 1. Project Purpose

The purpose of this project is to design and construct a compact, transformable, programmable macropad tailored to my personal gaming and productivity workflows.

Existing commercial macropads are often expensive relative to their functionality and typically follow a conventional square or rectangular form factor. I want a peripheral that accommodates my high-DPI mouse usage and keyboard-centric programming workflow in Vim, rather than adapting my workflow around an existing product. The device should allow me to define its functionality through configurable key assignments and adapt its physical form to the task at hand.

The project is also an opportunity to develop practical experience in embedded systems, firmware development, USB communication, application software, custom PCB design, mechanical CAD, fabrication, system integration and hardware validation.

## 2. Intended Outcome

The intended outcome is a fully functional, compact, durable and professionally finished wired macropad for personal use. It will support two physical configurations:

- **L-shaped configuration (90°):** An inverted L positioned above and beside the mouse, allowing convenient access to additional keys with minimal hand repositioning during high-DPI gaming.
- **Straight-bar configuration (180°):** A straight arrangement suitable for positioning above or below the keyboard during keyboard-centric productivity and programming in Vim. This configuration should also lend itself to transportation.

A Windows companion application will allow key assignments and profiles to be managed without modifying or reflashing the firmware. Once configurations have been applied, the macropad will operate independently of the application, retaining its mappings even when disconnected or moved to another compatible computer.

The final device will incorporate custom PCB hardware and a custom mechanical enclosure. It should be a polished peripheral suitable for everyday use at home and university, rather than simply a working electronics prototype.

Commercial manufacturing and designing for a general consumer market are outside the current scope. However, the project will be documented sufficiently for another person to reproduce it relatively easily.

## 3. Functional Requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Operate as a wired USB HID keyboard on Windows. |
| FR-02 | Allow each physical key to be assigned an individual key, a simultaneous key combination or no output (disabled). |
| FR-03 | Execute an assignment once per debounced physical press transition. Holding a button must not repeatedly execute the assignment. |
| FR-04 | Support key combinations containing modifier keys and correctly release the generated inputs. |
| FR-05 | Detect the two physical endpoint configurations and select the corresponding profile automatically. |
| FR-06 | Retain the previously active profile during intermediate hinge positions until the opposite endpoint is reached. |
| FR-07 | Store exactly two applied profiles in persistent device memory, one for each physical configuration. |
| FR-08 | Retain applied profiles after disconnection or power loss. |
| FR-09 | Allow profile and key assignment changes through companion software without reflashing the firmware. |
| FR-10 | Operate with the stored profiles without the companion software installed or running, including on another compatible Windows computer. |
| FR-11 | Provide a software profile library supporting multiple user-defined profiles, without an arbitrary fixed profile count limit. |
| FR-12 | Allow profiles to be created, deleted, renamed and edited in the companion software. |
| FR-13 | Allow one software profile to be assigned to each physical configuration and transfer the selected pair only through an explicit Apply action. |

### 3.1 Key Assignments

| Assignment | Example | Expected behaviour |
| --- | --- | --- |
| Individual key | `F5` | Generate one key press and release. |
| Key combination | `Ctrl+Shift+S` | Generate one combined shortcut and release the generated inputs. |
| Disabled | None | Generate no keyboard input. |

The device is a programmable shortcut peripheral, not a general-purpose macro execution engine. Timed keystroke sequences and scripting are outside the core scope.

Support for simultaneous physical button presses is desirable, but overlapping inputs, shared modifiers, USB report limitations and the precise resulting behaviour will be explored during firmware development. The design must avoid unintentionally stuck keys or modifiers.

### 3.2 Profile Architecture

The companion application maintains the user's profile library. The microcontroller holds only the two applied profiles necessary for standalone operation. The active profile is selected exclusively by the device's physical configuration; there is no manual profile override or on-device profile browsing.

```mermaid
flowchart TD
    A[Windows companion application] --> B[Local profile library]
    B --> C[Assign L-shaped and straight-bar profiles]
    C --> D[Apply Configuration]
    D --> E[USB configuration transfer]
    E --> F[Persistent device storage]
    F --> G[90-degree profile]
    F --> H[180-degree profile]
    G --> I[Active profile selected by physical state]
    H --> I
```

A user may create, rename, edit or delete profiles in the software without immediately modifying the stored device configurations. Profile duplication, import and export are outside the initial scope. Whether the application needs to read existing configurations back from the device remains an open decision.

### 3.3 Physical State Behaviour

| Current active state | Detected physical position | Resulting active state |
| --- | --- | --- |
| L-shaped | 90° endpoint or intermediate position | L-shaped |
| L-shaped | 180° endpoint | Straight bar |
| Straight bar | 180° endpoint or intermediate position | Straight bar |
| Straight bar | 90° endpoint | L-shaped |

```mermaid
stateDiagram-v2
    state "L-shaped profile" as L
    state "Straight-bar profile" as B
    L --> B: 180-degree endpoint reached
    B --> L: 90-degree endpoint reached
    L --> L: Intermediate position
    B --> B: Intermediate position
```

The endpoint detection method and acceptable mechanical and sensing tolerances will be established through experimentation. Startup behaviour when the device is powered on between endpoints remains undecided. A dedicated physical profile indicator is not required.

## 4. Physical Requirements

| ID | Requirement |
| --- | --- |
| PR-01 | Transform between 90° and 180° physical configurations. |
| PR-02 | Remain mechanically stable in both endpoint configurations during normal operation. |
| PR-03 | Provide convenient key access with minimal hand repositioning. |
| PR-04 | Minimize interference with normal mouse movement in the L-shaped configuration. |
| PR-05 | Be sufficiently compact for everyday transportation. |
| PR-06 | Withstand regular transportation in a backpack. |
| PR-07 | Maintain reliable electrical connections throughout repeated transformations. |
| PR-08 | Remain stationary during normal key actuation without attachment to the desk. |
| PR-09 | Have a professional, cohesive external appearance. |
| PR-10 | Enclose and protect internal electronics and wiring. |
| PR-11 | Maintain consistent component alignment and spacing. |
| PR-12 | Transform smoothly without excessive mechanical play. |
| PR-13 | Provide a clean, detachable USB-C device connection, supporting USB-C to USB-A and USB-C to USB-C cables. The connection and cable routing should avoid undue mechanical strain. |
| PR-14 | Incorporate custom PCB hardware and a custom mechanical enclosure in the final assembly. |

Two-handed transformation is acceptable. Keys will primarily be identified through muscle memory, with numbered keycaps as a possible alternative. Serviceability is a secondary consideration, not a strict requirement.

Overall dimensions, key count, key spacing, switch type, hinge mechanism, enclosure material and inter-arm electrical connections will be determined through ergonomic and mechanical prototyping rather than fixed prematurely.

## 5. System Architecture

The system is divided into five major subsystems. These boundaries define responsibilities, not fixed implementation technologies.

| Subsystem | Responsibilities |
| --- | --- |
| Electrical hardware | USB power, switches, physical position sensing, custom PCB hardware and electrical interconnections. |
| Firmware | Input processing, debouncing, USB HID reports, key assignment execution, physical state detection, profile selection and persistent configuration storage. |
| Communication | Transfer of applied configurations between the Windows host and device; device readback if justified during development. |
| Companion software | Local profile library, key assignment editing, profile-to-state association, explicit application of configurations and user interface. |
| Mechanical assembly | Ergonomics, transformation mechanism, endpoint stability, enclosure, component mounting and protection of internal connections. |

```mermaid
flowchart TD
    subgraph Host[Windows host computer]
        App[Companion software]
        OS[Operating system keyboard input]
    end
    subgraph Device[Macropad]
        MCU[Microcontroller and firmware]
        Store[Persistent profile storage]
        Keys[Mechanical key switches]
        Sense[Physical position sensing]
        MCU <--> Store
        Keys --> MCU
        Sense --> MCU
    end
    App -->|Configuration over USB| MCU
    MCU -->|USB HID keyboard reports| OS
    Mechanical[Mechanical assembly] --> Keys
    Mechanical --> Sense
```

The device will receive power and communicate through wired USB. Wireless communication and battery management are not part of the initial scope.

The companion application's interface may be developed with AI assistance. My primary software development focus will be the underlying functionality, communication, configuration logic and integration with the embedded system. Specific programming languages, frameworks, communication methods and PCB topology will be selected during development.

## 6. Design Goals

- **Modularity:** Develop and validate individual subsystems independently wherever practical.
- **Maintainability:** Keep hardware and software understandable and reasonably maintainable, without making serviceability a prerequisite for completion.
- **Reliability:** Provide consistent input, profile selection and configuration retention during everyday operation.
- **Responsiveness:** Minimize perceptible input latency without compromising reliable input processing.
- **Simplicity:** Avoid unnecessary features and complexity, especially during initial development.
- **Extensibility:** Preserve reasonable opportunities for future functionality without making speculative features a core requirement.
- **Professional quality:** Prioritize a finished, cohesive appearance and solid mechanical construction alongside functionality.
- **Ergonomics and portability:** Integrate naturally into existing gaming and programming workflows and be practical to transport regularly.
- **Reproducibility:** Document decisions, designs and assembly sufficiently for another person to recreate the final device.

## 7. Project Constraints

- The device is designed for personal use, not commercial manufacturing or universal consumer ergonomics.
- Windows is the initial supported platform. Linux, macOS and cross-platform configuration software are not required.
- Development must accommodate university coursework and other commitments.
- USB HID development, custom PCB design and mechanical CAD involve significant first-time learning.
- Fabrication depends on available equipment, components and manufacturing services.
- No fixed financial budget or completion deadline has been established. Cost remains an engineering consideration, not a hard constraint.
- Most major development equipment is already available. Anticipated project expenses primarily include PCB orders, 3D printing filament, mechanical switches and related hardware.
- Quality and functionality take precedence over minimizing cost.
- The core device must not depend on an automated testing station, wireless connectivity, a battery or advanced macro execution.

## 8. Success Criteria

The project will be considered complete when the final device has been fabricated, assembled and integrated, and its core requirements have been successfully validated and documented. A mandatory extended period of everyday use is not required before project closeout.

| ID | Success criterion | Verification approach |
| --- | --- | --- |
| SC-01 | A Windows computer recognizes the device as a USB keyboard. | Connect and verify HID keyboard operation. |
| SC-02 | Every physical key correctly executes its assigned individual key or combination once per press, and disabled keys generate no input. | Exercise each assignment type, including held presses and modifier release. |
| SC-03 | Users can create, delete, rename and edit profiles and explicitly apply the two selected configurations without reflashing. | Demonstrate the profile workflow in the companion software. |
| SC-04 | Both applied profiles survive power loss and reconnection. | Disconnect and reconnect the device and verify both stored mappings. |
| SC-05 | The correct profile activates at each physical endpoint, with the previous profile retained throughout intermediate motion. | Transform in both directions and verify outputs before, during and after each transition. |
| SC-06 | Both physical configurations are stable and ergonomically practical, and the device stays stationary during normal use. | Evaluate key access, mouse clearance, desk stability and mechanical stability. |
| SC-07 | Repeated transformations preserve electrical connectivity and operation. | Perform repeated transformation and input tests. |
| SC-08 | The final enclosure protects internal components and presents a professional appearance. | Inspect the completed assembly, component alignment, finish and USB connection. |
| SC-09 | The device works using its stored configurations without the companion application running or installed. | Test standalone operation, including on another compatible Windows computer. |
| SC-10 | A custom PCB is designed, fabricated, assembled and validated. | Review fabrication files and test the assembled electronics. |
| SC-11 | A custom mechanical enclosure is designed, fabricated and integrated with the electronics. | Inspect and test the final mechanical assembly. |
| SC-12 | The device satisfies its intended gaming and productivity use cases and is practical to transport. | Demonstrate both workflows and evaluate portability. |
| SC-13 | The project is documented sufficiently for relatively straightforward reproduction. | Review the completeness of the design files, source code, bill of materials, instructions and test results. |

Quantitative latency, reliability, mechanical endurance and dimensional tolerances will be established during research and validation planning. No arbitrary numerical thresholds are imposed at this stage. Simultaneous physical inputs and configuration readback will be evaluated separately before deciding whether to elevate them to core requirements.

### 8.1 Reproducibility Deliverables

The completed repository should contain:

- Bill of materials and component information.
- Electrical schematics, PCB design source and fabrication files.
- Mechanical CAD source and printable fabrication files.
- Firmware and companion software source code.
- Build, installation, configuration and assembly instructions.
- Relevant tests, results and engineering session logs.
- Final photographs or demonstrations of the completed device.

## 9. Planned Development Stages

The detailed development roadmap will be maintained separately in `docs/roadmap.md` once established. The brief defines the overall scope; the roadmap will be an evolving plan with dependencies, learning objectives, tasks, deliverables and milestone completion criteria.

The preliminary development stages are:

1. Project planning and technical research.
2. Basic hardware and USB HID proof of concept using a single physical input.
3. Host-to-device communication and runtime key reassignment.
4. Firmware development, including multiple keys, persistent storage and physical-state profile selection.
5. Companion software development, beginning with configuration logic and progressing to the user interface.
6. Mechanical and ergonomic prototyping, including endpoint sensing.
7. Custom PCB and mechanical design, with electrical and mechanical compatibility checks.
8. Fabrication, assembly and subsystem integration.
9. Validation and refinement against the core requirements.
10. Documentation and project closeout.

These stages are not strictly sequential. Mechanical experimentation and electrical development may proceed in parallel where appropriate. The detailed roadmap will define dependencies before implementation.

## 10. Stretch Goals

| ID | Stretch goal | Description |
| --- | --- | --- |
| SG-01 | Automated electronic testing | Simulate key presses through an appropriate electrical interface and independently verify USB keyboard output. |
| SG-02 | Automated mechanical testing | Develop a fixture for repeated key actuation and physical transformation. |
| SG-03 | Reusable testing infrastructure | Explore using the Raspberry Pi and AD3 as part of a reusable embedded systems validation platform. |
| SG-04 | Configurable lighting | Explore LED or RGB lighting controlled through the companion application. |
| SG-05 | Advanced macros | Explore timed keystroke sequences beyond the initial simultaneous-combination model. |

Stretch goals are optional and must not become dependencies for completion of the core device. Core functional and mechanical validation remains required even if no automated infrastructure is developed.

## 11. Current Status and Open Engineering Decisions

The project is in the planning and research phase. The initial repository structure is established, and the project purpose, core scope, functional and physical requirements, system responsibilities and success criteria have been defined. Implementation has not yet been validated.

| Area | Decisions to be investigated |
| --- | --- |
| Ergonomics | Dimensions, number and placement of keys, spacing, switch and keycap selection. |
| Electrical hardware | Switch interfaces, sensing method, PCB topology, inter-arm electrical connections and USB connection implementation. |
| Mechanical design | Hinge, locking or detent mechanism, endpoint tolerances, enclosure material, mounting and surface stability. |
| Firmware | Debouncing, overlapping physical inputs, startup between endpoints, persistent storage implementation and USB report handling. |
| Communication | Configuration transfer protocol, data validation and whether device configuration readback is necessary. |
| Companion software | Languages, frameworks, profile storage format and detailed user interface. |
| Validation | Measurable latency, reliability, mechanical endurance and dimensional acceptance targets. |

The next planning deliverable is a detailed development roadmap. Subsequent research and experimental results will guide implementation decisions and any justified changes to this brief.
