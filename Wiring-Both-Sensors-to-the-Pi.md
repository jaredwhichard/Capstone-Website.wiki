We have been using different configurations to set up our wiring and plan on using a more modular connection type in the future. For testing with a breadboard this will serve as a guide to wiring the device.

# Wiring Guide
* GPIO Pin 2, 5V Power / VSS
  * Red Wire
  * Supplies the sensors with power
* GPIO Pin 3, SDA
  * Yellow Wire
  * Serial Data Line for the I2C Protocol
* GPIO Pin 5, SCL
  * Blue Wire
  * Serial Clock Line for the I2C Protocol
*GPIO Pin 6, Ground / GND / VDD
  * Black Wire
  * Grounds the sensors
## Raspberry Pi GPIO Pin Layout

<img src="https://user-images.githubusercontent.com/47866693/114281523-d2b08180-9a0c-11eb-8d2a-b8143a3ff2f0.png" width="400" />


From the official [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/usage/gpio/) 
## Raspberry Pi to Breadboard
### Dependencies
* Eight Male-to-female wires, 2 red, 2 black, 2 blue, 2 yellow
* Raspberry Pi
* Bread board (For our example we used a mini board)


<img src="https://user-images.githubusercontent.com/47866693/114281133-ab58b500-9a0a-11eb-8bd4-d882c23e038b.png" width="400" />

## Breadboard to MAX30102
### Dependencies
* Complete Raspberry Pi to Breadboard
* MAX30102 with sodered header
* Four Male-to-female wires, 1 red, 1 black, 1 blue, 1 yellow
<img src="https://user-images.githubusercontent.com/47866693/114281214-1acea480-9a0b-11eb-9d2a-785257733e49.png" width="400" />

## Breadboard to MLX
### Dependencies
* Complete Raspberry Pi to Breadboard
* MLX with sodered header
* Four Male-to-female wires, 1 red, 1 black, 1 blue, 1 yellow

<img src="https://user-images.githubusercontent.com/47866693/114281275-8284ef80-9a0b-11eb-9de9-0c438fe0dbb4.png" width="400" />
