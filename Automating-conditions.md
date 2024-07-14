# Working with Condition Lab & Triggler

Currently you can automate conditions with module "Condition Lab & Triggler". Following you find macros that you can tie to your conditions to achieve the desired effect.

<details> 
 <summary> Blinded </summary>

 ```js

let actor = arguments[1]

let brawling = actor.system.skills.ref.brawling;
let melee = actor.system.skills.ref.melee;
let smallblades = actor.system.skills.ref.smallblades;
let staffspear = actor.system.skills.ref.staffspear;
let swordsmanship = actor.system.skills.ref.swordsmanship;

let archery = actor.system.skills.dex.archery;
let crossbow = actor.system.skills.dex.crossbow;

let dodge = actor.system.skills.ref.dodge;

let awareness = actor.system.skills.int.awareness;

if(brawling.modifiers.filter(mod => mod.id === "Blinded").length > 0) {
	brawling.modifiers = brawling.modifiers.filter(mod => mod.id !== "Blinded")
	melee.modifiers = melee.modifiers.filter(mod => mod.id !== "Blinded")
	smallblades.modifiers = smallblades.modifiers.filter(mod => mod.id !== "Blinded")
	staffspear.modifiers = staffspear.modifiers.filter(mod => mod.id !== "Blinded")
	swordsmanship.modifiers = swordsmanship.modifiers.filter(mod => mod.id !== "Blinded")
	archery.modifiers = archery.modifiers.filter(mod => mod.id !== "Blinded")
	crossbow.modifiers = crossbow.modifiers.filter(mod => mod.id !== "Blinded")
	dodge.modifiers = dodge.modifiers.filter(mod => mod.id !== "Blinded")
	awareness.modifiers = awareness.modifiers.filter(mod => mod.id !== "Blinded")
}
else {
	brawling.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	melee.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	smallblades.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	staffspear.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	swordsmanship.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	archery.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	crossbow.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	dodge.modifiers.push({id: "Blinded", name: "Blinded", value: "-3"})
	awareness.modifiers.push({id: "Blinded", name: "Blinded", value: "-5"})
}

let ref = 'system.skills.ref';
let dex = 'system.skills.dex';

actor.update({
	[`${ref}.brawling.modifiers`]: brawling.modifiers,
	[`${ref}.melee.modifiers`]: melee.modifiers,
	[`${ref}.smallblades.modifiers`]: smallblades.modifiers,
	[`${ref}.staffspear.modifiers`]: staffspear.modifiers,
	[`${ref}.swordsmanship.modifiers`]: swordsmanship.modifiers,
	[`${ref}.dodge.modifiers`]: dodge.modifiers,

	[`${dex}.archery.modifiers`]: archery.modifiers,
	[`${dex}.crossbow.modifiers`]: crossbow.modifiers,
	
	'system.skills.int.awareness.modifiers': awareness.modifiers
})

```
</details>

<details> 
 <summary> Freeze</summary>

 ```js

let actor = arguments[1]

let speed = actor.system.stats.spd
let reflex = actor.system.stats.ref

if(speed.modifiers.filter(mod => mod.id === "Freeze").length > 0) {
	speed.modifiers = speed.modifiers.filter(mod => mod.id !== "Freeze")
	reflex.modifiers = reflex.modifiers.filter(mod => mod.id !== "Freeze")
}
else {
	speed.modifiers.push({id: "Freeze", name: "Freeze", value: "-3"})
	reflex.modifiers.push({id: "Freeze", name: "Freeze", value: "-1"})
}

actor.update({'system.stats.spd.modifiers': speed.modifiers})
actor.update({'system.stats.ref.modifiers': reflex .modifiers})

```
</details>

<details> 
 <summary>Prone</summary>

 ```js

let actor = arguments[1]

let brawling = actor.system.skills.ref.brawling;
let melee = actor.system.skills.ref.melee;
let smallblades = actor.system.skills.ref.smallblades;
let staffspear = actor.system.skills.ref.staffspear;
let swordsmanship = actor.system.skills.ref.swordsmanship;

let archery = actor.system.skills.dex.archery;
let crossbow = actor.system.skills.dex.crossbow;

let dodge = actor.system.skills.ref.dodge;

if(brawling.modifiers.filter(mod => mod.id === "Prone").length > 0) {	
	brawling.modifiers = brawling.modifiers.filter(mod => mod.id !== "Prone")
	melee.modifiers = melee.modifiers.filter(mod => mod.id !== "Prone")
	smallblades.modifiers = smallblades.modifiers.filter(mod => mod.id !== "Prone")
	staffspear.modifiers = staffspear.modifiers.filter(mod => mod.id !== "Prone")
	swordsmanship.modifiers = swordsmanship.modifiers.filter(mod => mod.id !== "Prone")
	archery.modifiers = archery.modifiers.filter(mod => mod.id !== "Prone")
	crossbow.modifiers = crossbow.modifiers.filter(mod => mod.id !== "Prone")
	dodge.modifiers = dodge.modifiers.filter(mod => mod.id !== "Prone")
}
else {
	brawling.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	melee.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	smallblades.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	staffspear.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	swordsmanship.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	archery.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	crossbow.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
	dodge.modifiers.push({id: "Prone", name: "Prone", value: "-2"})
}

let ref = 'system.skills.ref';
let dex = 'system.skills.dex';

actor.update({
	[`${ref}.brawling.modifiers`]: brawling.modifiers,
	[`${ref}.melee.modifiers`]: melee.modifiers,
	[`${ref}.smallblades.modifiers`]: smallblades.modifiers,
	[`${ref}.staffspear.modifiers`]: staffspear.modifiers,
	[`${ref}.swordsmanship.modifiers`]: swordsmanship.modifiers,
	[`${ref}.dodge.modifiers`]: dodge.modifiers,

	[`${dex}.archery.modifiers`]: archery.modifiers,
	[`${dex}.crossbow.modifiers`]: crossbow.modifiers
})

```
</details>

<details> 
 <summary>Staggered</summary>

 ```js

let actor = arguments[1]

let brawling = actor.system.skills.ref.brawling;
let melee = actor.system.skills.ref.melee;
let smallblades = actor.system.skills.ref.smallblades;
let staffspear = actor.system.skills.ref.staffspear;
let swordsmanship = actor.system.skills.ref.swordsmanship;

let archery = actor.system.skills.dex.archery;
let crossbow = actor.system.skills.dex.crossbow;

let dodge = actor.system.skills.ref.dodge;

if(brawling.modifiers.filter(mod => mod.id === "Staggered").length > 0) {
	brawling.modifiers = brawling.modifiers.filter(mod => mod.id !== "Staggered")
	melee.modifiers = melee.modifiers.filter(mod => mod.id !== "Staggered")
	smallblades.modifiers = smallblades.modifiers.filter(mod => mod.id !== "Staggered")
	staffspear.modifiers = staffspear.modifiers.filter(mod => mod.id !== "Staggered")
	swordsmanship.modifiers = swordsmanship.modifiers.filter(mod => mod.id !== "Staggered")
	archery.modifiers = archery.modifiers.filter(mod => mod.id !== "Staggered")
	crossbow.modifiers = crossbow.modifiers.filter(mod => mod.id !== "Staggered")
	dodge.modifiers = dodge.modifiers.filter(mod => mod.id !== "Staggered")
}
else {
	brawling.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	melee.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	smallblades.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	staffspear.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	swordsmanship.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	archery.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	crossbow.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
	dodge.modifiers.push({id: "Staggered", name: "Staggered", value: "-2"})
}

let ref = 'system.skills.ref';
let dex = 'system.skills.dex';

actor.update({
	[`${ref}.brawling.modifiers`]: brawling.modifiers,
	[`${ref}.melee.modifiers`]: melee.modifiers,
	[`${ref}.smallblades.modifiers`]: smallblades.modifiers,
	[`${ref}.staffspear.modifiers`]: staffspear.modifiers,
	[`${ref}.swordsmanship.modifiers`]: swordsmanship.modifiers,
	[`${ref}.dodge.modifiers`]: dodge.modifiers,

	[`${dex}.archery.modifiers`]: archery.modifiers,
	[`${dex}.crossbow.modifiers`]: crossbow.modifiers
})

```
</details>