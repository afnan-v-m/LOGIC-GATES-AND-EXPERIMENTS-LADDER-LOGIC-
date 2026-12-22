# PLC Ladder Logic Fundamentals & Combinational Logic

Hands-on PLC programming exercises using OpenPLC Editor, covering Ladder Logic fundamentals, NO/NC contacts, Boolean logic gates, conditional output control, multi-input combinational logic, simulation, and debugging. Focused on building practical skills in Industrial Automation and Control Systems.



## Objective

The PLC Ladder Logic Fundamentals project aimed to develop a practical understanding of Programmable Logic Controller (PLC) programming using Ladder Diagram (LD). The goal was to implement basic contact and coil operations, Boolean logic gates, conditional output control, and multi-input combinational logic. This hands-on experience strengthened logical problem-solving skills and reinforced the fundamental programming concepts required for industrial automation and control systems.

### Skills Learned

- Understanding of Normally Open (NO) and Normally Closed (NC) contacts.
- Knowledge of PLC input and output variables and BOOL data types.
- Implementation of AND, OR, NOT, NAND, NOR, XOR, and XNOR logic gates.
- Ability to design series and parallel ladder logic circuits.
- Understanding of conditional output control and override logic.
- Development of multi-input combinational logic programs.
- Practical experience in PLC simulation, debugging, and variable monitoring.
- Strengthened logical thinking and problem-solving skills in industrial automation.

### Tools Used

- **OpenPLC Editor** for developing PLC ladder logic programs.
- **OpenPLC Simulator** for executing and testing ladder logic without physical PLC hardware.
- **OpenPLC Debugger** for monitoring input and output variables and logical power flow.
- **Ladder Diagram (LD)** as the PLC programming language.

## Steps

Below are the key steps taken during the PLC programming and simulation process:

### 1. Normally Open and Normally Closed Contacts

In this initial phase, basic ladder logic circuits were developed using Normally Open (NO) and Normally Closed (NC) contacts to control multiple output coils. The relationship between input states, contact conditions, and output coil activation was observed using the OpenPLC Debugger.

*Ref 1: NO and NC Contact Operations*\
This screenshot shows the implementation of Normally Open and Normally Closed contacts controlling multiple parallel output coils.

 ([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20120559.png))

### 2. Implementation of Boolean Logic Gates

During this phase, fundamental Boolean logic gates were implemented using different series and parallel combinations of Normally Open and Normally Closed contacts. Input and output states were monitored to understand the operating principles of each logic gate.

*Ref 2: NOT, OR and NOR Logic Gates*\
This screenshot shows the implementation of NOT, OR, and NOR gates using ladder logic programming.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20135009.png))

*Ref 3: AND and NAND Logic Gates*\
This screenshot demonstrates the implementation of AND and NAND gates using series and parallel contact arrangements.

 ([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20171616.png))

*Ref 4: XOR and XNOR Logic Gates*\
This screenshot shows the implementation of XOR and XNOR gates using combinations of Normally Open and Normally Closed contacts.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20170141.png))

### 3. Experiment 1 - Multiple Output Control with Override Logic

In this experiment, a ladder logic program was developed using three input contacts and three output coils. The first input enables all three outputs when the remaining inputs are inactive. The second input disables the middle output while the first input remains active. The third input acts as an override condition, switching off all three outputs.

*Ref 5: Experiment 1 - Problem Statement*\
This image describes the required input and output conditions for the multiple output control experiment.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20140654.png))

*Ref 6: Experiment 1 - Ladder Logic Implementation*\
This screenshot shows the developed ladder logic program using series and parallel branches to achieve conditional output control and override functionality.

 ([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20141110.png))

### 4. Experiment 2 - Conditional Output Switching

In this experiment, a PLC program was developed to control three output coils based on different combinations of three input contacts. The program was designed to activate the first and second outputs when the first two inputs are TRUE and the third input is FALSE. When all three inputs become TRUE, the second output switches OFF while the first and third outputs remain ON.

*Ref 7: Experiment 2 - Problem Statement*\
This image illustrates the required input combinations and corresponding output switching conditions.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20143833.png))

*Ref 8: Experiment 2 - Ladder Logic Implementation*\
This screenshot demonstrates the implementation and simulation of conditional output switching using Normally Open and Normally Closed contacts.

 ([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20144607.png))

### 5. Experiment 3 - Multi-Input Combinational Logic

In this experiment, a ladder logic program was developed using four input contacts and three output coils. The objective was to activate specific outputs based on the number of active inputs.

- When exactly one input is TRUE, the first output is activated.
- When exactly two inputs are TRUE, the second output is activated.
- When all four inputs are TRUE, the third output is activated.

Multiple series and parallel contact combinations were implemented to achieve the required output conditions.

*Ref 9: Experiment 3 - Problem Statement*\
This image describes the required output conditions based on different combinations of four input contacts.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20163848.png))

*Ref 10: Experiment 3 - Single Input Detection*\
This screenshot shows the ladder logic implementation using four parallel branches to detect exactly one active input.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20163859.png))

*Ref 11: Experiment 3 - Multiple Input Detection*\
This screenshot shows the implementation of six parallel branches for detecting exactly two active inputs and four series contacts for detecting all four active inputs.

([image](https://github.com/afnan-v-m/LOGIC-GATES-AND-EXPERIMENTS-LADDER-LOGIC-/blob/main/Screenshot%202026-12-22%20163928.png))

## Outcome

This project provided practical experience in PLC ladder logic programming, Boolean logic implementation, conditional output control, and multi-input combinational logic. The exercises strengthened my understanding of PLC programming fundamentals, simulation, debugging, and logical problem-solving.

The knowledge gained through this project establishes a foundation for further learning in industrial automation, including latching circuits, interlocking, timers, counters, motor control, and sequential control systems.
