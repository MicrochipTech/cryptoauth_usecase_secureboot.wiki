The example application is downloadable to the SAMD21 MCU with the Atmel Studio software. It has a different bootloader size and user application start address compared to the original application from the ASF. In order to be able to use the SAM-BA GUI with this version of SAM-BA Monitor, it is required to use the files provided in the package.

## SAM-BA GUI Setup
In order to be able to use SAM-BA GUI with the SAM-BA Monitor application, it is required to:

1.	Merge the files from the installation directory of SAM-BA *[installation_direc-tory]\applets with the files in Package\SAMBA_Files\applets*

2.	Merge the files from the installation directory of SAM-BA *[installation_direc-tory]\tcl_lib with the files in Package\SAMBA_Files\tcl_lib*

## Activating the SAM-BA Monitor
SAM-BA Monitor (Bootloader) activation can be requested in one of the following ways:
1.	External condition: in order to activate this condition, the user needs to pull the Bootloader entry pin low, while releasing the device from the Reset condition. A common usage is to use a push button (SW0), which can be applied as a SAM-BA Monitor trigger. The push button must be held while powering up or resetting the device.
2. Internal condition: this condition can be requested in the case of erased devices or when the application Reset vector (at the application’s start address add 4) is blank (0xFFFFFFFF).
