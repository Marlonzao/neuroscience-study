#the-brain , #exercise , #bioelectricity

![[goldman equation.png]]

The table below lists the ionic concentrations for these media. The intracellular column lists the concentrations inside a particular neuron. All concentrations below are in mM (millimolar).

![[Pasted image 20251123203223.png]]

If we assume relative ion permeabilities of 100, 4, and 10 for K+, Na+, and Cl-, respectively, what would the resting potential of the cell be when the cell is bathed in DMEM at 37°C? (assume Ca2+ permeability is neglible)

A) 90 mV
B) -90 mV
C) 66 mV
D) -66 mV

```js
const R = 8.314;
const T = 310;
const F = 96485;

let calculate_first_part_goldman = () => {
	return (R * T) / F;
};

// Íons em formato:
// [{ permeabilidade, valencia, inside, outside }, ...]
let calculate_second_part_goldman = (ions) => {
	let numerator = 0;
	let denominator = 0;

	ions.forEach((ion) => {
		const P = ion.permeabilidade;
		const inC = ion.inside;
		const outC = ion.outside;
		const z = ion.valencia;
	
		// Íons positivos: fora no numerador, dentro no denominador	
		if (z > 0) {
			numerator += P * outC;
			denominator += P * inC;
		} else if (z < 0) { // Íons negativos: invertido (ex.: Cl-)	
			numerator += P * inC;
			denominator += P * outC;
		}
	});

	return Math.log(numerator / denominator);
};

let calculate_goldman_potential = (ions) => {
	let first = calculate_first_part_goldman();
	let second = calculate_second_part_goldman(ions);
	return first * second * 1000; // para mV
};

let Vm = calculate_goldman_potential([
	{ permeabilidade: 1.0, valencia: +1, inside: 140, outside: 5.3 }, // K+
	{ permeabilidade: 0.04, valencia: +1, inside: 10, outside: 154 }, // Na+
	{ permeabilidade: 0.10, valencia: -1, inside: 12, outside: 119 }, // Cl-
]);

console.log("Vm =", Vm.toFixed(2), "mV");
```

Resultado:

```
Vm = -66.44 mV
```

<hr>

What would the resting potential of the cell be when it is bathed in depolarization medium at 37°C?

A) 0 mV
B) -25 mV
C) 25 mV
D) 50 mV

```js
const R = 8.314;
const T = 310;
const F = 96485;

let calculate_first_part_goldman = () => {
	return (R * T) / F;
};

// Íons em formato:
// [{ permeabilidade, valencia, inside, outside }, ...]
let calculate_second_part_goldman = (ions) => {
	let numerator = 0;
	let denominator = 0;

	ions.forEach((ion) => {
		const P = ion.permeabilidade;
		const inC = ion.inside;
		const outC = ion.outside;
		const z = ion.valencia;
	
		// Íons positivos: fora no numerador, dentro no denominador	
		if (z > 0) {
			numerator += P * outC;
			denominator += P * inC;
		} else if (z < 0) { // Íons negativos: invertido (ex.: Cl-)	
			numerator += P * inC;
			denominator += P * outC;
		}
	});

	return Math.log(numerator / denominator);
};

let calculate_goldman_potential = (ions) => {
	let first = calculate_first_part_goldman();
	let second = calculate_second_part_goldman(ions);
	return first * second * 1000; // para mV
};

let Vm = calculate_goldman_potential([
	{ permeabilidade: 1.0, valencia: +1, inside: 140, outside: 55 }, // K+
	{ permeabilidade: 0.04, valencia: +1, inside: 10, outside: 105 }, // Na+
	{ permeabilidade: 0.10, valencia: -1, inside: 12, outside: 119 }, // Cl-
]);

console.log("Vm =", Vm.toFixed(2), "mV");
```

Resultado:
```
Vm = -24.71 mV
```

<hr>

Hypokalemia and hyponatremia are the medical terms referring to low levels of potassium and sodium in the extracellular fluid, respectively. The former occurs in various conditions, including overmedication with certain antibiotics, while the latter has many causes including diseases of the kidney. Let's explore what effect, if any, each of these conditions would have on the membrane potential of a neuron.

What would happen to the resting potential if there were a lower than normal extracellular K+ concentration?

A) no change
B) [[depolarization]]
C) [[hyperpolarization]]

Right answer: C, meaning, the cell would become negative since K+ would start flowing outside ([[Diffusion]]) See more on: [[Nernst Potential]]

<hr>

What would happen to the resting potential if there were a lower than normal extracellular Na+ concentration?

A) no change
B) depolarization
C) hyperpolarization

Right answer: C, same explanation as above.

<hr>

Which would have a greater impact on the resting potential: lowering the extracellular Na+ concentration by 2 mM, or lowering extracellular K+ concentration by 2 mM?

A) Na+
B) K+
C) the effect would be equal

Right answer: B,
We could work through the calculation, but we can also intuitively arrive at the answer by considering 1) that potassium has a greater permeability at rest than sodium, and 2) the low extracellular potassium concentration means that lowering it by 2 mM has a greater fractional change than if we lowered the extracellular sodium concentration by 2 mM.

<hr>

Cells in the electric eel's electric organ have a larger-than-normal membrane potential, sitting at roughly -150 mV. How might a cell achieve a more negative resting potential? Indicate all that apply.

A) Higher extracellular K+ concentration
B) Lower extracellular K+ concentration
C) Higher intracellular K+ concentration
D) Lower intracellular K+ concentration

Right answer: B, C
Explanation
Looking at the GHK equation, we can see that increasing the intracellular K+ concentration and/or decreasing the extracellular K+ would cause the membrane potential to be hyperpolarized.
A cell becomes more negative inside when potassium ions have a stronger tendency to leave the cell, because each potassium ion that exits carries positive charge out, making the interior more negative. This outward drive increases when the outside contains very little potassium or when the inside contains a lot of potassium. Low extracellular potassium creates a stronger difference between inside and outside, encouraging potassium to exit, while high intracellular potassium creates crowding that also pushes potassium outward. In contrast, raising extracellular potassium or lowering intracellular potassium reduces the drive for potassium to leave, which makes the membrane potential less negative. Therefore, the conditions that make the resting potential more negative are lower extracellular potassium and higher intracellular potassium.

<hr>

True or false?: Larger neurons must expend more energy at rest.

A) True
B) False

Right answer: A
Larger neurons would have a greater surface area over which leakage channels can dissipate the resting potential, so in order to maintain that, more sodium-potassium pumps are needed to maintain the resting potential.

<hr>

A fictional neuron is permeable to two ions: Li+ and Mg2+. The table below describes the conditions for this neuron, which has a resting potential of -30 mV.

![[Pasted image 20251123225226.png]]

If the permeability of Mg2+ ions is tripled, how will this affect the resting potential?

A) The resting potential will be more positive.
B) The resting potential will be more negative.
C) The resting potential will not change significantly.

Right answer: A
Increasing the permeability of this ion will allow more Mg2+ to flow. Since Mg2+ has a more positive Nernst potential than the current resting potential, these Mg2+ ions will flow into the cell and cause the new resting potential to be more positive (close to its own Nernst potential).