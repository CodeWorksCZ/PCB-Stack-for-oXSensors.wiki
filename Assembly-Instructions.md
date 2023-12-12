**As these boards are connected by long pin headers, which makes it more challenging to replace components, it is recommended to follow these steps for a successful build.**

1. Solder all components onto the **bottom** PCB with particular attention to the proper installation of the ADS1115 and selectin
2. Attach long pin headers (>15mm) to the bottom board.
3. Position the previously [[configured|oXs Configuration]] over the pins, make connection and verify that the oXs recognizes the ADS1115 through the terminal.
4. Solder all components onto the **top** PCB. 
5. Special attention should be paid to the combination of the voltage divider resistors R11 and R12, which measure the voltage on the Li-Po battery. The output voltage should not exceed 3.3V. 
6. Position the **top** PCB over the pin header and verify, that BPM280 is being recognized.
7. Solder RP2040 to the header pins



