[↩ Back](https://github.com/Tiger-Tom/RunServerDotPy/wiki/ChatCommands) [🏠 Home](https://github.com/Tiger-Tom/RunServerDotPy/wiki)
### User-level ChatCommands  
The prefix of ChatCommands is, by default, ";". If you have an customized prefix, then you can just replace ";" with whatever prefix you chose.  
A set of [] brackets identifies a variable, a star (*) after the name indicates that the variable as optional.  
A set of {} brackets identifies a flag. Any amount of flags can be used, unless specified otherwise.  
A | pipe can be used to show an alternative to a command.  

***

;emoticons [page*]  
This command shows a list of emoticon pages. If optional [page] is specified, then the page of emoticons will be used. These emoticons can be customized - the default configuration directory is ./RunServerDotPy/Config/emoticons.conf.  

***

;size  
This command displays how large the server's world folder is.  

***

;speedtest  
This command runs an internet speed test and displays the results afterwards. The test is asynchronous, so it won't interfere with any ChatCommand parsing. This command can only be run once every 10 minutes - it will display how much time is left if you run it before the 10 minutes is up.  

***

;sysinfo | info  
This command shows a list of system information:  
1. CPU usage
2. Memory usage
3. Temperature (if availiable)
4. Disk usage (reads and writes) since last restart

***

;tps  
Show's the server's TPS (ticks per second) over a 10-second average. This command has a 2-minute cooldown, and you will be able to tell how much time is left if you run it before the 2 minutes is up.  

***

;uptime  
Shows how long the server has been online since the last restart, as well as how long the system has been online since the last power on.  

***

;wiki | github  
Shows a list of clickable links to RunServerDotPy's GitHub and wikipedia pages.