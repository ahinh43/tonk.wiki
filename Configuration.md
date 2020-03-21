# Configuration of Tonk

Tonk is very customizable, and has 2 (3 if you are running the bot yourself) customization layers that you can set up and personalize for your server. The layer goes as following:

Channel > Server  > Default

This means whatever configuration you set in the **Channel** will take over what is set in the **Server**, which then takes over what is set in the global **Default**.

Channel variables and server variables are modifiable by users who have the **Administrator** permission in their highest role. The default variable is only modifiable by the user defined as the bot owner in the config file.

Note that currently certain server variables such as MPA expiration is not supported, and while can be written, they will not be used at the moment. Support for server wide configurations like those are coming soon.


# How to use the configuration command
The configuration command is **!config <show/set/remove> <server/default(Optional)> <configurationflag> <configurationvalue> <channelID(Optional)>**

Where:
<show/set/remove> - Operations for the configuration. Show will display the currently set value (if set), set will write the configuration value into the flag, and remove will clear the flag if it is set. Operations are explained below.

<server/default> - Sets the configuration flag at the server or default level. Default only works if the user is configured as the owner of the bot in the configuration file. Dont use this option if you want to set config flag for the channel.

<configurationflag> - Name of the configuration flag that you want to set. You can find the flags down below.

<configurationvalue> - Value of the configuration flag to be set

<channelID> - Optional. Specify the channel ID if you want to configure a channel beside the one you ran this command on.


## Operations

### show

Shows the value of the configuration flag if it was set. Alternatively typing **!config show all** will show all flags and their values.

![](https://i.imgur.com/TdqN6Dr.png)

![](https://i.imgur.com/ZJuYxXe.png)



### set

Sets the value of the configuration. If the configuration flag does not exist there will be an error thrown.

![](https://i.imgur.com/N2SVQ5n.png)

By adding "server" after set and before the config flag you can set the value to apply to the whole server (as long as there isn't any channel configurations applied to that channel)

![](https://i.imgur.com/SSTrAUA.png)

## remove

Clears the flag from the channel or server. The bot will use the default values defined by the bot owner for any missing flags on the server.

![](https://i.imgur.com/oqBKZkF.png)

Note that if you are using the remove command for a role list (such as mpaManagerRoles or mpaAllowedRoles) you must specify a role ID or mention the role you want to remove. A flag to remove all roles in the list will be coming soon.
