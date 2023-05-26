Pinto! currently uses version 4.0 of .NET Framework<br>
This means that Pinto! runs on most operating systems (Windows XP+) (and on most unix platforms with the help of [Mono](https://www.mono-project.com/))

## Windows 7
To run Pinto! on Windows 7, make sure you have the [latest .NET Framework](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48v) installed

Then install update KB3140245 to add full SSL/TLS support (Pinto! can still work without it, but web-related functions will not work correctly)<br>
We currently are hosting the update for both [x86](https://github.com/PintoIM/Pinto/blob/main/Support/Windows%207%20x86%20KB3140245.msu) and [x64](https://github.com/PintoIM/Pinto/blob/main/Support/Windows%207%20x64%20KB3140245.msu) on our repository

After installing the update, import [the registry script](https://raw.githubusercontent.com/PintoIM/Pinto/main/Support/Enable%20all%20protocols%20(Windows%207%20ONLY).reg) that enables the latest SSL/TLS to work with WinHTTP<br>
⚠ THE SCRIPT IS PROVIDED AS IS, WE ARE NOT RESPONSIBLE FOR ANY DAMAGES CAUSED ⚠

After installing the update and importing the registry script, open "Internet Options" or inetcpl.cpl in the "Run" box, go to "Advanced", scroll down till you see "Use TLS", make sure to check all "Use TLS" options, it is recommended that you un-check all "Use SSL" options, as SSL is quite outdated and unsecure and might also be used instead of TLS

## Windows Vista and XP
Most web-related functions won't work on these versions of Windows, unless you use a proxy, ProxHTTPSProxy is a good one