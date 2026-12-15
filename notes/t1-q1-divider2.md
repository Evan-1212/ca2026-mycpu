## Parameter

UART_DIVIDER = 120 (chosen by myself)

## Prediction

I predict that both `cycles` and `instret` will be approximately 273697, with 0 hardware stall cycles.

## Derivation

Since the TX FIFO has 8 entries and the transmitter holds one additional byte, I assume that the transmitter is sending the 224th byte when the program writes the last of the 232 bytes.

From the first measurement, the first byte is written at cycle 54, so I assume that the transmitter starts sending at approximately cycle 55. The program takes 113 cycles to finish after the last write.

When the divider is 62, each frame takes 620 cycles. The retire log shows three long intervals between writes to `TXDATA`: 2508, 5409, and 16729 cycles. Using `max(0, interval - 9 × 620)`, I estimate that the total idle time of the transmitter is 11149 cycles.

The estimated total number of cycles is 55 + 223 × 620 + 11149 + 113 = 149577, which differs from the measured result by only 231 cycles (0.154%).

When the divider is 120, each frame takes 1200 cycles. Using the same method, the estimated idle time decreases to 5929 cycles. Therefore, the predicted total number of cycles is 55 + 223 × 1200 + 5929 + 113 = 273697.

Since `uart_putc()` still checks `UART_STATUS_TX_READY` before writing to `TXDATA`, I expect the UART to cause no hardware stalls and `cycles` and `instret` to remain equal.

## Assumptions

I assume that the computation time between writes to TXDATA remains approximately the same and that the TX FIFO is full at the beginning of each long computation interval. I do not include the 231-cycle difference in my prediction because it may change with the divider.