The example application is provided to help demonstrate the SecureBoot feature by using the ATECC608A device. When this application is executed, it authenticates the user application using the code digest and/or the signature available on the crypto-device. It can also be used to upgrade the current user application.

## Design Considerations
The following are design considerations for this implementation:

-	Reserve 32 Kbytes (0x00000000 to 0x00008000) of Flash memory for the SAM-BA Monitor application. This is required in order to have ASF-based applications and  drivers, which enables smooth integration to other family devices. It also includes full CryptoAuthLib, which enables all the features available in the library for further evaluation.

-	The Bootloader application is protected using **BOOTPROT** and the **SECURITY Bit** within the SAMD21 device, which restricts the Flash read and write access from external interference; the Bootloader area is also write protected.

-	Only the UART interface is enabled to interact with SAM-BA GUI on the host. The USB-CDC interface is disabled by default.

-	The SAM-BA Monitor application is not factory programmed. To use this application, it is required to follow the procedures provided in [[Using SAM-BA Monitor Application]]

Following image shows how the memory is split for the example application.

<img src="Images/MemoryMap.jpg" height="500">

## Secure Bootloader Flow
Following image provides a high level flow chart  for  the SecureBoot feature implementation with the SAM-BA Monitor.

<img src="Images/Secure Bootloader Flow.jpg" height="700">

## Configurations
The example application can be customized by adjusting the macros described here,
 - CRYPTO_DEVICE_ENABLE_SECURE_BOOT
    - This macro provides an option to enable or disable the SecureBoot feature.
 - CRYPTO_DEVICE_LOAD_CONFIG_ENABLED
    - This macro provides an option to enable or disable the crypto-device configuration. This requires an unlocked crypto-device attached to the Target board. When enabled this condition, the Target board loads predefined configuration data and public key to the crypto-device. Then, it locks both configuration and data zones of the crypto-device.
 - USER_APPLICATION_START_PAGE
    - This macro provides an option to adjust the user application start address. Changing this address requires modifications to the user application; the SAM-BA applets needs to be updated to reflect the new address.

 - IO_PROTECTION_PAGE_ADDRESS
    - This macro provides an option to adjust the IO protection key on the Target board.

