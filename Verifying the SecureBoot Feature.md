By this time, the target board is bound with the crypto-device and it is loaded with the Bootloader and user application.

Once the target board is turned on with the crypto-device, it will validate the user application and start executing it.

While the user application is executing, all the features of *FREERTOS_OLED1_XPRO_EXAMPLE* ASF project are available to evaluate.

## Summary of FREERTOS_OLED1_XPRO_EXAMPLE
The *FREERTOS_OLED1_XPRO_EXAMPLE* user application is meant to demonstrate the basic usage of the FreeRTOS real-time operating system on the SAMD devices. It demonstrates the usage of tasks, queues and mutexes (semaphores).

The application is designed to run on a SAMD Xplained Pro Evaluation Board, with an OLED1 Xplained Pro Wing Board connected to EXT port.

After start-up, the application displays a pseudo-random graphic, which is continuously updated on the OLED, along with a menu bar at the bottom. The menu bar shows the selection of the user’s screens. By pressing the corresponding buttons on the OLED1 Xplained Pro Wing Board, the user can select between:
 - Button1 — Graph: pseudo-random graphic.
 - Button2 — Term: a text received from a terminal; for instance, the EDBG Virtual COM Port.

To add text in the terminal window, the user must connect a USB cable between the EDBG port of the SAMD MCU and a PC. The USB port of the PC will act as an EDBG Virtual COM Port. The terminal emulator software must be set for 9600 baud, 8 bits, 1 stop bit, no parity settings. The example application will echo back the received characters.

Further, the LEDs on the OLED1 Xplained Pro Wing Board are lit up for the duration of the various task loops, simply to give a visual representation of the task switching:
 - LED1 represents the updating of the graphic and the handling of incoming terminal characters.
 - LED2 represents the printing of text to the terminal window.
 - LED3 represents the checking process of the user selection, handling display buffer and menu drawing.

**Note:** Several LEDs can be lit up at the same time if one task is waiting for another task to release a resource. In this user application, the resources are the mutexes for the display and terminal text buffer.
