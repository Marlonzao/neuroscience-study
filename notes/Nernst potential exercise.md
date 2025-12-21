#exercise, #bioelectricity , #the-brain , #biology 

![[Pasted image 20251123171847.png]]

DMEM and "depolarization medium" are external

![[Pasted image 20251123171938.png]]

**T** is in Kelvin, so here T = 37 + 273°C = 310 Kelvin.
**R** and **F** are constants, where R = 8.314 J/K*mol and F = 96,485 C/mol, where C = coulombs.

When the neurons are bathed in DMEM at 37°C, which ion experiences the smallest driving force if we apply a voltage of -100 mV across the membrane?

A) K+
B) Na+
C) Cl-
D) Ca²+

lets use the following code to calculate the nerst potential of all Ions in DMEM at 37ºC

```js
let calculate_first_part = (ion_valence) => {
	return (8.314 * 310) / (ion_valence * 96485);
}

let calculate_second_part = (ion_concentration_outside, ion_concentration_inside) => {
	return Math.log(ion_concentration_outside / ion_concentration_inside);
}

let calculate_nernst_potential = (ion_valence, ion_concentration_outside, ion_concentration_inside) => {
	let first_part = calculate_first_part(ion_valence);
	
	let second_part = calculate_second_part(ion_concentration_outside, ion_concentration_inside);

	// If we don't multiply by 1000 the result will be in volts
	// multiply by 1000 to get the result in mV
	return first_part * second_part * 1000;
}

console.log("potassium", Math.abs (-100 - calculate_nernst_potential(1, 5.3, 140)));

console.log("sodium", Math.abs (-100 - calculate_nernst_potential(1, 154, 10)));

console.log("chloride", Math.abs (-100 - calculate_nernst_potential(-1, 12, 119)));

console.log("calcium", Math.abs (-100 - calculate_nernst_potential(2, 1.8, 0.0001)));
```

```
potassium 12.54552329801821
sodium 173.04135105692563
chloride 161.28389738271716
calcium 230.86544404429665
```

Right answer is A) K+ because its closer to 0.

<hr>

Which direction would the net flux be in for that ion?

A) Extracellular to intracellular
B) Intracellular to extracellular
C) It is at the Nernst potential, so there is no net movement

The nernst potential for K+ is -87.45 mV and the applied membrane potential is -100 mV 
the membrane potential can be referred as the interior voltage of the cell

Now if we think about the question, when the membrane potential is more negative than the nernst potential will the ion be pulled inside or outside?

- K+ is positive
	- The cell interior is more negative than normal (-100 is more negative than -87), will this:
	- Attract K+ inside
	- Pull K+ outside?

If the interior is more negative than the nernst potential, K+ goes in or outside?

The right answer is A, extracellular to intracellular, it will enter because the positive charge of K+ is being attracted to the negative potential

<hr>

The membrane potential for a neuron is currently -30 mV, and the Nernst potential for Cl- for this neuron is -60 mV. If Cl- ions are allowed to flow through the membrane, in which direction will they flow?

A) Into the cell
B) Out of the cell
C) There is no net flow

- Cl- is negative
	- The cell interior is more positive than normal (-30 mV is more positive than -60mV)
	- Will this more positive cell interior attract or repel the negatively polarized Cl- ?

The right answer is A.

<hr>

Consider an ion for which there are only passive leakage channels. If the membrane potential is farther from the ion’s Nernst potential, the magnitude of the current associated with that ion will be...

A) greater
B) smaller
C) the same
D) we can’t say

Right answer: A.

Explanation:
If there are only passive leakage channels, then making the membrane potential farther from the ion's Nernst potential increases the driving force, which increases the current.

<hr>

**For a fictional neuron, the Nernst potential of the Mg2+ ion is +30 mV. Given this information, where is the ion more highly concentrated?**
A) Mg2+ is at a higher concentration inside the cell
B) Mg2+ is at a higher concentration outside the cell
C) There is not enough information to determine the answer
**Right answer: B) Mg2+ is at a higher concentration outside the cell**
**Explanation:**
Mg2+ is a positive ion, and if its Nernst potential is positive then that means, to reach equilibrium, Mg2+ ions need to move into the cell (thus making the membrane potential more positive). So, Mg2+ must be more concentrated outside of the neuron. This answer can also be derived from the equation for the Nernst potential, by plugging in different numbers for the intracellular and extracellular concentrations of Mg2+ to see what provides a final answer of +30 mV.
**Rule of thumb (very useful for exams):**
- **Cation + positive Eₙₑᵣₙₛₜ → higher concentration outside**
- **Cation + negative Eₙₑᵣₙₛₜ → higher concentration inside**
#needs-more-study 

<hr>

**For a regular neuron, the Nernst potential of K+ is about -90 mV. If a researcher applies a drug that binds to and blocks 50% of K+ leak channels, what will the new Nernst potential of K+ be?**
A) 0 mV
B) -45 mV
C) -90 mV
D) -135 mV
E) -180 mV
**Right answer: C) -90 mV**
**Explanation**
The Nernst potential should actually stay the same. Regardless of the number of open channels (the permeability of the ion), the Nernst potential will be the same. This is also clear from the Nernst potential equation, which does not have any term for the ion’s permeability.

Learn more about:
[[Nernst Potential]]