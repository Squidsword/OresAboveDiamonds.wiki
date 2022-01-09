[Work In Progress]

Thanks for trying out the mod! There's a list of basic information about the amethyst and black opal on the homepage at https://www.curseforge.com/minecraft/mc-mods/ores-above-diamonds that should be sufficient for most users.

# Other Features

### Achievements

There are some achievements in OAD that you can get naturally by progressing. Good luck finding them!

(Final achievement hint: Equip all of the strongest tools and armor in the game at once)

### [1.16+ Only - Netherite Opal]

You can combine **black opal gear** with a **netherite ingot** to give it a small power buff and allow it to survive in lava!
![netherite opal sword](https://i.imgur.com/oFlWRHd.png)

### Chest Loot
[Currently not available for 1.17+ (OAD versions 7.0.x+)]
For every chest you can find diamonds in, you can find amethysts and black opals too at a reduced rate. Yes, you can even find entire black opal and amethyst tools if the chest has a chance to find diamond tools. I didn't make it that common of course, though.


### Ore Tooltips

Hovering over an ore gives tooltips on its spawn stats. You can do this in creative mode, JEI, or if you get an ore with silk touch.

![ore tooltips 1](https://i.imgur.com/LmuoVxI.png)

### Armor strength

How much stronger the armor is than diamond depends on how much damage you are taking each time you get hit. Here is a Desmos graph that compares the strengths of all three armors (the x-axis represents damage per hit): https://www.desmos.com/calculator/6d2l77hwkl

### Config

OAD has a config system so you can tamper with the values if you're not happy with the default balancing.

To access it directly, type **%appdata%** on the search bar and click on the folder that pops up. 

Then click **.minecraft**, and find the **config folder**.

The OAD config ( **ores_above_diamonds-{version-number}-{config-version}.toml** ) should be somewhere on the list. 

Open it and change the values to your liking. 

**Almost all config changes need a full server and client restart.** 

If you've never opened a .toml file or other non .txt files before, it could show up as a blank piece of paper and Windows can get confused on how to open it. **You can actually just open these files with Notepad** or another text editor of your liking like Sublime or Notepad++. Try to open it and when it prompts you to select a program that can open it, click Notepad if you can find it and if you can't find it click more apps and it should be there there. If you still can't find it, click "Look for another app on this PC" and click anywhere on the bar near the top directly to the left of the search bar. You should be able to edit the folder path now. Paste in "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Accessories", then press enter, then click on Notepad, and then press open. It should open and Windows will remember what choice you selected for all future .toml files.

[Currently not available for 1.17+ (OAD versions 7.0.x+)]
You can also change the config in-game with the commands module if you have operator (op) perms.

#### Infinite Durability
You make any toolset or armorset have infinite durability by setting the durability in the config to -1 (or really just any value <= 0).

### Commands
[Currently not available for 1.17+ (OAD versions 7.0.x+)]
The commands module was initially created so that server owners who don't have access to the config file can change the config in-game. 

Many server owners who use third-party platforms to host their servers do not have direct access to the config folder or its files.

You can pull up the commands by typing **/OAD help**. To see and change the config, use the syntax **/OAD config <config_option> <read / write> <value_to_write>.** 

When you're done, you can use **/OAD sync** to sync the config with everybody that is currently in the game so they know that the config has changed.

You should restart the server right after so the effects take place and when everybody joins back, both the client and server will have the updated values reprocessed.

NOTE: This commands module could be very buggy. When I initially made it, I hardcoded all the commands so now it's pretty hard to maintain.

### Smithing Table Enchantment Transfers

For a smooth experience, you can directly transfer all enchantments from a lower-tier material to a higher-tier material.
There are 4 tiers of materials:
1. Diamond
2. Amethyst
3. Black Opal
4. Netherite Opal

In order to transfer your enchantments from a diamond tool to an amethyst tool, put the diamond tool in the first slot and the amethyst tool in the second slot. You can then further upgrade this amethyst tool to a black opal tool, and then finally into a netherite opal tool using a netherite ingot.

![diamond -> amethyst 1](https://i.imgur.com/zEUDm7p.png)
![diamond -> amethyst 2](https://i.imgur.com/8kUPnaI.png)

**Netherite gear works too but behaves differently.**

You can only upgrade **netherite gear** to **netherite opal gear** by combining it with a **black opal gear**.

![netherite -> netherite opal 1](https://i.imgur.com/NsY2QEk.png)
![netherite -> netherite opal 2](https://i.imgur.com/igKWeRM.png)

You can also skip materials if you already found an even higher tier of material:

![diamond -> black opal](https://i.imgur.com/HLuJ74t.png)

**You can also transfer enchantments for armors too!**
