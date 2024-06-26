**Adapter V3 manual**

//Editing

Updated on 2024/3/21

The Adapter V3 is designed to make wiring and configurating more conveniently and intuitively for build the e-bike/e-scooter and other vehicle types. It's a upgrade version of our Adapter V2.

By placing LEDs for each port, input and output, it will be the most easy way to verify and diagnosis your wiring, even the analog throttle input and output.

And by make two simple calibrations (throttle and optional analogy brake input), the configurations on the VESC tool can be simply import a app-config file we provided instead.

Also we changed all the output to hi-side PMOS switch, this is more convenient to use co-ground lights, which is popular in the market.

Buy link: https://spintend.com/collections/diy-electric-scooter-parts/products/ewheel-adc-adapter-v3-for-diy-ebike-escooter-with-vesc

Size: 63 x 53 x 12.5 mm

# Features
Horn, head light, turn light, brake & rear light, and reverse light support.
All FETs are hi-side PMOS, support co-ground lights.
High, middle, low, 3 level throttle support.
Motor reverse and cruise support.
Buzzer to prompt turn and settings.
Support both hall/analog brake and mechanical brake input.
Throttle current monitor, clear the VESC throttle ADC1 immediately when the throttle's '-' wire broken, ignores the pull-upped throttle input.
Two/one wheel drive support.
Convert 5V throttle and analog brake input signal to 3.3V range, no harm to VESC.

# Wiring
![Ewheel_ADC_Adapter_V3_wiring_diagram](http://175.178.7.90/index.php?title=File:Ewheel_ADC_Adapter_V3_wiring_diagram.jpg)

* Mechanical brake, light, horn, reverse and cruise are actually switches, we don't need to distinguish the two wires of each switch.

* The turn left/right switch and throttle level switch, they usually has three wires, the neutral wire is the one which can be switched on/off to other wires, so if you are not sure the wire orders, use a multimeter to test them to find the neutral wire first, then know what the rest two wires are.

* Usually, hand bar throttle or thumb throttle have three wires: black, red, green, corresponding to GND, 5V, throttle output.

* Users can also use these type of throttles to make ADC(analog) brake, in Adapter V2, the ADC brake signal is transferred to VESC's ADC2 pin.
The second VESC ADC PORT is for two wheel drive config, if you have one wheel drive only, connect MAIN PORT to VESC.

* Adapter need a 5V and 12V power source, the 5V is get from VESC ADC port, users need to connect a 12V power source to adapter's 12V socket, for Ubox V2 connect to its FAN socket.

* The rear and brake light, usually comes with three wires in common ground connection mode, the two lights share one GND. Connect the positive(anode) wire of rear light to 12V, and brake light's to Brake light+, and their negative(cathode) wire to GND.

* The other lights and horn are also high side switched, so connect the positive(anode) wire to the function pin, and the negative(cathode) wire to the pin to the 'G' pin.

* For Ubox single 75V, the extra NRF port is not available, or for the other VESCs without NRF port (some vendor referred as second UART), if the cruise and reverse functions are not needed, the TX and RX pin from the 8 pin port can connect to VESC Bluetooth by pick out the wires from the cable. Or you can refer to this small kit : the single VESC UART port seperator:https://spintend.com/collections/diy-tools-and-accessory/products/single-vesc-uart-port-seperator