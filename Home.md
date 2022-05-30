## <img src="https://i.imgur.com/Jhj2yH9.png" width="25" height="25" alt="chickadee logo"/> Mika's Directional
![feather icon](https://i.imgur.com/9tXLfzR.png)Version: v1.0<br/>
![feather icon](https://i.imgur.com/9tXLfzR.png)Tested Minecraft versions: 1.18<br/><br/>
Available on [Spigot](https://www.spigotmc.org/resources/102009/). Documentation can be viewed [here](https://mikalooloo.bitbucket.io/0/).<br /><br />
Questions? Comments? Concerns? Check out this plugin's page on [my website](https://mikalooloo.github.io/#/minecraft/plugins/0).
***
<br/>![Overview](https://i.imgur.com/SSLVjly.png)<br/><br/>
Mika's Directional adds a customizable action bar that includes your coordinates and facing direction.

<img src="https://i.imgur.com/eqiF1il.png" width="728" height="200" alt="Action bar example"/>

<br/>Customizations include:<br/>
![feather icon](https://i.imgur.com/9tXLfzR.png)Enabling or disabling the coordinates/facing direction<br/>
![feather icon](https://i.imgur.com/9tXLfzR.png)Changing the color of the labels/values<br/>
![feather icon](https://i.imgur.com/9tXLfzR.png)Optional permissions to customize/reload the config​<br/><br/>

<img src="https://i.imgur.com/EG3svsG.png" width="728" height="200" alt="Non-default action bar example"/><br/><br/>

![How to Use](https://i.imgur.com/rtXcs4Q.png)<br/>

![feather icon](https://i.imgur.com/9tXLfzR.png)**USING COMMANDS**<br/>

<img src="https://i.imgur.com/x9ouUiF.png" width="728" height="200" alt="Tab complete command example"/><br/>

To view the commands available to you, use:<br/>
`/md`<br/>
To enable or disable a feature, use:<br/>
`/md toggle [coords/direction/both]`<br/>
To change the color of the labels or the values, use:<br/>
`/md setColor [labels/values] [named color/hex code]`<br/>
To reload the config, use:<br/>
`/md reload`<br/><br/>

![feather icon](https://i.imgur.com/9tXLfzR.png)**USING CONFIG**<br/>

Defaults for your players can be set using the config file!<br/>
After running your server with this plugin once, the config file will have been automatically generated in /plugins/MikaDirectional/.<br/>
Upon starting up the server, any edits made to the config file will be used. If the server is still running while changes are made, use /md reload to refresh the config file.<br/><br/>

![feather icon](https://i.imgur.com/9tXLfzR.png)**USING PERMISSIONS**<br/>

By default, all players may customize the appearance of their action bar through /md toggle and /md setColor.<br/>

However, this can be changed by altering the config:<br/>
> NeedUserPerms: <s>false</s> true<br/>

Then, players will need the MikaDirectional.User permission to use /md, /md toggle, and /md setColor.<br/>

By default, only opped players may reload the config through /md reload.<br/>

However, this can be changed by altering the config:<br/>
> NeedReloadPerms: <s>true</s> false<br/>

Then, players will no longer need to be opped or have the MikaDirectional.Reload permission to use /md reload.<br/><br/>

![Support](https://i.imgur.com/4c39BQl.png)<br/>

![feather icon](https://i.imgur.com/9tXLfzR.png) **Questions? Comments? Concerns?**<br/>
Report bugs through [GitHub Issues](https://github.com/mikalooloo/MikaDirectional/issues).<br/>
Feel free to contact me through [my website](https://mikalooloo.github.io/).<br/>

![feather icon](https://i.imgur.com/9tXLfzR.png) **Usage of bStats**<br/>
Mika's Directional uses bStats, a free and open source website that collects data related to the usage of this plugin. You can disable bStats for your server by editing the file at /plugins/bStats/config.yml.<br/>
Learn more about bStats and what data is collected [here](https://bstats.org/getting-started).<br/>

![feather icon](https://i.imgur.com/9tXLfzR.png) **Appreciate free and open source Minecraft plugins?**<br/>
Feel free to tip me through Ko-fi!<br/><br/>
![https://ko-fi.com/mikalooloo](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)