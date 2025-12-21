#electrical-engineering, #needs-more-study 

Capacitance is the characteristic of capacitors, objects which have the ability to hold a small charge, like a "micro battery". A [[Cell Membrane]] acts like a capacitor; A capacitor builds up charge on the two sides of an insulator; in other words, there will be a build up of negative charge on one side and positive charge on the other. Capacitance refers to the ability to store charge, which for a neuron refers to the ability to store charge along the two sides of the membrane.

An increased capacitance is an increased ability to store charge. Physically, this may be due to a capacitor (i.e. the membrane) having a larger surface area. The thickness of the insulator will also affect how well positive and negative charges can attract each other and thus build up charge (or a potential) across a capacitor. In a [[Neuron]], the thickness of the insulator is the thickness of the membrane.

We also mentioned that capacitors ‘buffer’ [[Voltage]] changes. In the context of the neuron, this means that if we want to apply a voltage across the membrane, this change will not happen instantly. This is because, in order to establish this voltage, charge needs to build up on either side of the membrane. In this way, capacitors ‘buffer’ and slow down voltage changes. To understand this concept further, let’s invoke the water pressure analogy from the video:

Let’s say we have two balloons, as shown in the graphic below. The left balloon is very stretchy and the right balloon is more rigid. Both balloons are being filled with water. As we are filling them up with water, we can imagine how the pressure in each balloon changes with time. Since the left balloon is stretchier and can hold more water (or charge, in the case of a neuron), we would say that it has a higher pressure capacity (or higher capacitance). So, if we fill up the balloons at the same rate, the right balloon will reach its maximum pressure more quickly than the left balloon.

![[BalloonMetaphorAnimation.gif]]

In the same way, different membrane properties can change the capacitance of the membrane. Different capacitances will affect the speed with which the membrane potential can change.

Capacitance refers to the ability to store charge. If the membrane is thicker, then the positive and negative charges (ions) are more separated across the membrane; this then results in a reduced ability to accumulate charge and so the capacitance decreases. Decreasing the diameter of the axon would decrease the overall surface area. With a lower surface area there is less space over which charge can build up and so the membrane capacitance again decreases

 In a capacitor, an important determinant of capacitance is the nature of the dielectric material sandwiched between the conductors. If we have a material with a higher dielectric constant, which has to do with how easy it is to electrically polarize the material, then the capacitance goes up. If we have a material with a lower dielectric constant, then the capacitance goes down. If we increase the physical separation between the two conductors by making the dielectric thicker, the capacitance goes down. If we make the dielectric thinner bringing the two conductors closer, then capacitance goes up.

If we wanted the membrane to respond more quickly, we'd either need a different dielectric material or we need to somehow make the membrane thicker.

<hr>

**Why would we want the membrane to responde more quickly?**
We would want the membrane to respond more quickly because a lower capacitance allows the membrane potential to change faster when current flows, meaning the neuron can depolarize and repolarize more rapidly, fire action potentials at higher frequencies, and transmit information with less delay; in specialized systems where speed is critical—such as escape reflexes, rapid sensory processing, or fast-conducting pathways in large animals—having a membrane that charges and discharges quickly improves reaction times and overall signal-transmission efficiency.

<hr>

**And how does making the membrane thicker help?**
Making the membrane thicker helps because capacitance is inversely related to the distance between the two “plates,” and in a biological membrane those plates are the conductive solutions inside and outside the cell; by increasing the membrane’s thickness, you increase the separation between these conductive regions, which reduces capacitance, and with lower capacitance the membrane requires less charge to change its voltage, because there's fewer "micro batteries" in the way, allowing it to depolarize and repolarize faster and therefore respond more quickly to incoming currents.

<hr>

**And how does the increase of  the separation between these conductive regions reduces capacitance?**
Increasing the separation between the conductive regions (the inside and outside solutions) reduces capacitance because capacitance measures how much charge a structure can store per unit change in voltage, and when the two charge-holding surfaces are farther apart, the electric field linking them becomes weaker, so it takes less stored charge to create the same [[Voltage]] difference; in practical terms, a greater distance means the system is worse at storing charge, so its capacitance drops, and with lower capacitance the membrane voltage can change more quickly in response to current.

Cells use the fatty lipid bilayer as a dielectric and it's a pretty good dielectric-- all things considered.

It turns out that in cases where lowering membrane capacitance  is especially important, nature has come up with a clever solution for creating a thicker membrane.

Some axons use a special trick where they effectively wrap more layers of membrane around the axon in a process called myelination. We'll talk more about myelin two lessons from now, but for now, it's worth recognizing that nature has tricks for manipulating nearly every electrical property of the membrane when it needs to.

Of course, it's worth noting that we don't always want capacitance to be lower. Sometimes, we want to integrate signals across time so it's useful to have a more slowly changing membrane potential that can average signals over time. We'll talk more about this temporal integration of signals in a future lesson when we talk about synapses.

Let's see how we can formalize this notion of responsiveness of the membrane.

Just as we were able to define a length constant, we can also define a time constant.

<hr>

**Instead of how far, we have how long. The time constant is how long it takes a piece of membrane to charge up to 63% of its final value in response to a step change in its input voltage. Say we have an axon with a membrane initially at 0 millivolts with a length constant of 1 millimeter and a time constant of two seconds. If we abruptly change the membrane voltage to around 100 millivolts at point A, what is the voltage at point B 1 millimeter away from A, two seconds after we make the change?**
A) ~63 mV
B) ~23 mV
C) It can’t be determined
**Right Answer: B**
**Explanation:**
The membrane voltage is changed from 0 to 100 mV, and so after 2 sec (1 time constant), the voltage will have changed to 0.63 x 100 = 63 mV. This is because the time constant is how long it takes the voltage change to reach 63% of its final value. Now recall that one length constant corresponds to a drop in voltage to 37% of its initial value. So if the voltage at A is currently 63 mV, then the voltage at B (1 length constant away) is 63 x 0.37 = ~23 mV. The time constant doesn't depend on membrane capacitance alone but also on membrane resistance.

<hr>

Exercises: 
[[Capacitance Exercises]]

<hr>

**how does capacitors work, whys does the current simply does not arc between the two plates?**
It can happen, when current is too large for the insulator material to handle, it is why capacitors blow. 
