Pinto! currently uses version 4.0 of .NET Framework, this is to allow support for as many operating systems as possible (this does come at the cost of hacky workarounds for some problems, most notably using Microsoft.Bcl packages that are unsupported)<br>

This means that Pinto! runs on most operating systems (Windows XP+) (and on most unix platforms with the help of [Wine](https://www.winehq.org/))<br>
NOTE: Some people might think that Pinto! should work fine under just Mono, and no, it doesn't, you **must** use wine with wine-mono installed (you are prompted to install it when creating a prefix, or can be installed with wine-tricks later)

⚠ These versions of Windows have reached their end of life a long time ago, most minor issues related to them won't be resolved

## Windows 7
To run Pinto! on Windows 7, make sure you have the [latest .NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48v) installed

Then install update KB3140245 to add full SSL/TLS support (Pinto! can still work without it, but web-related functions will not work correctly)<br>
We currently are hosting the update for both [x86](https://github.com/PintoIM/Pinto/raw/main/Support/Windows%207%20x86%20KB3140245.msu) and [x64](https://github.com/PintoIM/Pinto/raw/main/Support/Windows%207%20x64%20KB3140245.msu) on our repository

After installing the update, import [the registry script](https://raw.githubusercontent.com/PintoIM/Pinto/main/Support/Enable%20all%20protocols%20(Windows%207%20ONLY).reg) that enables the latest SSL/TLS to work with WinHTTP<br>
⚠ THE SCRIPT IS PROVIDED AS IS, WE ARE NOT RESPONSIBLE FOR ANY DAMAGES CAUSED ⚠

After installing the update and importing the registry script, open "Internet Options" or inetcpl.cpl in the "Run" box, go to "Advanced", scroll down till you see "Use TLS", make sure to check all "Use TLS" options, it is recommended that you un-check all "Use SSL" options, as SSL is quite outdated and unsecure and might also be used instead of TLS

## Windows Vista
To run Pinto! on Windows Vista, make sure you have the [latest .NET Framework](https://download.microsoft.com/download/C/3/A/C3A5200B-D33C-47E9-9D70-2F7C65DAAD94/NDP46-KB3045557-x86-x64-AllOS-ENU.exe) installed

Most web-related functions won't work on this version of Windows, unless you use a proxy, [ProxHTTPSProxy](https://github.com/PintoIM/Pinto/blob/main/Support/ProxHTTPSProxy.exe) is a good one and has been confirmed to work, more information on setup can be found [here](https://escargot.chat/services/messenger/forums/110002000195710/guide-using-proxhttpsproxy-on-windows-xp-vista-to-avoid-messenger-errors/)

## Windows XP
Pinto! has recently moved to .NET Framework 4.6 which is not officially supported by Microsoft on Windows XP, the last officially supported version is .NET Framework 4.0 which we don't support

There is a way to get .NET Framework 4.6 with [OneCore API](https://github.com/Skulltrail192/One-Core-API-Binaries), however we won't give any kind of support if you do this and also we won't provide any guide on how to get Pinto! running

⚠ WE ARE NOT RESPONSIBLE FOR ANY DAMAGES CAUSED BY USING ONECORE API ⚠