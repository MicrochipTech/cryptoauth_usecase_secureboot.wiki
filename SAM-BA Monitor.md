The SAM-BA Monitor provides an easy way to program the on-chip Flash memory. It supports both USB and UART communications, and it will continuously look for a start condition on the UART and/or USB interfaces.

The start condition on the USB interface is enumeration completion. When the start condition is detected, the SAM-BA Monitor enters an infinite loop and is ready for SAM-BA commands.

Start condition on the UART interface is indicated with the '#' (pound sign) character. When the SAM-BA Monitor receives this character, it awaits the SAM-BA commands.
