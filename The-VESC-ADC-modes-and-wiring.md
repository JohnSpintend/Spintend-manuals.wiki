| Control type | Simple explain | Wiring if UART not used | Wiring if UART also used | 
| -------------| ------------- | ------------- | ------------- | 
| Current Reverse Button|ADC1: run speed<br>Button :reverse| Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM|
| Current Reverse ADC2 Brake Button | ADC1: run speed<br>ADC2: Brake<br>Button: reverse | Throttle-->ADC1<br>Brake-->ADC2<br>Button-->Rx | Throttle-->ADC1<br> Brake-->ADC2;<br> Button-->PPM; |
| Current Reverse Button Brake Center | ADC1>Middle: run<br>ADC1<Middle: brake<br> Button: reverse | Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM |
| Current No Reverse Brake ADC2 | ADC1: run speed<br>ADC2: brake | Throttle-->ADC1<br>Brake-->ADC2 | Throttle-->ADC1<br> Brake-->ADC2 |

# What is a 'Button'?

For VESC, button means an electrically ON/OFF switching device that usually has two pins, we can use it to make high/low voltage signal to VESC. 

The switch embeded in the brake handle can be a button for VESC.

# What is a 'ADC'?

ADC is an abbreviation for analog-to-digital converter.

For VESC, ADC means a analog input signal that connected to the ADC1/ADC2 pin of the Comm port of VESC.

A potentiometer can be an ADC input for VESC.

An e-bike throttle handle can be an ADC input for VESC.

A Thum-nail throttle can be an ADC input too.

A simple voltage within 0-3.3V range can be an ADC input too.


# How to connect a 'button' device to ADC pin to implement a brake?

Unfortunately, VESC only accepts the ADC signal to make braking. But the common e-bikes are using a switching handle to give the brake signal to controller.

So we have to simulate a ADC signal to VESC, according to the handle-switch state. The limitation of this solution is that we can only simulate two fixed voltage signals: high and low.

# Wiring:  
We need an extra 10K ohm resistor.

On two pins of the switch, one connect to GND, one connect to ADC2 pin of the Comm port. THEN,  on the two pins of the 10K ohm resistor, one connect to the ADC2 pin of the Comm port, one connect to the 3.3V(or VCC/VDD) pin of the Comm port.

[Wiring diagram needed]

Config in VESC tool: choose 'Current No Reverse Brake ADC2' mode, or other mode with 'ADC2' in its name.
