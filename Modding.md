## Overview

DMHub is designed to be moddable, allowing users to alter much of the user interface and content according to different game systems, expansions, and their preferences.

DMHub is modded using Lua, a popular language for modding which you may be familiar with from other products. We won't fully document Lua here -- you can read up on Lua at https://www.lua.org/pil/ if you need to learn it -- though you should find enough here to get started.

DMHub comes with a set of Lua scripts which control what character and monster sheets look like and what stats are stored for characters, among other things.

To start modding DMHub, you can get a copy of these scripts and modify any of them to your liking.

## Getting started

Create a new DMHub game that you are DM of. You have to be the DM of the game to create a mod for it. Click on the settings button and then the "MOD SETTINGS" button.

![](https://cdn.discordapp.com/attachments/776009018434519040/776009038605320192/unknown.png)

You can expect to see this modding dialog which indicates that no mod is in use for this game yet:

![](https://cdn.discordapp.com/attachments/776009018434519040/776009790907351060/unknown.png)

Press the Initialize Mod button to start modding your game. You will see something like this:

![](https://cdn.discordapp.com/attachments/776009018434519040/776010164317847552/unknown.png)

This means that copies of DMHub's default lua scripts have now been put in the "Mod Folder". Copy the Mod Folder path and navigate there using Windows Explorer and you should see a collection of DMHub's scripts which are now ready and waiting for you to start editing and do cool things with!

![](https://cdn.discordapp.com/attachments/776009018434519040/776010857594224640/unknown.png)

To edit these files, you need some kind of text editor to open them with. Some good options are Notepad++ and Sublime, if you don't already have one.

## Hello, world

Let's get you going with actually modifying some script. We are going to start by learning how to print a simple "Hello, world" message to the chat log. To do this, you can open up `main.lua` in your text editor. Add this code to the bottom of it:

```
dmhub.Log('Hello, world')
```

Now save the file and go back to DMHub. Close out the mod dialog and press F7 to re-run all the Lua. You should see this appear in the chat area:

![](https://cdn.discordapp.com/attachments/776009018434519040/776012431952183326/unknown.png)

Whenever you are developing mods, being able to log information like this is very useful, so keep it in the mind for future.

## A Starter Project -- Name Generation

You can do lots of things with DMHub's mod system, but to get started perhaps you would like to make a new **name generator**. Perhaps you would like to make names suitable for ugly orcs or devious goblins or noble Elves or enigmatic aliens.

Whatever the case, open up `name-generators.lua` and look inside. This file controls the name generators found on character sheets. This dropdown found at the top of the character sheet...

![](https://cdn.discordapp.com/attachments/776009018434519040/776013719078699018/unknown.png)

...is controlled by the contents of this file. Let's make a new generator we will call 'Test', add this to the bottom of the file:

```
NameGenerators.Test = {
	name = 'Test',

	--This is just data that we chose to include. Our test generator will combine a given name with a clan name to create a random name.
	givenName = { 'Olaf', 'Elisse', 'Urdu', 'Silias', 'Nilith', 'Ermu', 'Sula', 'Tarash' },
	clanName = { 'Ravenheart', 'Oakheart', 'Ironback', 'Mountbatten', 'Edgeback', 'Silvermane' },

	--This is the function which should return a string containing the name.
	generate = function(self)
		--Note that e.g. math.random(1, 5) produces a random number from 1 to 5. #self.givenName gives us the number of items in the givenName list.
		return self.givenName[math.random(1, #self.givenName)] .. ' ' .. self.clanName[math.random(1, #self.clanName)]
	end,
}
```

Save the file, and go to DMHub and press F7 to reload the mod. Then go to a character sheet and you should see your new Test name generator available:

![](https://cdn.discordapp.com/attachments/776009018434519040/776016600783912960/unknown.png)

Select this test generator and press Generate Name and you will see a name generated from this generator appear. You have made your first little mod to DMHub!