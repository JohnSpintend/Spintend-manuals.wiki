
VESC is powerful and flexible, but a little complicated. It's not so easy to find a adequate screen, and to make a convert/bridge module to communicate between screen and VESC, Or another way, to write a lisp script for VESC to communicate to the screen directly. They are not so easy for most users. 

This Display is designed to simplify it.

## Features

* Very simple, easy to use, plug and display.
* 4 wires UART: 5V, GND, TX and RX.
* An extra 5V buck convertor for USB charge port, accepts 12V-72V wide input voltage.
* Auto support VESC firmware version from 5.2 to the newest, and upgradable through UART port.
* Readable in sunlight.

## Specifications

| Item | Value     |
| :---------------------------- | :-------- |
| Supply voltage for LCD        | 4.7-5.3V |
| Current consumption of LCD    | Less than 150mA |
| Supply voltage for USB charge port | 12-72V   |
| USB charge port voltage | 5.1V|
| USB charge port maximum current | 500mA |
| USB charge port type | Type A |
| USB charge port standby current | Less than 4mA, with 12V input |
| Screen size | 3.6 inch diagonal,  60 x 100mm outer dimensions |
| Cable length | 1.8mm/70.8inch |
| Display type | LCD |



**The functions of the wires:**

| Wire color | Function |
|:----|:----|
| Red | 5V |
| Black | GND/- |
| Yellow | TX |
| Green | RX |
| Blue | Input for USB charge port |

## Connect to VESC controller

First, make sure your VESC controller has 5V port, if not, you have to find a solution to get a 5V source.

Then connect the 5V, GND, TX, RX to the controller respectively:
| Wire color | Function | Connect to VESC |
|:----|----| ---- |
| Red | 5V | 5V |
| Black | GND/- | GND |
| Yellow | TX | RX |
| Green | RX | TX |

Check them when finished the wiring, then power on VESC.

Then Display power on sequence:

1. Back light on, LCD display all segments.

2. Display ODO.

3. Try to get VESC answer through UART port,  LCD will demonstrates a progress bar to indicate this state.

4. If an available VESC UART data packet received, LCD will switch to normal display state.

**The normal display content:**

<img src= https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/Simple_display_panel.jpg>

## Configure the VESC

Display needs the correct motor information to calculate the correct speed and trip data, by read the VESC's motor configuration. So we need to config the right motor parameters into the controller by VESC tool.

<img src= https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/Configure_motor_poles_and_diameter_in_vesc_tool.jpg>

The poles, gear ratio, and wheel diameter are need to set correctly.

## Connect the input wire of USB charge port 

The buck convertor of USB port accepts 12-72V input.  

The GND/- is shared with UART port, the black wire.

When UART is working, connect the blue wire to the battery+, 5V voltage will appear on USB charge port. 

Plug in a USB chargeable device, the charge will beginning.

If your controller has a 12V port, you can connect the blue wire to your 12V port instead, thus the controller can controls the USB port.  **But make sure this 12V port can provide enough current to the USB port**.

Or, if you are using the ignition key, you can connect the blue wire to your ignition key instead, thus ignition key can controls the USB port.

The USB port is charge only, no date communications.

## The special configurations of Display

To do below configurations, we have to plug off  the Display from VESC controller, and prepare a 5V power source. Or just pick out the **TX** and **RX** wire, keeping the 5V and GND connecting to the controller.

### Change the imperial/metric mode

Steps:

1. Power off the Display, Connect the RX wire to the GND wire(green and black wires).

2. Power on the Display, wait 3seconds, the Display will change the imperial/metric(mile/km) mode.

3. Power off the Display, restore the normal wiring.

### Test TX and RX IO

Some times, we want to make sure the TX/RX hardware is functioning.

Steps:

1. Power off the Display, Connect the RX wire to the Tx wire(green and yellow wires).

2. Power on the Display, the Display will enter RX/TX test mode, the trip number will increase automatically. This indicating the TX and RX are functioning. 

3. **Do not keeping this mode more than 60 seconds**, otherwise the ODO data will be reset. See below.

4. Power off the Display, restore the normal wiring.

### Reset the ODO

Some times, we want to clear/reset the ODO, the accumulated trip record.

Steps:

1. Power off the Display, Connect the RX wire to the Tx wire(green and yellow wires).

2. Power on the Display, the Display will enter RX/TX test mode, the trip number will increase automatically. This indicating the TX and RX are functioned. 

3. **Keeping this mode more than 60 seconds**, the ODO data will be reset, and the Display will restart again.

4. After Display restart, power off the Display, restore the normal wiring.

## If the running speed beyond 99.9 KPH
Simple display was initially designed for normal e-scooters, their speed will not exceeds 99.9kph. 

Two ways to solve this issue:
1. Change the unit from metric to imperial,  99.9 MPH may enough for you, see described above [*Change the imperial/metric mode*](https://github.com/JohnSpintend/Spintend-manuals/wiki/Simple-display-manual#change-the-imperialmetric-mode):
2. Use the *kph_1xx* firmware instead: https://github.com/JohnSpintend/Simple-Display-FW/tree/main

## Caution and limits

1. Our solution is based on open source VESC, users should fully understand the risks of open source projects.  
2. Electronic devices have potential risks, such as hardware failure, firmware/software bugs, and usage fault, users must fully understand the risks, prepare and maintain fail-safe measures.
3.  This product is for DIY purpose, so we only offer a very limited warranty.

## Notes

## Firmware

https://github.com/JohnSpintend/Simple-Display-FW

## See also

[Home](https://github.com/JohnSpintend/Spintend-manuals/wiki)



