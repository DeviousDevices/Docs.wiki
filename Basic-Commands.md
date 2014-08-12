**Basic Commands:**
There are 3 basic functions for adding and removing devices, 1 for standard items and 2 for custom ones. The various settings are explained in the glossary

**ManipulateDevice** – this function is used to add or remove a standard device and handles some of the settings automatically and will likely be the command you will use the most.
Syntax: 
**libs.ManipulateDevice(akActor, Device, EquiporUnequip, skipevents<uses false by default>)**
If you wanted to equip a padded belt on a target (property set as Wearer) it would look like this:
**Libs.ManipulateDevice(Wearer,  libs.beltpadded,  True,  False)**
By adding the libs. in front of the beltpadded we were able to use the armor property from the zadlibs script so you wouldn’t have to define it yourself. If you were to change the True to False the padded belt would be removed.

**EquipDevice** and **RemoveDevice** – these functions are used to equip or remove custom devices from someone. ManipulateDevice refers to these functions but will look up some of the information for you.
Syntax:
**Libs.EquipDevice(akActor,  Device,  DeviceRendered,  DeviceKeyword,  SkipEvents)**   or
**Libs.RemoveDevice(akActor,  Device,  DeviceRendered,  DeviceKeyword,  SkipEvents)**
Where the basic ManipulateDevice function could equip a device with just the Inventory Item as there are a number of things set up in Integration to allow the command to look up the required information, since these are more for custom items they have to be identified in the function. You will need to have the armor properties for the Device and DeviceRendered set up in your script so it will know what items it needs to add, make sure you have the proper Rendered item for the Device or it can cause problems. DeviceKeyword can still be called with libs.<DeviceKeyword> or you can set it up as a property just make sure the keyword used is for the same device type. On the SkipEvents setting unless you are removing an item and replacing it with the same type you should set this to false.


