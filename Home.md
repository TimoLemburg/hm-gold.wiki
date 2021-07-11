# Welcome to the HM-Gold

HM-Gold is a module for the [HârnMaster 3 system](https://foundryvtt.com/packages/hm3) package by ToastyGM for [Foundry Virtual Tabletop](https://foundryvtt.com). The module adds support for HârnMaster Gold from [Keléstia Productions](https://www.kelestia.com) to the system.

## Current Status
The module is under development and can already be used to add functionality to the HM3 system package, but there are still a lot of things that need to be done.

### What has already been done
* Basic Data
 * Skills and Ritual Invocations are available (all Skills and Invocations from HMG Player Edition)
 * Armour Data is available (all Armour pieces from HMG Player Edition), Armour Data Layout has been modified for HMGs additional Impact Aspects
 * Weapon Data is available (all Weapons & Shields from HMG Player Edition), Weapon Data Layout has been modified for HMGs additional Impact Aspects, Secondary Hand Modified, Strength Required etc.
   * Shields currently have their special Defence Class only added as a note, full support will follow

* Character Sheet
  * Default Skills for HMG will be added when creating a new Character (actor) 

### What has to be done:
* Shek P'Var Skills and Spells must be added
* Psionic Talents must be added

* Weapon Data:
  * Fields from HMG are not locked in the module compendium 
  * Shield Defence Class needs to by fully implemented
  * Modifier just be changed from positive to negative (wrongly entered) 

* Character Sheet
  * Ritual Invocation EML currently subtracts 5x the Invocation Circles (HM3 Religion 12), but HMG is keeping the original ML
  * Physical Penalty calculation
  * Combat Tab must be modified for HMG Combat Rules and Weapon Layouts
    * Mod = Primary Hand Mod; Add Secondary Hand Mod
    * Should the Mod be automatically subtracted? If weapon is wielded two handed it does not apply...
    * AML/DML is not ML + Attack/Defence Class, because Attack/Defence Class Bonus results in comparing Attacker Attack Class and Defender Defence Class. 
    * Automate Combat again
  * Gear 
    * Capacity Calculation must be modified for HMG

