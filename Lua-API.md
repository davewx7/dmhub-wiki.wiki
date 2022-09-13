DMHub's Lua API is a collection of interfaces that DMHub makes available to Lua mods.

## dmhub Interface

**dmhub.EvalGoblinScriptDeterministic((string) script, (table) symbols, (number) default, (string) description)**

This runs the GoblinScript given as the script parameter.

* **script** The GoblinScript to execute
* **symbols** The subject of the GoblinScript along with any additional fields.
* **default** The value that will be returned if the GoblinScript has an error or cannot be executed.
* **description** A description of the GoblinScript being run, used for debugging purposes.
* **return value** This function returns a number, which is the result of running the script. 

Examples:

* `dmhub.EvalGoblinScriptDeterministic("Wisdom Modifier + 2 * upcast", GenerateSymbols(castingCreature, { upcast = 4 }), 0, "Calculate healing for sample spell")`