| Control type | Simple explain | Wiring if UART not used | Wiring if UART also used | 
| -------------| ------------- | ------------- | ------------- | 
| Current Reverse Button|ADC1: run speed<br>Button :reverse| Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM|
| Current Reverse ADC2 Brake Button | ADC1: run speed<br>ADC2: Brake<br>Button: reverse | Throttle-->ADC1<br>Brake-->ADC2<br>Button-->Rx | Throttle-->ADC1<br> Brake-->ADC2;<br> Button-->PPM; |
| Current Reverse Button Brake Center | ADC1>Middle: run<br>ADC1<Middle: brake<br> Button: reverse | Throttle-->ADC1<br>Button-->RX | Throttle-->ADC1<br> Button-->PPM |
| Current No Reverse Brake ADC2 | ADC1: run speed<br>ADC2: brake | Throttle-->ADC1<br>Brake-->ADC2 | Throttle-->ADC1<br> Brake-->ADC2 |
