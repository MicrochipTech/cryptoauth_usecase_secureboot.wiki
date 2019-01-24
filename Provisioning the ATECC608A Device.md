The provisioning of the ATECC608A device is very important and necessary to secure the user application. The device can be provisioned using 
1. Python script
2. Enabling code in Bootloader (Not Recommended)

## Provision using Script
The CryptoDevice can be provisioned using the *PythonScripts/sboot_provisioning.py* provided in this package.Following are the Steps to provision the device
1. Connect CryptoAuth-XSTK
2. Attach Crypto device to above hardware
3. Run *PythonScripts/sboot_provisioning.py* as follows
    - *python sboot_provisioning.py -kkey.pem -mFullDig*

**Note:** 
1. Python3.x should be used to run these scripts
2. To install required modules, run *pip install -r requirements.txt* from *PythonScripts* folder
3. Run *python sboot_provisioning.py -h* for script and arguments description

## Provision Through Bootloader
As part of this example, there is an option to provision the device by using the Bootloader. The Bootloader is provided with a macro  (*CRYPTO_DEVICE_LOAD_CONFIG_ENABLED*), which enables this feature. By default, this macro is disabled. When enabled, a fixed Public Key and other configurations are loaded to the crypto-device.

1.	Turn off the target board and plug-in the CryptoAuth-XPRO socket kit board to the SAMD21 Xplained Pro Evaluation Board.
    - The ATECC608A device in the CryptoAuth-XPRO socket should be in an unlocked state.
2.	Turn on the target board.
3.	When the above macro is enabled, the target board initiates the provisioning process once it identifies an unlocked crypto-device.
    - If the crypto-device is locked, then the SAMD21 device skips the provisioning process.
4.	By this point, the ATECC608A should be configured and ready to use.

**Note:**	When a different key or different configuration setting is intended to be used, Microchip Technology Inc. offers provisioning services in order to make sure that the devices are configured with the right data through a standardized and secured provisioning process.
