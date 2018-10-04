The purpose of this Wiki is to document the commands and triggers meant relevant to the user, as opposed to those defined in MUSHclient world to be executed by the lua script or other non-first-tier aliases.

### Aliases:
As a general rule, functionality that can be enabled and/or disabled follows the basic syntax:

<alias_name>**on**: to enable a given functionality

<alias_name>**off**: to disable a given functionality

<alias_name>**status**: to query the status flag of the functionality

* **afillon, afilloff, afillstatus** - Attempts to autofill @drink with the water source for a given list of room names.
* **autostandon, autostandoff, autostandstatus** - Attempts to automatically stand up when you are sitting. **RISK:** It might lag you before recalling, or if you fail to stand, for example if someone has leaped you before. In pk you might trigger another bash on you.
* **autotrainon, autotrainoff, autotrainstatus** - Learn all when it sees a suitable master, per class.
* **Barb_train**: It seems a mix of auto functions for barbarians, from auto training to auto getting drunk. It makes some assumptions like keg is the water container, and firebreather would be the preferred alcohol choice. Need to refactor this a bit
 