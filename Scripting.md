Pinto! introduced scripting in version b1.2<br>
The scripting engine used is [CS-Script](https://www.cs-script.net/), albeit it's quite an old version so it works on .NET Framework 4.0<br>
This article will help you setup a development environment for writing scripts

⚠️ The Pinto! source code is pretty rough and un-documented, so writing complex scripts requires decent knowledge of C# and programming in general<br>
⚠️ Issues regarding questions about C# itself (not the Pinto! source code) will be closed

# Setup
We are using Notepad++ for writing scripts and this is what the guide will help you setup<br>
There are other alternative code editors supported by CS-Script but those are out of scope of this guide<br>
We are hosting an already configured and ready-to-go portable installation of Notepad++ on our Github, which you can download [here](https://github.com/PintoIM/Pinto/raw/main/Scripting/Notepad++%207.9.2%20x64%20CS-Script.zip)<br>
After downloading, **extract it** _**(DO NOT RUN IT IN YOUR ARCHIVE SOFTWARE)**_ and run `notepad++.exe` from the Notepad++ folder<br>
You should now be ready to write your first script

# Actually scripting
Now that you have your environment ready, it's time to script!<br>
You can find a script template [here](https://github.com/PintoIM/Pinto/blob/main/Scripting/Pinto!%20Script%20Template.cs)<br>

Here are some notes:
- Pinto! scripts are loaded from %appdata%\Pinto!\scripts
- The template script uses `//css_reference Pinto.exe` which expects that you have Pinto.exe, Pinto.pdb and Pinto.xml in the same directory as the script, so make sure to put those there _**so Intellisense works**_
- Auto Intellisense is broken, you must use Ctrl + Space when you want to get Intellisense
- After opening your script file, make sure to open the project panel and load it
![image](https://github.com/PintoIM/Pinto/assets/66838724/a747eb95-62ea-45f2-9ce6-dc42464049b7)
- It is recommended to download the Pinto! source code to better understand how Pinto! is structured and what features you have available

# IPintoScript
[IPintoScript](https://github.com/PintoIM/Pinto/blob/main/Pinto/General/IPintoScript.cs) is an interface that defines your script. Pinto! uses it to call certain events.<br>
If you don't implement it, Pinto! will try to force-cast it to the correct type if you have the required methods<br>
If Pinto! can't do that, your script will not load<br>


