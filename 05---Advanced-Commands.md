---**Advanced Commands**---

There are a number of functions that can help deal with unknown devices, these are the Generic Functions. These can add or remove items with minimal information, some as little as the keyword for the item type you want to remove. There are additional functions that can find information about a specific device in use such as the key required to remove it or other information that may be needed to add or remove them.

***

--**_ManipulateGenericDevice_** – this function can be used with any devices where all you know is the Device but not the DeviceRendered or the DeviceKeyword. This function is useful in that you can add or remove items from other mods without having to add that mod as a dependency so long as that item does not have the keyword zad_BlockGeneric.

Syntax:
**Libs.ManipulateGenericDevice(akActor, Device, EquiporUnequip, skipevents<uses false by default>)**
The function is pretty much identical to the standard ManipulateDevice function as it requires the same information to work except that it will go find the Rendered item and Keyword for it is. The downside to using this command is that it takes much longer to equip or unequip an item since it has to search for the information itself.

***

--**_ManipulateGenericDeviceByKeyword_** – this function is similar to the ManipulateGenericDevice except instead of knowing what the Device is all you need to know is the DeviceKeyword. The useful thing with this command is you can tell it to remove a particular type of item such as a belt or collar without having to know anything else about it. As with the ManipulateGenericDevice this will not work on items containing the zad_BlockGeneric keyword.

Syntax:
**Libs.ManipulateGenericDeviceByKeyword(akActor, DeviceKeyword, EquiporUnequip, skipevents<uses false by default>)**
As with the ManipulateGenericDevice function it will take time to work especially if using it on multiple devices at the same time.

***

--**_GetWornDevice_** – this function will find out what the currently equipped inventory Device item on a person is by the DeviceKeyword. Once you have the Device item you can use that information either in one of the other commands or to compare it to something else in your mod.
Syntax:
**Libs.GetWornDevice(akActor, DeviceKeyword)**
<need info on how to use>

--**_GetWornDeviceFuzzyMatch_** – this function is similar to the GetWornDevice except it looks for the keyword on a currently equipped DeviceRendered instead of the Device. This is useful as there are additional keywords on the DeviceRendered items that are not on the inventory Device.
Syntax:
**Libs.GetWornDeviceFuzzyMatch(akActor, DeviceKeyword)**
<need info on how to use>

***

--**_GetDeviceKey_** – with this function you can find out what key is required to open a particular Device so you can retrieve it if needed.
Syntax:
**Libs.GetDeviceKey(Device)**
<need info on how to use>

***

--**_GetDeviceKeyword_** – this function will give you the DeviceKeyword for a particular Device. With the information supplied you can use it in other functions or check to against something else in your mod.
Syntax:
**libs.GetDeviceKeyword(Device)**
<need info on how to use>

***

--**_GetRenderedDevice_** – this function will give you the DeviceRendered for a particular Device. With the information supplied you can use it in other functions or check to against something else in your mod.
Syntax:
**libs.GetRenderedDevice (Device)**
<need info on how to use>

***
--**_RegisterGenericDevice_**-- Registers a generic device to be used with [tag](https://github.com/DeviousDevices/Docs/wiki/Generic-item-tags) and random item searches. If you have any items to include, the registration is best done in your mods version update scripts. If your item has been registered before, registering it again will overwrite any old tags, so they can be changed if needed.


Usage:

`RegisterGenericDevice(Armor inventoryDevice, String tags)`

Params:

* `Armor inventoryDevice` - the inventory item to register
* `String tags` - comma separated list of tags to include with the item
***

--**_GetGenericDeviceByKeyword_**-- Returns a random device with the given keyword. The returned device can be from any mod that has registered its devices and the device is safe to manipulate with the generic functions.


Usage:

`GetGenericDeviceByKeyword(zad_DeviousBelt)` - Returns any generic chastity belt

***
--**_GetDeviceByTags_**-- Returns a random device with the given keyword and given [tags](https://github.com/DeviousDevices/Docs/wiki/Generic-item-tags).


Usage:

`GetDeviceByTags(Keyword kw, String tags, bool requireAll = true, String tagsToSuppress = "", bool fallBack = true)`
Returns `Armor` if item was found, or `none` if no items was found.

Params:
* `keyword kw` - keyword for the item type you want to fetch
* `String tags` - comma separated list of all the tags you want to search by
* `bool requireAll` - If true, all the tags in the previous param are require to be on the returned item. With false, only one tag of the given list is enough. Defaults to true.
* `String tagsToSuppress` - Comma separated list of tags you DO NOT want to appear on the returned item. Only one tag of these is enough to exclude the item.
* `bool fallBack` - If true, will return a completely random item with `GetGenericDeviceByKeyword` if the tag search fails to produce results. If false, will return none if tag search fails. Defaults to true.

Example usage:

`GetDeviceByTags(zad_DeviousGag, "ebonite,white", true, "panel")` - Fetches a gag with the tags "ebonite" and "white", requiring both tags to be on the item. Excludes gags with the tag "panel". FallBack defaults to true so if the user doesn't have any matching items (DDx isn't installed), will return a completely random item from the installed ones. If DDx is installed, will return either White ebonite ring or White ebonite ball gag.

***
--**_HasTag_**-- Checks if the given item has the given tag on it, returns true if the tag was found


Usage:

`HasTag(Armor device, String tag)` Return `true` if the given [tag](https://github.com/DeviousDevices/Docs/wiki/Generic-item-tags) was found on the item. `False` otherwise.

Params:
* `Armor device` - Inventory item to check for the tag
* `String tag` - Single tag as a string to check for

***
--**_HasTags_**-- Checks if the given item has the given tags on it, returns true or false.

Usage:
`HasTags(Armor item, String[] tags, bool requireAll = true)`

Params:
* `Armor item` - The inventory item to check for the tags
* `String[] tags` - String array of tags to check for, where each index is one tag.
* `bool requireAll` - If true, all the given tags need to be found on the item to return true. If false, only one found tag is enough to return true. Defaults to true.