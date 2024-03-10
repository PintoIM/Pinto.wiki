Pinto! currently uses version 4.0 of .NET Framework<br>

This means that Pinto! runs on most operating systems (Windows XP+) (and on most unix platforms with the help of [Wine](https://www.winehq.org/))<br>
> [!WARNING]
> These versions of Windows have reached their end of life a long time ago, most minor issues related to them won't be resolved

## Windows 7
To run Pinto! on Windows 7, make sure you have the [latest .NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48v) installed

Then install update KB3140245 to add full SSL/TLS support (Pinto! can still work without it, but web-related functions will not work correctly)<br>
We currently are hosting the update for both [x86](https://github.com/PintoIM/Pinto/raw/main/Support/Windows%207%20x86%20KB3140245.msu) and [x64](https://github.com/PintoIM/Pinto/raw/main/Support/Windows%207%20x64%20KB3140245.msu) on our repository

After installing the update, import [the registry script](https://raw.githubusercontent.com/PintoIM/Pinto/main/Support/Enable%20all%20protocols%20(Windows%207%20ONLY).reg) that enables the latest SSL/TLS to work with WinHTTP<br>
> [!WARNING]
> THE SCRIPT IS PROVIDED AS IS, WE ARE NOT RESPONSIBLE FOR ANY DAMAGES CAUSED

After installing the update and importing the registry script, open "Internet Options" or inetcpl.cpl in the "Run" box, go to "Advanced", scroll down till you see "Use TLS", make sure to check all "Use TLS" options, it is recommended that you un-check all "Use SSL" options, as SSL is quite outdated and unsecure and might also be used instead of TLS

## Windows Vista/XP
To run Pinto! on Windows Vista or XP, make sure you have the latest .NET Framework:
- [Version 4.6 (Vista)](https://download.microsoft.com/download/C/3/A/C3A5200B-D33C-47E9-9D70-2F7C65DAAD94/NDP46-KB3045557-x86-x64-AllOS-ENU.exe) 
- [Version 4.0 (XP)](https://download.microsoft.com/download/9/5/A/95A9616B-7A37-4AF6-BC36-D6EA96C8DAAE/dotNetFx40_Full_x86_x64.exe)

> [!IMPORTANT]
> Windows XP needs update KB2468871 installed as well, we currently host the [x86 version of the update](https://github.com/PintoIM/Pinto/blob/main/Support/.NET%20Framework%20KB2468871%20x86.exe)

Most web-related functions won't work on these versions of Windows, unless you use a proxy, [ProxHTTPSProxy](https://github.com/PintoIM/Pinto/blob/main/Support/ProxHTTPSProxy.exe) is a good one and has been confirmed to work, more information on setup can be found [here](https://escargot.chat/services/messenger/forums/110002000195710/guide-using-proxhttpsproxy-on-windows-xp-vista-to-avoid-messenger-errors/)