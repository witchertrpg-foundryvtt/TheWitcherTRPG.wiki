# Verbal Combat

## Examples:

* Looking at the current verbal combat config: `CONFIG.WITCHER.verbalCombat`

* Changing the damage code of an attack `CONFIG.WITCHER.verbalCombat.EmpatheticAttacks.Appeal.baseDmg = '2d10'`

### Adding a new entry 
```
CONFIG.WITCHER.verbalCombat.Defences.ResistMagic = {
	name: "Resist Magic",
	skill: CONFIG.WITCHER.skillMap.resistmagic,
	baseDmg: '1d6',
	dmgStat: CONFIG.WITCHER.statMap.will,
	effect: "You must use this defense against mind-affecting magic, such as the axii sign."
 }
```
Before            |  After
:-------------------------:|:-------------------------:
<img src="https://github.com/Stexinator/TheWitcherTRPG/assets/69796777/ee227b46-e4cf-4f50-b764-c8a8f3a75b75" alt="drawing" width="300"/> | <img src="https://github.com/Stexinator/TheWitcherTRPG/assets/69796777/cbc37c95-8c1f-4ebd-81c9-e68d521bbd3b" alt="drawing" width="300"/>



