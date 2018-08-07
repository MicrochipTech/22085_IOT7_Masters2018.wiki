In this step , we will setup the device and add it to the device registry we created in the previous step

Clone this repo into your PC before starting this step.

## 1. Hardware Setup

To program the certificates and image into the board, connect a SAML21 capable programmer to the programming header and a USB-UART convertor to the debug header. Refer to the image below or the [board schematics](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/Schematics/WiFi_Portable_Sensor_Board_C0.pdf)

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/010-BoardImage.jpg)

> Make sure that the USB-UART cable and connectors are high quality and as short as possible. Otherwise, you will notice FW update errors.

> Make sure that the jumpers are in the correct positions to match your power source.

## 2. Certificate download and WINC firmware upgrade

TCP/IP and TLS stacks of the sensor board resides within the WINC15x0 firmware. To enable the device to connect to google servers, we need to download the relevant CA certificates into WINC. We also need to update the device firmware to match the MCU drivers. For this:

* Navigate to `Device/WINC_FirmwareUpdate/WINC1500_FIRMWARE_UPDATE_PROJECT1/WINC1500_FIRMWARE_UPDATE_PROJECT1/src/` in the cloned project.

* Open `saml21_xplained_pro_firmware_update.bat` and modify the second argument to match your debugger. By default it will be set to `powerdebugger`

* This step will download all the required components to WINC1500 using the host MCU (SAML21) as a serial bridge. 

## 3. Host MCU firmware

* Open the project in `/Device/DeviceFirmwareProject/SensorBoardProject/` using Atmel studio 7. Make sure that you have ASF version `3.40.0` installed.

* Open config.C and update the parameters highlighted in the image below to match your IoT Core project settings. 

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/005-codeChanges.png)

* compile the project and download binary into your host MCU (SAML21)

## 4. Device security provisioning

The sensor board contains an onboard ATECC608 that is used as the secure anchor for the system. To generate the public and private keys :

* Connect the sensor board to your PC using the onboard USB interface. It will enumerate as a HID device.

* Run `at_config.py` from `/Device/provisioningScripts/scripts/` after making sure that all the dependencies from `requirements.txt` are installed using PIP.

* Upon successful completion, all required configurations and keys will be available in the ECC608

## 5. Device Network Configuration

* Boot the device while `SW2` is engaged

* Keep the switch engaged until the LED turn cyan.

* At this state, the device will be in open AP mode with SSID in the format `WINC1500_00-00`. 

* Connect a browser enabled device (Mobile phone/PC) to this AP

* Navigate to `http://mchpconfig` orclick on the `Network sign in` page prompted by the browser.

* Enter WiFi SSID and password and configure the device. 

## 6. Device on-boarding

* Boot the device with a USB-UART convertor connected to it. 

* Open a UART console with `115200N1` setting and copy teh public key printed at boot. 

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/006-PubKey.png)

* A device ID in the format `WINC1500_00-00` will also be printed in this console.

* Navigate to the previously created device registry in `IoT core` and click `add devices`

* Enter the same device ID as printed the boot log 

* Enter the device public key and select `ES256` format and click `Add`

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/007-deviceEntry.png)

* Enter two metadata (case sensitive):
  * name: KitchenLight
  * type: Light 

* Leave all other defaults and create the device

* Once device is added inc console, reboot the device to re-initiate the connection. 

* When all network and server connections are fine, the LED will change from `yellow` to blue / Green / Off
  * Blue - connected but no configuration message yet
  * Green - LEDOn Configuration received
  * Off - LEDOff Configuration received

## 7. Configuration tests

To control the device LED using configuration messages from device console of IoT core, click on the device name and then on "update config". In the configuration window, enter messages as  shown in the image below and observe the state change of LED on the board. 

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/008-LEDOff.png)  ![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/009-LEDOn.png)  

This concludes the device device setup.


