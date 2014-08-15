This page describes a number of ways that one can extend the scripting of Devious Devices, to create completely new / custom device effects. If you're looking for more basic information, see the [Creating a new device](Creating-a-new-device) page.

`zadEquipScript.psc` forms the basis of all device logic. The devices are designed in an [Object Oriented](http://en.wikipedia.org/wiki/Object-oriented_programming) manner, in order to assist Modders in extending, and customizing their behavior.

To get started, you will need to create a new script, first decide upon the type of device you wish to create. A list of relevant scripts follows:

Device Type | Script | Notes
--- | --- | ---
Chastity Belts| zadBeltScript.psc 
Plugs| zadPlugScript.psc
Bras| zadBraScript.psc
Collars| zadCollarScript.psc
Cuffs (Arms)| zadRestraintArmsScript.psc
Cuffs(Legs)| zadRestraintLegsScript.psc
Gags| zadGagScript.psc | Includes Enchantments
Harness (Chastity Belt)| zadBodyHarnessBeltScript.psc
Harness (Non-Chastity)| zadBodyHarnessScript.psc
Blindfolds| zadBlindfoldScript.psc
Nipple Piercings| zadPiercingNippleScript.psc
Vaginal Piercings| zadPiercingVaginalScript.psc
Armbinders | zadArmbinderScript.psc | [Armbinder Scripting](Armbinder-Scripting)
(Anything Else) | zadEquipScript.psc | The base script

Once you have selected a base device type, create a new script extending that type. Example:

```php
ScriptName myCustomCollar extends zadCollarScript
zadLibs Property libs Auto

Function OnEquippedPre(actor akActor, bool silent=false)
	if !silent
		libs.NotifyActor(GetMessageName(akActor)+" equipped my custom collar!", akActor, true)
	EndIf
EndFunction

```

In this case, if an actor were about to equip your collar, the above message would be displayed. There are many such functions that can be extended, to customize your device's behavior to your liking.

***
