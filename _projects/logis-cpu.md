---
title: 'Digital Circuit Design: 16-bit CPU'
date: 2026-05-01
subtitle: Computer Architecture
image: '/images/cpu.jpeg'
---

This project includes a demonstration video below. The [Demonstration Overview](#overview) section breaks down the video and covers all the details needed to follow along with the demonstration.

<a id="top"></a>
This was one of my most memorable projects from my final semester as a Computer Science major. I enjoyed it so much that I would often spend hours in Logisim, learning about its various components while experimenting with different approaches to designing digital circuits and programming in *LC-3* assembly.

Since this was a course project, I can't share the complete designs of every individual component in my CPU except for what I share in the demonstration video, as doing so could make it easier for other students to copy the work. However, I'm happy to share the full project with any prospective employer upon request.

## Description
I use the Logisim-Evolution application to build a 16-bit CPU from scratch using digital logic and circuitry. The CPU is designed to execute LC-3 assembly instructions but uses a Harvard architecture, with separate instruction and data memory. It consists of the following components and subcircuits:

**Registers:** A total of eight 16-bit registers, labeled R0-R7 (zero-indexed), are used for processing data. I use Logisim's built-in *Register* component for each register. All eight registers are placed within a single subcircuit that manages their inputs, outputs, and reset signals. A *Decoder* component controls which register to write to, while two separate *Multiplexer* components control which registers to read from. This subcircuit provides two read outputs, each driven by its own multiplexer, allowing the CPU to read from two registers simultaneously.

**Instruction Memory:** Stores the machine code instructions that the CPU reads and executes. I use Logisim's built-in memory component, which allows me to manually load instructions into any selected memory address for running simulations.

**Data Memory:** Stores the data that the CPU reads from and writes to during execution. Similar to instruction memory, I use Logisim's built-in memory component, which allows me to manually load data into any selected memory address for running simulations.

**Arithmetic Logic Unit (ALU):** Performs arithmetic and logical operations. This is contained in its own subcircuit, where I use an *Adder* component for addition and subtraction (using two's complement), along with logic gates to implement bitwise operations and a buffer component to allow an input to pass through unchanged. A *Multiplexer* controls which output signal is passed through.

**Program Counter (PC):** Holds the memory address of the next instruction to be executed. This is contained in its own subcircuit, which includes a register to hold the instruction address, an *Adder* to increment it, and a *Multiplexer* that controls whether the incremented counter value or an alternative address is passed through. The alternative address can be provided by a branch or jump instruction. For this architecture, register *R7* is reserved to store return addresses when executing subroutine calls, allowing the CPU to return to the appropriate instruction after the subroutine finishes.

**Conditional Branching (NZP):** Allows the CPU to jump to a different instruction address when a specific condition is met. This subcircuit checks the condition codes to determine whether the result of the previous operation was negative (N), zero (Z), or positive (P). When a branch (BR) instruction is decoded, the CPU proceeds to the branched instruction address if the condition specified by the instruction is satisfied.

**Control Unit (CU):** Decodes instructions and coordinates the operation of the CPU by sending control signals to the appropriate components to process data. This is a considerably larger subcircuit than the others and would be difficult to explain in detail without being able to show an image of the design (as explained [above](#top)). Instead, I'll list the components I used: a demultiplexer, multiplexers, decoders, priority encoders, flip-flops, a comparator, and logic gates.

<a id="overview"></a>
**Pipeline Buffer:** Separates two pipeline stages, allowing one instruction to progress through its processing stage while the next instruction is fetched from memory in a separate stage. This allows both stages to operate simultaneously without their signals interfering with one another. This subcircuit includes its own register and controls whether the next instruction needs to be stalled when additional time is required, such as when executing jump instructions.

## Demonstration Overview
This overview describes how the circuit has been configured to showcase CPU simulation runs, with the goal of making it as easy as possible for viewers to follow along. First, I will explain how the results of each instruction will be presented, followed by the data preloaded into data memory. Finally, I will outline the exact execution order of each instruction shown in the video demonstration and explain each expected result.

#### Value Indicators
The following image shows where the main focus of the video demonstration will be:

![displays](/images/demo_section.png)

I wired multiple hex digit displays to indicate the current value of the PC, the current machine code instruction, and the current value of each 16-bit register (R0-R7), all displayed in hexadecimal. For the condition branch on the right, each condition (N, Z, and P) is connected to its own red LED, which illuminates when a high signal is present. A second red LED for each condition indicates whether or not that particular condition has been satisfied. In other words, when both LEDs associated with a particular condition are illuminated, the condition is satisfied (true).

#### Preloaded Data
This preloaded data are labels that would be declared in LC-3 assembly's `.FILL` lines (e.g. `Param1 .FILL x0100`). The following data is preloaded into the CPU's data memory:

<div class=dataTable>
    <table style="text-align: center;">
        <colgroup>
            <col style="width: 35%;">
            <col style="width: 35%;">
            <col style="width: 30%;">
        </colgroup>
        <tr>
            <th style="text-align: center;">Memory Address</th>
            <th style="text-align: center;">Data Value</th>
            <th style="text-align: center;">Name</th>
        </tr>
        <tr>
            <td>x3020</td>
            <td>x3020</td>
            <td>DataPtr</td>
        </tr>
        <tr>
            <td>x3021</td>
            <td>x301f</td>
            <td>StackPtr</td>
        </tr>
        <tr>
            <td>x3022</td>
            <td>x0100</td>
            <td>Param1</td>
        </tr>
        <tr>
            <td>x3023</td>
            <td>x0200</td>
            <td>Param2</td>
        </tr>
        <tr>
            <td>x3024</td>
            <td>xffff</td>
            <td>Param3</td>
        </tr>
    </table>
</div>

#### Machine Instructions
The PC begins with a value of x3000, which is the address of the first instruction to be executed. Register **R4** is reserved for the *Data Pointer*, **R6** for the *Stack Pointer*, and **R7** for the return address during subroutine calls.

The following table lists the details of each instruction in the order in which they are executed in the demonstration video.

<div class=imemTable>
    <table style="text-align: center;">
        <colgroup>
            <col style="width: 10%;">
            <col style="width: 18%;">
            <col style="width: 20%;">
            <col style="width: 52%;">
        </colgroup>
        <tr>
            <th style="text-align: center;">Memory Address</th>
            <th style="text-align: center;">Instruction/Machine Code</th>
            <th style="text-align: center;">LC-3 Code</th>
            <th style="text-align: center;">Instruction Result</th>
        </tr>
        <tr>
            <td>x3000</td>
            <td>2C01</td>
            <td>LD R6, StackPtr</td>
            <td>Loads the value stored at the StackPtr data memory address x3021 (value x301F) into R6.</td>
        </tr>
        <tr>
            <td>x3001</td>
            <td>2800</td>
            <td>LD R4, DataPtr</td>
            <td>Loads the value stored at the DataPtr data memory address x3020 (value x3020) into R4.</td>
        </tr>
        <tr>
            <td>x3002</td>
            <td>54A0</td>
            <td>AND R2, R2, #0</td>
            <td>Performs bitwise AND between R2 and 0, then stores result (x0000) back into R2. Causes NZP's Z to be set.</td>
        </tr>
        <tr>
            <td>x3003</td>
            <td>5260</td>
            <td>AND R1, R1, #0</td>
            <td>Performs bitwise AND between R1 and 0, then stores result (x0000) back into R1. Causes NZP's Z to be set.</td>
        </tr>
        <tr>
            <td>x3004</td>
            <td>126F</td>
            <td>ADD R1, R1, #15</td>
            <td>Adds 15 to the current value in R1 and stores the result (x000F) back into R1. Causes NZP's P to be set.</td>
        </tr>
        <tr>
            <td>x3005</td>
            <td>14A8</td>
            <td>ADD R2, R2, #8</td>
            <td>Adds 8 to the current value in R2 and stores the result (x0008) back into R2. Causes NZP's P to be set.</td>
        </tr>
        <tr>
            <td>x3006</td>
            <td>1042</td>
            <td>ADD R0, R1, R2</td>
            <td>Adds the values in R1 (15) and R2(8), then stores the result(x0017) into R0. Causes NZP's P to be set.</td>
        </tr>
        <tr>
            <td>x3007</td>
            <td>963F</td>
            <td>NOT R3, R0</td>
            <td>Performs a bitwise NOT on the value in R0 and stores the result (xFFE8) into R3. Causes NZP's N to be set.</td>
        </tr>
        <tr>
            <td>x3008</td>
            <td>2002</td>
            <td>LD R0, Param1</td>
            <td>Loads the value stored at the Param1 data memory address x3022 (value x0100) into R0. Causes NZP's P to be set.</td>
        </tr>
        <tr>
            <td>x3009</td>
            <td>102A</td>
            <td>ADD R0, R0, #10</td>
            <td>Adds 10 to the current value in R0 and stores the result (x010A) back into R0. Causes NZP's P to be set.</td>
        </tr>
        <tr>
            <td>x300A</td>
            <td>3003</td>
            <td>ST R0, Param2</td>
            <td>Stores the value in R0 into the Param2 data memory address, replacing its initial value (x0200) with x010A.</td>
        </tr>
        <tr>
            <td>x300B</td>
            <td>2C01</td>
            <td>LD R6, StackPtr</td>
            <td>Loads the value stored at the StackPtr data memory address x3021 (value x301F) into R6.</td>
        </tr>
        <tr>
            <td>x300C</td>
            <td>71BD</td>
            <td>STR R0, R6, -3</td>
            <td>Stores the value in R0 (x010A) at the memory address three locations below the address in R6 (x301F), resulting in the address x301C.</td>
        </tr>
        <tr>
            <td>x300D</td>
            <td>903F</td>
            <td>NOT R0, R0</td>
            <td>Performs a bitwise NOT on the value in R0 and stores the result (xFEF5) back into R0. Causes NZP's N to be set.</td>
        </tr>
        <tr>
            <td>x300E</td>
            <td>0E01</td>
            <td>BRnzp Skipped</td>
            <td>Unconditionally branches to address x3010, labeled as Skipped, bypassing the next instruction at address x300F.</td>
        </tr>
        <tr>
            <td>x300F</td>
            <td>5020</td>
            <td>AND R0, R0, #0</td>
            <td>If this ends up executing, performs bitwise AND between R0 and 0, then stores result (x0000) back into R0. Causes NZP's N to be set.</td>
        </tr>
        <tr>
            <td>x3010</td>
            <td>4801</td>
            <td>JSR Test</td>
            <td>Stores the return address x3011 into R7 and jumps to the subroutine at address x3012.</td>
        </tr>
        <tr>
            <td>x3011</td>
            <td>F025</td>
            <td>TRAP</td>
            <td>Loads the value stored in data memory address x0025 (value x0000) into the PC, indicating the end of the simulation.</td>
        </tr>
        <tr>
            <td>x3012</td>
            <td>3004</td>
            <td>ST R0, Param3</td>
            <td>Stores the value in R0 (xFEF5) into the data memory address labeled Param3 (address x3024).</td>
        </tr>
        <tr>
            <td>x3013</td>
            <td>3203</td>
            <td>ST R1, Param2</td>
            <td>Stores the value in R1 (x000F) into the data memory address labeled Param2 (address x3023).</td>
        </tr>
        <tr>
            <td>x3014</td>
            <td>C1C0</td>
            <td>RET</td>
            <td>Loads the return address stored in R7 into the PC, resuming execution after the subroutine call.</td>
        </tr>
    </table>
</div>

## Video Demonstration
At the beginning of the video, I show the initially loaded data in data memory. Once the simulation has finished, the data memory is displayed again to verify that the expected changes have occurred. Additionally, I configured the simulation's clock frequency so that each full clock cycle takes 3 seconds to complete, allowing sufficient time to pause and examine its progress if needed.

{: .warning}
**NOTE:** When an instruction is displayed as the current instruction, it means that it is currently being executed. In other words, if an instruction modifies a register's value, the updated value will not appear in the register's output until the instruction has finished executing. At that point, the next instruction will be displayed as the current instruction.

<p><iframe src="https://www.youtube.com/embed/W56jpqS1-Fk?si=reN09gch88guGZ4K" loading="lazy" frameborder="0" allowfullscreen></iframe></p>
