# The battery current and phase current, a force and speed view

The phase current is the current that the FETs conducting, and  it is the current running in motor. Usually, same motor current same motor torque. 

Let's begin from fixed current, for example, the maximum phase current (maximum torque/force), in **Newton's law, the Power = Force x Velocity. ** 

So low speed, low power. Higher speed, higher power.

The different/dynamic power required by different motor speed is conditioned by controller, controller increase/decrease the current provided from the battery, convert into the adequate voltage&current form which motor wanted, according to the motor speed.  

We have a equation: **Power = Voltage x Current**. The battery voltage is usually stable, can be considered as a constant, so controller can only condition the battery current to feed the required power to motor.

So usually, at low speed, the phase/motor current will lower than the battery current, because lower speed means lower power. When speed increase, the battery current will increase, at a point, the battery current reaches the phase/motor current, this is rare, and is the hard time for controller and the motor.

In VESC, the battery current is mainly for protect the battery current, usually set the battery limit to you battery/BMS's limit. And set the phase current to your motor's limit, if the controller's phase current can not satisfy your motor, you need a bigger controller.