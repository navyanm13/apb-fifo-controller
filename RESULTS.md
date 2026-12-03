
# Simulation Results

## Overall Controller Behaviour

The AMBA APB-based FIFO Controller IP was verified through simulation and waveform analysis.

## Observed Behaviour

- FIFO reset initializes the FIFO count to zero.
- Write operations store data into FIFO memory.
- The write address advances during write operations.
- FIFO count increases as data is written, reaching a maximum depth of 16 entries.
- The full flag becomes HIGH when FIFO capacity is reached.
- Read operations retrieve stored data from FIFO memory.
- The read address advances and FIFO count decreases during read operations.
- The empty flag becomes HIGH when all stored data has been read.
- APB signals demonstrate communication between the APB interface and FIFO controller.

## Conclusion

The overall simulation waveform demonstrates the integrated operation of APB communication, FIFO data storage and retrieval, address updates, FIFO count management, and status flag generation.
