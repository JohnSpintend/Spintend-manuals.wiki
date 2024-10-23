Ubox V2.1 is a revision of Ubox 2.0, the main change is removed the onboard 2.4G receiver circuit, make it simpler, and a little more flexible.

# Features compare to Ubox V2
* Hardware onboard CAN bus switch, simpler and more reliable.
* On/off is controlled by the VESC IO now, user can config the automatic shut down ON function the VESC tool now.
* Two separated NRF Bluetooth ports for each VESC.
* Three 12V AUX ports, can be controlled by both external inputs or by VESC IO.
# Firmware
https://github.com/JohnSpintend/Ubox_FW/blob/main/FW%206.5/UBOX_V2_75/VESC_UBOX_V2.1_75_FW6.05.bin

This customized firmware supports on/off and the brake light control(co-working with lisp script).

# The power on/off
Support both latching and momentary button, ignition, and CAN bus cable input.

With momentary button, you can config the shutdown mode in the VESC tool, App Settings=>General=>General=>Shutdown mode.

With latching button or ignition, or CAN bus cable, the Ubox V2.1 will stay power on mode till these power on inputs released.

**Note: Do not use momentary button to do firmware upgrade, use latching button instead, otherwise will brick the controller.**

# The onboard CAN bus switch
Just use a tweezers or a needle to turn on/off the CAN bus switch.

# The onboard 12V aux ports
They are high-side switch mode, which means they can be combined to drive co-ground lights or similar devices.

All the three ports are can be controlled by external signal, through the 'EXT.CTRL' port. The control signal voltage should be within 5V range.

The 'SW1' and 'SW2' can also controlled by ESCA's MCU, connected on the GPIOB3 and GPIOB4, with the customized firmware, you can write a lisp script to make brake light control, or other purpose. The customized firmware added these two PINs into the lisp interface, as pin-pb3, and pin-pb4. 

We have a simple lisp script to make brake light control: https://github.com/JohnSpintend/Ubox_FW/blob/main/FW%206.5/UBOX_V2_75/Ubox%20V2.1%20brake%20light%20control.lisp

