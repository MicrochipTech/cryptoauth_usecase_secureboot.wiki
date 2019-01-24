Converting a standard Bootloader to similar secure Bootloaders can be easily achieved by following the next steps:
1.	Integrate CryptoAuthLib to the existing Bootloader, including *app\secure_boot*.
2.	Integrate the *crypto_device_app.c* and the
.h files to the project
     - Copy and include the *crypto_device_app.c* and the *.h* files in the project
     - Call *crypto_device_verify_app* before jumping to the user application.
     - Jump to user application only when the *ATCA_SUCCESS* message is displayed
3.	Setup the configurations by revisiting the configurable macros
    1. secure_boot.h
        - #define SECURE_BOOT_CONFIGURATION	            SECURE_BOOT_CONFIG_FULL_DIG
        - #define SECURE_BOOT_DIGEST_ENCRYPT_ENABLED	true
        - #define SECURE_BOOT_UPGRADE_SUPPORT	        true
    2. secure_boot_memory.c
        - #define USER_APPLICATION_START_PAGE			(APP_START_ADDRESS / NVMCTRL_PAGE_SIZE)
        - #define IO_PROTECTION_PAGE_ADDRESS			((USER_APPLICATION_START_PAGE - 1) * NVMCTRL_PAGE_SIZE)
        - #define USER_APPLICATION_START_ADDRESS		(USER_APPLICATION_START_PAGE * NVMCTRL_PAGE_SIZE)
        - #define USER_APPLICATION_END_ADDRESS		    (USER_APPLICATION_START_ADDRESS + (24*1024))
        - #define USER_APPLICATION_HEADER_SIZE		    (2 * NVMCTRL_PAGE_SIZE)
        - #define USER_APPLICATION_HEADER_ADDRESS		(USER_APPLICATION_END_ADDRESS - USER_APPLICATION_HEADER_SIZE)

    3. crypto_device_app.h
        - #define CRYPTO_DEVICE_ENABLE_SECURE_BOOT    true
        - #define CRYPTO_DEVICE_LOAD_CONFIG_ENABLED   false
        - #define IO_PROTECTION_KEY_SLOT              6

4.	Update memory interfaces:
    - *Secure_boot_memory.c* and *io_protection_key.c* files contain access functions for the NVM/Flash. These access functions should be revisited based on the device in use.
5.	Memory access restriction:
    - In this example application, the **BOOTPROT** fuse and the **SECURITY Bit** are used to avoid unwanted access to the Flash memory. The user needs to implement similar restrictions based on the device in use.
6.	User application updates:
    - It is required to adjust the user application to a new location as set in the Bootloader, along with a footer data, so that the Bootloader can verify its authenticity and then jump to its execution. Section [[Building and Downloading the User Application]] provides more details.
7.	As a last step, the user needs to revisit the Python script provided in order to make sure that it matches the memory map, generates keys appropriately and appends the signature at the right location.

As these steps depend on the device and the Bootloader architecture, the user needs to consider other changes based on the applications.
