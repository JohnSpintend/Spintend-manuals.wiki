# Config the ADC control type in VESC tool

In VESC tool, goto APP settings->General->General tab->APP to Use, to select the usage you wanted, **ADC** only or **ADC and UART**.
![select the app to use adc](https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/select%20the%20app%20to%20use%20adc.jpg)


Then, goto APP settings->ADC->General tab->Control Type, to select control type. 

![secect the adc control type](https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/select%20the%20ADC%20control%20type.jpg)


## Below are the most used types: 

| Control type | Simple explain | Wiring if APP to use ADC only | Wiring if APP to use ADC and UART | 
| -------------| ------------- | ------------- | ------------- | 
| Current Reverse Button|ADC1: speed<br>Button :reverse| Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM|
| Current Reverse ADC2 Brake Button | ADC1: speed<br>ADC2: brake<br>Button: reverse | Throttle-->ADC1<br>Brake-->ADC2<br>Button-->Rx | Throttle-->ADC1<br> Brake-->ADC2;<br> Button-->PPM; |
| Current Reverse Button Brake Center | ADC1>Middle: run<br>ADC1<Middle: brake<br> Button: reverse | Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM |
| Current No Reverse Brake ADC2 | ADC1: speed<br>ADC2: brake | Throttle-->ADC1<br>Brake-->ADC2 | Throttle-->ADC1<br> Brake-->ADC2 |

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

So we have to simulate a ADC signal to VESC, according to the handle-switch state. The limitation of this solution is that we can only simulate two fixed voltage states: high and low.

## Wiring:  
We need an extra 10K ohm resistor.

![](https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/simulate%20ADC2%20brake%20for%20brake%20handle.png)

On two pins of the switch, one connect to GND, one connect to ADC2 pin of the Comm port. THEN,  on the two pins of the 10K ohm resistor, one connect to the ADC2 pin of the Comm port, one connect to the 3.3V(or VCC/VDD) pin of the Comm port.

Config in VESC tool: choose 'Current No Reverse Brake ADC2' control type, or other type with 'ADC2' in its name.

**And don't forget to invert the ADC2 input.**

![invert the ADC2 input](https://github.com/JohnSpintend/Spintend-manuals/blob/main/pictures/Invert%20the%20ADC2%20input.jpg)


