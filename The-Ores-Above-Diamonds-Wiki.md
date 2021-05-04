[In Progress]
## Features

### Config
***

OAD has a config system so you can tamper with the values if you're not happy with the default balancing.

To access it directly, type **%appdata%** on the search bar and click on the folder that pops up. 

Then click **.minecraft**, and find the config folder.

The OAD config ( **ores_above_diamonds-{version-number}.toml** ) should be somewhere on the list. 

Click on it and change the values to your liking. 

**Almost all config changes need a full server and client restart.** 

You can also change the config in-game with the commands module if you have OP powers.
### Commands
***
The commands module was initially created so that server owners who don't have access to the config file can change the config in-game. 

Many server owners who use third-party platforms to host their servers might have this problem.

You pull up the commands by typing **/OAD help**. To see and change the config, use the syntax **/OAD config <config_option> <read / write> <value_to_write>.** 

When you're done, you can use **/OAD sync** to sync the config with everybody that is currently in the game so they know that the config has changed.

You should restart the server right after so the effects take place and when everybody joins back, both the client and server will have the updated values reproccessed.