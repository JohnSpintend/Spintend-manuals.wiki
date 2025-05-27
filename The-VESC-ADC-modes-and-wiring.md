| Control type | Simple explain | Wiring if UART not used | Wiring if UART also used | 
| -------------| ------------- | ------------- | ------------- | 
| Current Reverse Button|ADC1--Run speed, <br> Button--Reverse| Throttle--ADC1; <br> Button--RX; | Throttle--ADC1;<br> Button--PPM; |
| Current Reverse ADC2 Brake Button | ADC1--Run speed;<br> ADC2--Brake;<br> Button--Reverse | Throttle--ADC1;,<br> Brake->ADC2;<br> Button--Rx;  | Throttle--ADC1;,<br> Brake->ADC2;<br> Button--PPM; |
| Current Reverse Button Brake Center | ADC1>Middle--Run;<br> ADC1<Middle--Brake;<br> Button--Reverse | Throttle--ADC1; <br> Button--RX; | Throttle--ADC1;<br> Button--PPM; |
| Current No Reverse Brake ADC2 | ADC1--Run speed;<br> ADC2--Brake; | Throttle--ADC1; <br> Brake->ADC2;; | Throttle--ADC1;<br> Brake->ADC2;; |
