Design Details

The AMBA APB Based FIFO Controller IP consists of four major functional blocks.

1. AMBA APB Slave Interface

* Handles communication between the APB master and FIFO controller.
* Uses signals such as PADDR, PWRITE, PWDATA, PSEL and PENABLE.
* Uses an FSM to manage APB transaction phases.
* Transfers data and control signals between the bus and FIFO logic.

2. FIFO Controller Logic

* Controls FIFO read and write operations.
* Maintains read and write pointers.
* Checks FIFO status before performing operations.
* Prevents writing when the FIFO is full and reading when it is empty.

3. FIFO Memory

* Stores data temporarily in First-In First-Out order.
* FIFO depth: 16 entries.
* Data width: 32 bits.
* Total storage capacity: 512 bits.

4. Status Register

* Monitors FIFO status conditions.
* Indicates whether the FIFO is full or empty.
* Additional indicators such as almost-full and almost-empty may be implemented depending on design requirements.

Working Principle

The APB interface receives read and write requests from the master. The FIFO controller processes these requests, manages memory access and updates the pointers and status information. Data is retrieved in the same order in which it was stored.

Verification

The design was simulated using Xilinx Vivado Design Suite. Simulation waveforms were analysed to verify read and write transactions, pointer updates, reset operation and FIFO full/empty conditions.
