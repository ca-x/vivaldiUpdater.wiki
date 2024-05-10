> the notes take from [forum vivaldi post](https://forum.vivaldi.net/topic/72031/scripted-installation-parameters)

I'm not sure if there has been any more progress on this since the original question, but I figured out some details for Vivaldi 5.5.2805.35 because I'm working on silent standalone installations for automated testing:

+ Installations can be made silent with `--vivaldi-silent --do-not-launch-chrome`
+ Installations can be in three modes:
  * Install for all users (`--system-level`)
  * Install per user (default, no argument added)
  * Install standalone (`--vivaldi-standalone`)
The installation directory can be specified with `--vivaldi-install-dir="C:\path\to\vivaldi"`

For the process hierarchy, the downloaded Vivaldi.*.exe installer does fork two child processes. Both children are setup.exe, extracted to the temporary ./CR_*.tmp/ sibling directory. The first execution is the installer wizard UI, and the second one is the installer logic that extracts Vivaldi to disk.

Luckily, the parent Vivaldi.*.exe does not actually exit before its children. Therefore, to wait for the entire installation to be done, all you have to do is wait for the parent process to exit. I did this with PowerShell's [Start-Process -Wait](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-5.1&WT.mc_id=ps-gethelp#-wait), and you can probably use Command Prompt's [start /wait](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/start#parameters) as well.

I figured out most of this by running the installer interactively, providing the options I wanted, installing, and then inspecting %TEMP%\vivaldi_installer.log. Not only does this show you the arguments passed to setup.exe (which you could also get using [Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon)), but it shows you error messages when required arguments are missing. For example, the original question's arguments do not include `--vivaldi-install-dir`, which triggers the helpful log error
```
[1011/154021.967:ERROR:vivaldi_setup_util.cc(491)] Vivaldi silent standalone install requires `--vivaldi-install-dir` option
```
All together, I am waiting for a silent, standalone installation with

```
Start-Process -FilePath .\Vivaldi.5.5.2805.35.x64.exe -ArgumentList @('--vivaldi-silent', '--vivaldi-standalone', '--vivaldi-install-dir="C:\Users\Administrator\Desktop\vivaldi"', '--do-not-launch-chrome') -Wait
```