An example user application is provided in the package. This program is an ASF example, customized for the SAM-BA Monitor Bootloader. The following are customizations done on the original ASF program:

1.	Relocate the user application’s start address to post Bootloader (for instance, starting at 32K address)
    - This example project is configured to use only 24K of user application space.
2. Create an application footer structure. The Bootloader validates the start address and the size parameters in order to match the Bootloader expectations.
3. Relocate the application footer to the last page of the image. This can be achieved through the linker script. Please refer to the *samd21j18a_flash.ld* file, provided with the example user application.
4.	Compile  the  project  to  generate  the  file: *FREERTOS_OLED1_XPRO_EXAMPLE1.bin*
5.	Protect the generated bin file by appending the signature. The example application package contains the necessary Python scripts and *key.pem* files, needed to generate signatures by using Private Key from the *key.pem* file. Follow the next steps to append the signature to the bin file:
    1. Call *PythonScripts/sboot_sign_firmware.py* with the key file and the user application.
        - *python sboot_sign_firmware.py -kkey.pem FREERTOS_OLED1_XPRO_EXAMPLE1.bin*
        - When no key file is passed to the script, it will generate a new key pair. This new key pair will be available in the *generated_key.pem* file.
    **Note:** When a new key pair is used by the user, the associated Public Key should be loaded to the crypto device using either the provision service or the target board.
    2. *FREERTOS_OLED1_XPRO_EXAMPLE1.bin* will now contain the signature appended at the last location of the file.
6. Download the signature appended *FREERTOS_OLED1_XPRO_EXAMPLE1.bin* by using the SAM-BA GUI as mentioned in Section [[Using SAM-BA Monitor application]]
    
