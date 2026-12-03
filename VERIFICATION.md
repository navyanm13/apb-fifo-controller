Verification

Overview

The AMBA APB Based FIFO Controller IP was functionally verified using simulation in Xilinx Vivado Design Suite.

Verification Objectives

* Verify APB read and write transactions.
* Check FIFO data ordering.
* Verify read and write pointer updates.
* Check reset functionality.
* Verify FIFO full and empty conditions.

Verification Scenarios

1. Reset Operation

Verify that the design enters its initial state when reset is applied.

2. APB Write Transaction

Check whether data can be transferred from the APB master to the FIFO through the APB interface.

3. APB Read Transaction

Check whether stored data can be retrieved through the APB interface.

4. FIFO Data Ordering

Verify that data is read in the same order in which it was written.

5. FIFO Full Condition

Check that further write operations are prevented when the FIFO becomes full.

6. FIFO Empty Condition

Check that read operations are prevented when the FIFO is empty.

Simulation Analysis

Simulation waveforms were examined to observe signal transitions, data transfers, pointer updates and FIFO status conditions.

Conclusion

The simulation-based verification helped evaluate the functional behaviour of the FIFO controller under the specified operating conditions.
