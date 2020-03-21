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


## Configuration Flags

### activeServerSlot
Accepts: Emoji ID

Example: **!config set activeServerSlot <:ka:408397836066095104>**

Sets the emoji icon shown when a user is on the MPA list.
Currently only takes custom Emoji IDs. I am currently working on trying to get default emojis to work.
Additionally, the bot must be able to see/use the emoji otherwise it will break.

### inactiveServerSlot
Accepts: Emoji ID

Example: **!config set inactiveServerSlot <:ka:408397836066095104>**

Sets the emoji icon shown when no user is on the MPA list.
Currently only takes custom Emoji IDs. I am currently working on trying to get default emojis to work.
Additionally, the bot must be able to see/use the emoji otherwise it will break.


### mpaManagerRoles
Accepts: Role ID or Role mention (@role)

Example: **!config set mpaManagerRoles 428758763864850432** OR **!config set mpaManagerRoles @Manager Role**

Sets the role as a "manager". This allows the users to perform the following:
Start and remove MPAs
Add and remove custom users, as well as other users
Open or close mpas to the public

Unlike the default channel > server behavior, roles in the serverwide mpaManagerRoles flag will be granted manager access to all channels in the server.

### embedColor
Accepts: Hex color

Example: **!config set embedColor #00ddff**

Sets the color of the MPA list. You can find the hex color with a hex color picker tool.

### mpaBlock
Accepts: Number

Example: **!config set mpaBlock 222**

Setting this flag will set the mpa block number field on the MPA list to the number you set here.

### mpaExpirationEnabled
Accepts: true/false

Example: **!config set mpaExpirationEnabled true**

Setting this flag enables/disables the auto expiration feature, which automatically closes MPAs if nothing has happened to the MPA list after a certain period of time. By default this value is set to true, whether this is set or not. Set this flag to false if you want to disable auto expirations.

### mpaExpirationTime
Accepts: Number

Example: **!config set mpaExpirationTime 3500**

Sets the amount of time (in seconds) before the bot closes the mpa. Only works if mpaExpirationEnabled is set to true.

### mpaExpirationWarningTime (Coming soon)
Accepts: Number

Example: **!config set mpaExpirationWarningTime 60**

Sets the amount of time (in seconds) before the actual expiration time to send a warning message to the MPA list channel that the MPA will be closed if no action is taken.

### privateMpa
Accepts: true/false

Example: **!config set privateMpa true**

Set this flag to true to by default block users without a whitelisted role to join MPAs. The MPA can be opened with the **openmpa** without changing the configuration.

**Caution! If you set this flag to true without adding any whitelisted roles then no one will be able to join MPAs!**

### allowedMpaRoles
Accepts: Role

Example: **!config set mpaManagerRoles 428758763864850432** OR **!config set mpaManagerRoles @Manager Role**

List of roles that are whitelisted to join private MPAs. Can be an ID or a role mention. Note that users with administrator permissions will bypass this restriction.



## Default only configurations
These are only changeable by Bot owners, and is more of a reference guide for developers.

**BE VERY CAREFUL WHEN MODIFYING DEFAULT FLAGS. IT IS HIGHLY RECOMMENDED YOU UNDERSTAND THE SOURCE CODE OF THE BOT BEFORE TOUCHING THESE**

These flags are set on the default table only and are used for a variety of functions. Changing these can irreversibly break the bot if not handled correctly. These entries are manually entered into the DB and modifying these flags with the bot CAN and WILL break functionality.

### classIDs

List of class emojis used when someone adds themselves to the MPA with a class flag.

### heroClasses

List of classes that are considered hero classes, when these classes are specified as a main class they cannot have a subclasss.

### subbableHeroClasses

List of classes that cannot have a subclass when they are set as the main class, but they can be set as a subclass.