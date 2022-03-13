# Protection Board -- Theory of Operation
As the lone EE in the group at the time of writing, this is the most interesting part of the project in my eyes. The whole point of revamping the lighting system was to make it safer and more user friendly for future users, and the protection board does a lot of the heavy lifting. What follows is a description of the circuit, following the flow of power from left to right as viewed on the [schematic](https://github.com/ehaag/TBP_Lighting/blob/main/pcb/TBP_Protection_Sch.pdf). Note that any reference designators will be written in "code formatted" text, `like this`.



## Power input, fuse

The DC power is applied to `J1` at the far left of the schematic. The somewhat nonstandard 'B' variant of the barrel jack was chosen for its 2.5mm center pin. This prevents use with a random wall adapter that wasn't intended to be used with the system, which can serve to mitigate overstress or damage. 

As with any design that emphasizes safety, the first thing following the power input jack is a fuse. A PTC self-resetting fuse was chosen for `F1` so that replacement isn't necessary after a mild overcurrent event. The chosen part has a minimum trip current of 100 mA, and the maximum that the system should draw at any time is 30 mA.



## Reverse polarity protection

At first glance, the P-channel MOSFET `Q1` appears to be oriented incorrectly. After all, when used as a high side switch the current usually flows from source to drain in a P-channel FET. Here, it's actually intentional, and it results in the body diode being aligned with the flow of current. 

Starting with the circuit turned off, the source and gate of `Q1` are both grounded. The resulting Vgs = 0V means that the channel is closed, and the FET is off. When voltage of the proper polarity is applied, current flows through the body diode and charges up `C1`. This causes the voltage at the source of `Q1` to rise, while `R1` holds the gate at ground. Thus, as the magnitude of Vgs increases, the channel turns on more and more until the FET is fully on and shorting out its body diode.

If instead the polarity is reversed, the body diode of `Q1` is reverse biased, and only a tiny leakage current flows into `C1`. The gate of `Q1` is pulled above its source, and the FET remains off.

Finally, `D1` is a 16V zener diode that clamps the magnitude of Vgs to around 16V in case excessive voltage is applied to the input. Note that `Q1` is rated for a maximum Vgs of +/- 20V.



## Overvoltage protection

This portion of the circuit is based on `U1`, an ATL431 adjustable voltage reference. This is a low power derivative of the classic TL431 family, consisting of a fixed voltage reference connected to the inverting input of an error amplifier, which in turn feeds an inverter at its output. This part is typically used in its closed loop mode of operation, which leverages a pair of external resistors to create an adjustable reference. However, here it is being used in its open loop mode as a voltage comparator. (Actually, a small amount of *positive* feedback is supplied by `R4`. More on that later.)

Working from left to right, `R2` and `R3` sample the input voltage and provide a fraction of it to the noninverting input of `U1`'s internal error amplifier. `R4` feeds a small portion of the output voltage back to the noninverting input, which stabilizes the comparator by adding hysteresis to the threshold voltages. `R5` supplies power to `U1` and determines its output impedance.

The comparator circuit described above is fed into `R6` and `R7`, which adjust the bias voltage on the gate of `Q3`. This just makes sure that the FET stays off when the comparator output is low, and that the FET turns on all the way when the comparator output is high. `Q3`'s purpose in life is really just to switch `Q2` on and off so that it can control the flow of current to the rest of the system. Finally, `R7` pulls the gate of `Q2` up to its source so that `Q2` stays off when `Q3` is off.

When the provided wall adapter is used to power the system, the voltage at `TP5` is very nearly 12V. `R2` and `R3` divide this down to around 2.2V, and `U1` compares this to its internal voltage reference of 2.5V. The latter is obviously greater than the former, so the output of the comparator goes low. Just to make life more confusing, the inverter that it's connected to means that the voltage at `TP6` actually goes *high*, turning on `Q3`. Current flows from `TP5` through `R7` and into the drain of `Q3`, creating a substantial voltage drop from the source to gate of `Q2`. Thus, `Q2` turns on and current can flow to the rest of the system.

In the event that a wall adapter with an output above 14.3V is used, the voltage at `TP4` creeps higher and higher. At a certain point it exceeds that of `U1`'s internal voltage reference, and the comparator swings high. That pesky inverter means that the voltage at `TP6` goes low, which pulls the gate of `Q3` towards ground. As less and less current can flow across `R7`, the voltage between the gate and source of `Q2` falls. Eventually `Q3` is completely off, forcing the channel of `Q2` to close and choke off current to the system.



## More?

There's an LTspice simulation of the protection board provided in the [pcb/LTSpice](https://github.com/ehaag/TBP_Lighting/tree/main/pcb/LTSpice) directory. I'm not going to explain how to use it, as there is plenty of content about that on the internet already.

That's all I have for you at this point. Any curious readers with further questions are welcome to contact me at the email address left on the inside cover of the control unit.
