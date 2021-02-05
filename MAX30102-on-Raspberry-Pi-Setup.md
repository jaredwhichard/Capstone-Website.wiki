# Sprint #1, Project #1 - Raspberry Pi Setup
In order to utilize the MAX30102 sensor, we need to properly configure the Raspberry Pi.
For our testing we used a Raspberry Pi 4, but theoretically, the process should work with any Pi with GPIO pins.

## Hardware
* Raspberry Pi 4
* MAX30102 Breakout board

|      Table of Contents      |                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| [Raspberry Pi Setup](#raspberry-pi-setup) |                                                                                   |
|  |  |

## Raspberry Pi Setup 
**1. Boot the device with the Raspberry Pi OS (former Raspbian).**

**2. Once running, open a terminal and update the device.**
> Pi must have an internet connection
* Download package information: ` sudo apt update `
* Install all available package upgrades: ` sudo apt upgrade -y `

**3. Enable I2C on the Raspberry Pi**
I2C is a protocol that will allow the Pi to be connected to peripherals through addressable pins, for our use, this is how the MAX30102 will communicate with the Pi.  
</br>💡 ` I2C peripherals are assigned 7-bit addresses `

* Open the Raspberry Pi Software Configuration Tool: ` sudo raspi-config `
* Navigate to #3, Interface options and press ` enter `
* Navigate to #P5, I2C and press ` enter ` then select Yes when asked if you want the I2C interface to be enabled
* Close the Raspberry Pi Software Configuration Tool by selecting `Finish`
* Check to ensure that the I2C bus has been enabled: ` cat /boot/config.txt | grep "i2c"
  * You may need to be sudo and you should see ` dtparam=i2c_arm=on `

The Raspberry Pi should now be prepared to communicate with the MAX30102, the next step is establishing a physical connection.

## Physical Connection
Now that the Raspberry Pi is ready to communicate with the MAX30102 breakout board using I2C as a communication protocol, we need to connect the board and the Pi. 

