This section presents the basic steps to use the SAM-BA application on a PC running Microsoft® Windows®. For more information, please consult the SAM-BA User’s Guide, which becomes available upon installation.

## Connecting to the SAM-BA GUI
In order to use the SAM-BA Monitor with a UART host, connect the target board to the PC through a debug USB port.

When the SAM-BA application is executed on a Windows PC, the following dialogue box becomes available.

<img src="Images/Connecting SAM-BA.jpg" height="200">

Click the Connect button to establish the connection with the device.

## Flash Programming
After successfully connecting the device, the following screen should be displayed.

<img src="Images/SAM-BA Flash Programming.jpg" height="500">

In order to upgrade the existing application, the SAM-BA requires erasing the existing application and downloading the newest one.

The contents of the Flash are loaded using the Flash tab (marked by “1” in below image). While downloading a program to the Flash memory, the start address (marked by “2”) must match the configured value from the SAM- BA Monitor and applet (in the example application, this value is 0x08000. Otherwise, the transfer process will be aborted.

Erase the application by selecting the “erase application area” script from the drop-down menu (3) and clicking Execute (4).

Once this is done, select the file you wish to download to the device’s Flash memory, then change the Address(2) to the 0x08000 value. Click the Send File button in order to download the firmware image to the MCU.

## Scripts
The following are the predefined scripts available with the SAM-BA host,
1. Erase Application Area
    - Erases all the application code (SAM-BA Monitor region will not be erased)
2. Invalidate Application
    - Erases the first page of the application
3. Read Fuses
    - Returns the values of fuse settings. For details, please consult the device Data Sheet.
4. Read Lock Fuses
    - Reads the current lock settings
5. Read Device ID
    - Reads the Device Identification register


