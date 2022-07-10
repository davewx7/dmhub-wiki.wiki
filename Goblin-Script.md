## Overview

Certain fields within DMHub accept a **Goblin Script**. You can tell if a field is a Goblin Script field because it has a small goblin icon next to it.

![Goblin Scripts in action](https://cdn.discordapp.com/attachments/785947581331013632/995508827988434984/unknown.png)

Click on the goblin icon to find some information specific to that field.

A Goblin Script input may be given a very simple input. For instance, a simple number like the 1 for Target Count in the above picture. It is also common to have [[Dice Rolling]] in a Goblin Script, like the value for Damage. However, Goblin Scripts may also be more complex, calculating things like upcasting  rules and other criteria.

## What is a Goblin Script?

A Goblin Script is a simple formula. It is designed to be natural and readable. So you might enter something like `Proficiency Bonus + Dexterity Modifier + 3` and have it recognized, mirroring the kinds of formulas that many role playing source materials tend to use.

The purpose of a Goblin Script is always to **answer a question** that DMHub has when it is trying to automate a role play. The question might be "how many creatures can this spell target?" or "how much damage does this attack do?" or "can this creature be targeted by this spell?"

Note that Goblin Script cannot **do** anything. Its purpose is **only** to answer questions. DMHub may modify things as a result of Goblin Script's answer, but a Goblin Script formula is there just to answer questions and nothing else.

When DMHub uses a Goblin Script, the Goblin Script will always produce an answer, also known as a _result_. Different Goblin Scripts want different types of answers. Here are the three main types of answers that different Goblin Scripts want:

* A **true or false** answer. This is for cases where Goblin Script asks something like "is this creature affected by the spell?"
* A **dice roll**. This is for things like "how much damage does this attack do?"
* A **number**. This is for things like "how much armor class does this creature have?"

Note that any time a dice roll is wanted as an answer, it is okay for the Goblin Script to just answer with a simple number. However, if a number specifically is wanted, a dice roll won't be allowed. You cannot use a dice roll to calculate a creature's Proficiency Bonus, for instance. You should click on the goblin icon next to the Goblin Script to work out what kind of answer that Goblin Script should produce.