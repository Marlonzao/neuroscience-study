#biology , #physics,  #the-brain, #bioelectricity 

**What is the Nernst Potential?**
It is an equation which calculates the [[Cell Membrane]] potential at which the diffusion and electrostatic forces for an ion balance out. When we solve for the Nernst equation for a given ion and its concentration inside and outside of the cell, we're solving for the point at which the [[Electrostatic force]] exactly balances out the [[Diffusion]].

**How can one also refer to the Nernst potential equation?**
Reversal potential, Equilibrium potential

**How do temperature and valence affect the Nernst Potential?**
The Nernst potential becomes larger in magnitude when temperature increases because higher thermal energy makes ions diffuse more strongly, so a greater voltage is required to counterbalance that diffusion; conversely, lower temperature reduces the magnitude of the equilibrium potential. The valence of the ion also matters because it determines how much electrical force is produced per ion that crosses the membrane: ions with higher positive charge require a smaller concentration gradient to generate a given voltage, and ions with negative charge flip the sign of the potential. Together, temperature and valence set how strongly concentration differences translate into electrical differences across the membrane.

**Do the absolute or the relative concentrations of ions matter in determining the Nernst Potential? How do changes to the intracelular and extracellular concentrations of K+ affect its Nernst Potential?**
For the Nernst potential, only the ratio between outside and inside concentrations matters, not the absolute number of ions; doubling both concentrations leaves the equilibrium potential unchanged, while changing just one side shifts it. If extracellular potassium rises, the ratio of outside to inside becomes larger, making the Nernst potential less negative and reducing the electrical pull keeping potassium inside; if extracellular potassium falls, the ratio becomes smaller, making the Nernst potential more negative. Conversely, if intracellular potassium decreases, the ratio again becomes larger and the equilibrium potential becomes less negative, while increasing intracellular potassium makes the potential more negative. Every change to either side shifts the balance point at which diffusion and electrical forces cancel.

**What is "driving force," and how do we calculate it?!**
Driving force is the difference between the actual membrane voltage ([[Membrane Potential]]) and the ion’s equilibrium voltage, representing how strongly the ion is being pushed across the membrane at that moment. When the membrane voltage is far from the ion’s equilibrium point, the ion experiences a strong net force to enter or leave the cell, and when the membrane voltage matches the equilibrium potential, the net force is zero because diffusion and electrostatic forces cancel. To find it, you compare the membrane voltage to the ion’s equilibrium voltage and interpret the difference as the directional push that determines whether the ion tends to flow inward or outward through any open channels.

**How ions on the neuron can achieve equilibrium?**
The ions want to move from a high concentration medium to a low concentration medium ([[Diffusion]]), but at the same time the [[Electrostatic force]] is compelling them to not do it, so these two forces kinda of cancel out each other and the [[Neuron]] reaches an equilibrium

This can be calculated using the [[Nernst Potential]] for a single ion, but in reality of a cell, many ions can be present, that's why we use the [[Goldman Equation]] to reach the steady state for a cell.

**How to understand Nernst Potential?**
Imagine a cell that has a bunch of potassium atoms (K+) inside it
and very little outside it.

the diffusion potential [[Diffusion]] will cause the potassium atoms to leave the interior of the cell to the exterior, as they do this, they take their positive charges with them

and now with this, the external side of the cell becomes positive

why?

because to generate voltage [[Voltage]] it's not the total amount of ions, but rather a micro imbalance between the two sides of the membrane. And if K+ leaves it takes the positive charge out, interior loses + and exterior gains +; this means that interior more negative, exterior more positive.

And then

As the exterior of the cell [[Neuron]] became positive and potassium carries with it a positive charge, this generates an electrical gradient [[Electrostatic force]] which is a force that will try to cancel out the diffusion force, because since opposites attract and likes repel, since potassium carries the positive charge and the exterior of the cell became positive and the interior of the cell became negative an electrostatic force will be created that wants to keep the potassium atoms inside the cell where they are attracted which is negative.

The more potassium atoms leave the cell this force will get stronger and stronger until the moment it cancels out diffusion and then the movement of potassium ions stops.

What is the Nernst Equation?

![[nernst_equation.png]]

R = [[The universal gas constant]]
T = The absolute temperature, measured in degrees kelvin
z = The [[valence]] of the ion
F = [[Faraday's constant]]

all of this above is multiplied by the [[natural logarithm]] (described in the image above by ln) of the concentration of the ion outside the cell or (?) the concentration of the ion inside the cell.

What would be the change in the Nernst potential for an ion if we moved a neuron from 37 degrees C into a refrigerator at 4 degrees C?
Eion (nernst potential) will decrease by 10%.

This shows us that the [[Neuron]] potential doesn't change significantly over the normal range of temperatures we encounter means that we don't have a significant change in measurements on a neuron when we do experiments at room temperature, instead of inside a living organism. Likewise, the resting potential in your neurons doesn't change very much, even if you're running a high fever.

Given that ENa is +60 mV, if Cl- has about the same concentrations inside and outside the cell as Na+, what is ECl?
A) +60mV
B) -60mV
C) 0mV
D) Cannot be determined

Translation into simple language:
- Sodium (Na⁺) has a certain concentration ratio: more outside, less inside.
- That ratio gives it an equilibrium potential (**ENa**) of **+60 mV**.
- Now imagine chloride (Cl⁻) has **the same concentration ratio** (same amounts inside/outside).
- So the only difference is the **charge**:
    - Na⁺ has **+1**
    - Cl⁻ has **–1**

The question is basically:
**✨ “If two ions have the same concentration ratio, but their charges are opposite… what happens to the sign of their Nernst potentials?”**

Let me ask you a small question (only one!):
If Na⁺ has a positive charge and its equilibrium potential is **+60 mV**, what do you _expect_ to happen to the potential of an ion with the same concentration ratio but a **negative** charge?

Choose one guess:
A) It stays **+60 mV**
B) It becomes **–60 mV**
C) It becomes something close to 0

Which one feels right to you?  
(No need to be perfect — we’ll work from your guess.)

-60 is the right answer

Nernst potential exercise:
[[Nernst potential exercise]]
