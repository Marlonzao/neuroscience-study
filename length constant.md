#bioelectricity 

The length constant is the distance it takes for a potential change to fall off to about 36% of its initial value. The length constant depends on the [[membrane resistance]] and the [[axial resistance]]. 

It is described by the greek letter symbol "lambda": $\lambda$

![[Pasted image 20251124234957.png]]

$$
\Huge \lambda = \sqrt{\frac{R_{membrane}}{R_{axial}}}
$$

It's equal to the square root of membrane resistance divided by the axial resistance. 

The membrane resistance has units of ohm centimeters and the axial resistance has units of ohms per centimeter. 

So it checks out that you get a unit of length for the length constant. Let's go through a few questions to make sure we understand this equation.

The confusion comes from mixing two different types of resistance that have opposite effects on how far current spreads in a neuron. [[Axial resistance]] hinders the forward movement of current inside the axon, so increasing axial resistance makes current travel a shorter distance. [[Membrane resistance]], however, controls how much current leaks out of the axon; high membrane resistance means few pathways for current to escape, allowing more of it to stay inside and spread farther. When membrane resistance decreases, more current leaks out across the membrane instead of continuing forward, so the signal decays more rapidly and the length constant becomes smaller. Thus, lowering membrane resistance reduces the length constant because it increases leakage, not because it helps current flow forward

Again, we can use the expression for the length constant to understand this question. Axial resistance is in the denominator of the equation, and so a decrease in axial resistance will also lead to an increase in the length constant.

Let's think more about what this means. When we decrease the axial resistance, it's easier for current to flow along the inside of the neuron. Ohm's Law tells us that current flows in proportion to resistance along the path of least resistance. So lowering the axial resistance means that proportionately more current will flow down the axon (the green arrows below), as opposed to flowing out through the membrane (the red arrows).

This means that the initial change in potential can propagate farther before returning to baseline, which, by definition, extends the length constant. So we've seen how the resistant properties of the [[neuron]] and axial plasm interact to determine how far a local change in [[membrane potential]] will propagate passively. What if we relied on this passive propagation alone to signal from one part of our body to another?

Imagine a neuron in the [[brain]] that needs to send its signal to another part of the brain just 1 centimeter away. This isn't actually very far, as [[axon]] go - some axons in the human body can extend up to a meter or more. Assuming normal, reasonable physiologic parameters for the neuron, and a length constant of 1 millimeter, how much would we need to raise the membrane potential at one end of the axon in order to get the membrane potential to rise just 15 millivolts, 1 centimeter away? That's 10 length constants away, so our signal would be attenuated by a factor of 0.37 to the 10th power.

This means that we would need to raise the membrane potential 330 volts, or 330,000 millivolts, just to get a measly change of 15 millivolts on the other side.

We've already seen that generating a potential of less than 100 millivolts consumes up to a third of our daily food intake. And even if we could make the metabolic demands work out, such a large [[voltage]] would be beyond the so-called breakdown voltage for the [[membrane]] - the voltage at which the [[electrostatic force]] are so strong that ions simply punch through the membrane. So we can't rely on passive properties alone to send our signals. There must be another way in which to get the signal from point A to point B. We'll explore how the neuron gets around this problem in the next lesson.

To summarize what we've seen so far, many biological factors can influence membrane resistance. For example, a larger number of ion channels means that more current can leak out of the membrane, and so the membrane resistance is lower. Conversely, a smaller number of channels means that less current (fewer ions) can pass through the membrane, and so the membrane resistance is higher.

In addition, there is a current that flows through the cytoplasm that is subject to a different kind of resistance - axial resistance. In neurons, we most often talk about the axial resistance of a [[dendrite]] or [[axon]] in which the propagation of a signal causes current to flow down the dendrite or axon.

For example, if we were to locally change the membrane potential at point A, that would result in a difference in potential between point A and point B inside the axon. Whenever we have a difference in potential between two points and those two points are connected by some resistive path, [[Ohm's law]] tells us that a current will flow, in this case between point A and point B.

Increasing the diameter of the axon increases the cross-sectional area that allows current to flow, and so this leads to a decrease in the axial resistance. The converse is also true. And while the number of channels in the membrane greatly affects membrane resistance, it does not affect the axial resistance.

Exercises:
[[length constant exercises]]