CS61C is NOT about C Programming
- It is about the hardware-software interface
	- What does the programmer need to know to achieve the highest possible performance
- Languages like C are closer to the underlying handware, unlike languages like Snap!, Python, Java
	- We can talk about handware features in higher-level terms
	- Allows programmer to explicitly harness underlying handware parallelism for high performance

6 Great Ideas in Computer Architecture
1. Abstraction (Layers of Representation/Interpretation)
2. Moore's Law
3. Principle of Locality/Memory Hierarchy
4. Parallelism
5. Performance Measurement & Improvement
6. Dependability via Redundancy

**Abstraction:**
```mermaid
graph TD
    A["High Level Language Program (e.g., C)"] -- "Compiler" 
    --> B["Assembly Language Program (e.g., RISC-V)"]
    B -- "Assembler"
    --> C["Machine Language Program (RISC-V)"]
    --> D["Hardware Architecture Description (e.g., block dagrams)"]
    D -- "Architecture Implementation"
    --> E["Logic Circuit Description (Circuit Schematic Diagrams) "]

```

**Moore's Law:**
Reduced cost is one of the big attractions of intergrated electronics, and the cost advantage continues to increase as the technology evolves toward the production of larger and larger circuit functions on a single semiconductor substrate

**Principle of Locality/Memory Hierarchy**

**Parallelism**

**Performance Measurement & Improvement**
- Matching application to underlying handware to exploit:
	- Locality
	- Parallelism
	- Special handware features, like specialized instructios (e.g., matrix manipulation)
- Latency/Throughput
	- How long to set the problem up and complete it (or how many tasks can be completed in given time)
	- How much faster does it execute once it gets going
	- Latency is all about time to finish

**Dependability via Redundancy**
- Redundancy so that a failing piece doesn't make the whole system fail
- Applies to everything from datacenters to storage to memory to instructors
	- Redundant datacenters so that can lose 1 datacenter but Internet service stays online
	- Redundant disks so that can lose 1 disk but not lose data (Redundant Arrays of Independent Disks/RAID) 
	- Redundant memory bits of so that can lose 1 bit but no data (Error Correcting Code/ECC Memory)

Changing constraints
- Power limitations
- Moore's Law ending

Era of domain-specific computing
- Each domain requires heterogeneous systems: Multiple processor cores, GPUs, accelerators, interfaces, memory

Old conventional wisdom
- Moore’s Law + Dennard Scaling = faster, cheaper, lower-power general-purpose computers each year
- In glory days, 1%/week performance improvement!
- Dumb to compete by designing parallel or specialized computers
- By time you’ve finished design, next generation of general-purpose will beat you