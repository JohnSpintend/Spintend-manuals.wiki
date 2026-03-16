The phase current is the current that the FETs conducting, and  it is the current running in motor. Usually, same motor current same motor torque. 

Let's begin from fixed current, for example, the maximum phase current (maximum torque/force), in **Newton's law, the Power = Force x Velocity**. 

So low speed, low power. Higher speed, higher power.

The different/dynamic power required by different motor speed is conditioned by controller, controller increase/decrease the current provided from the battery, convert into the adequate voltage&current form which motor wanted, according to the motor speed.  

We have a equation: **Power = Voltage x Current**. The battery voltage is usually stable, can be considered as a constant, so controller can only condition the battery current to feed the required power to motor.

So usually, at low speed, the phase/motor current will lower than the battery current, because lower speed means lower power. When speed increase, the battery current will increase, at a point, the battery current reaches the phase/motor current, this is rare, and is a hard time for controller and motor.

Eventually, we can figure out that the motor's voltage must changed in different speed? Yes it is. Lower the motor speed, lower the motor voltage, higher speed, higher motor voltage. Motor's voltage is regenerative voltage: BEMF,  generated from the spinning of the motor. 

**The power is the same power**, based on this same power, let's combine the equations:

 **(Force x Velocity)<sub>motor</sub> = (Current x Voltage)<sub>motor</sub> = (Voltage x Current)<sub>battery</sub>**. 

In our example, motor's current and battery's voltage are constants, we can see form  equation above, motor changes it's voltage if speed change, on the other side, the battery changes it's current. The converting job is done by controller.

In VESC, the battery current is mainly for protect the battery,  set the battery limit to you battery/BMS's limit. And set the phase current to your motor's limit, if the controller's phase current can not satisfy your motor, you need a bigger controller.



