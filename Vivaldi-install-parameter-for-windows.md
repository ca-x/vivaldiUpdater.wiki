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


> the blow command line list take from https://forum.vivaldi.net/topic/84204/need-customized-installer/8

## Vivaldi-specific command line switches

SwitchParametersDescription

`--vivaldi-mini`

Tell the installer that it runs from the mini installer after decompression. This is set automatically unless one runs decompressed setup.exe explicitly.

`--vivaldi-install-dir=<folder name>`

Name of the folder to install Vivaldi into. The folder name should be quoted.

`--vivaldi-standalone`

Installs Vivaldi in standalone mode. The application and user data folder shares the same root folder. This option is ignored if –vivaldi-install-dir points to an existing installation as installation type is deduced from that.

`--vivaldi-update`

Launches the installer without presenting that installation setting dialog. Used for auto-update, and can be used for scripting the installation. Note that this shows the progress dialog and will show error messages as message boxes.

`--vivaldi-register-standalone`

Registers Vivaldi (adds/changes registry info) so that it is possible to set it as the default browser.

`--vivaldi-silent`

Suppresses all GUI like the installation settings dialog, progress bar and message boxes. This is a preferred option for automation scripts.

also a batch file
```cmd
@ECHO OFF
SET CURRENTVERSION=5.7.2921.53

for /f "tokens=*" %%a in ('wmic os get OSArchitecture ^| findstr 32') do set ARCH=32
for /f "tokens=*" %%a in ('wmic os get OSArchitecture ^| findstr 64') do set ARCH=64

SET VVPATH="C:\Program Files\Vivaldi"

if "%ARCH%" == "32" SET VVINST="Vivaldi.5.7.2921.53.exe"
if "%ARCH%" == "64" SET VVINST="Vivaldi.5.7.2921.53.x64.exe"
@ECHO ON
echo %ARCH% > C:\vivaldiinstall.txt
echo %VVPATH% >> C:\vivaldiinstall.txt
echo %VVINST% >> C:\vivaldiinstall.txt


if exist %VVPATH%\%CURRENTVERSION%.txt GOTO DONE
GOTO DOIT

:DOIT
net use j: \\dc-pa01.domain.local\softwaredeployment
rem uninstall
rem "%ProgramFiles%\Vivaldi\Application\5.7.2921.53\Installer\setup.exe" --uninstall --system-level --vivaldi --force-uninstall

start /wait j:\Vivaldi\%VVINST% --vivaldi-silent --do-not-launch-chrome --system-level
c:

net use j: /d /y
echo.done> %VVPATH%\%CURRENTVERSION%.txt
echo.done>> C:\vivaldiinstall.txt
echo start /wait j:\Vivaldi\%VVINST% --vivaldi --vivaldi-silent --do-not-launch-chrome --system-level >> C:\vivaldiinstall.txt
GOTO DONE

:DONE

exit

```
linux default commandline
> /usr/bin/vivaldi-stable --flag-switches-begin --flag-switches-end --save-page-as-mhtml

> for the updater ,we should use ` .\Vivaldi.6.7.3329.29.x64.exe --vivaldi-silent --do-not-launch-chrome --vivaldi-standalone  --vivaldi-install-dir="e:\vivaldi"` to install and delete the files `stp.viv`、`vivaldi.VisualElementsManifest.xml`and the dir `SetupMetrics`