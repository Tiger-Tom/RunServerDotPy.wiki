[↩ Back](https://github.com/Tiger-Tom/RunServerDotPy/wiki)

### ChatCommands
ChatCommands are commands that users can run by entering a certain character in the server's chat, by using a customizable prefix (the default is ";", set by ./RunServerDotPy/Config/chatCommandPrefix.conf (if you customize yours, just replace ";" with whatever you have set). There are 3 different "tiers" of ChatCommands:
1. [Regular ChatCommands](https://github.com/Tiger-Tom/RunServerDotPy/wiki/ChatCommands-(User-level)): These can be run by any user.  
2. [Admin/sudo ChatCommands](https://github.com/Tiger-Tom/RunServerDotPy/wiki/ChatCommands-(Sudo-level)): These ChatCommands can only be run by players listed in ./RunServerDotPy/Config/admins.conf (default directory), and will be prefixed with ";sudo " by default (the ";" will be replaced by the customized prefix)
3. [Root ChatCommands](https://github.com/Tiger-Tom/RunServerDotPy/wiki/ChatCommands-(Root-level)): These aren't even really ChatCommands, since you can't run them through chat at all, rather these have to be run through the server console. These commands will be prefixed with ";root " by default (the ";" will be replaced by the customized prefix)

If somebody attempts to run these without the necessary permissions, they will be kicked from the server (kicked, not banned).

***

The "help" ChatCommand is availiable for all levels - using the specific prefix of each level before the help command will give you help for that level. 
1. ;help
2. ;sudo help
3. ;root help

The arguments after help will be used to search through the help and display more in depth information. If no arguments are specified, then help will display a list of all commands, with basic information about syntax. 