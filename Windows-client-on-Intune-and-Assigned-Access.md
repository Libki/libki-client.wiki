# Windows client on Intune and Assigned Access

This page covers running the Libki Windows client on Windows 11 devices that are Microsoft Entra joined only (no on-premises Active Directory, no hybrid join), managed with Microsoft Intune, and locked down with Assigned Access. Intune calls the Assigned Access restricted user experience "Multi-App Kiosk". Patrons authenticate through Libki, not through Windows.

This is a community-tested configuration, not an officially supported one. Libki ships no Intune or Assigned Access integration; everything below is the standard client plus standard Microsoft tooling. The most complete write-up of a working deployment is from Aberdeenshire Libraries, who run Libki on Autopilot provisioned, Intune managed devices with the multi-app kiosk profile:

* [Custom Libki helper app for Autopilot kiosk](https://github.com/Libki/libki-server/discussions/313) (libki-server discussion #313): silent install, custom helper, scheduled task launch, location derived from the hostname
* [Required settings to allow the time remaining toast in an Intune kiosk](https://github.com/Libki/libki-server/discussions/327) (libki-server discussion #327): the registry fix for notifications blocked by the kiosk template

Read both before designing the kiosk profile.

**Minimum versions:** client 2.4.0 and server 5.4.0 (release tag `r26.08.02` or later). The installer's command line parameters and the on-screen timer described below do not exist in older clients. Client and server are released together and must be kept at matching versions.

## How the Windows client behaves

The kiosk profile has to allow everything the client runs, so it helps to know the sequence:

1. On launch, `libkiclient.exe` runs `taskkill /f /im explorer.exe` and starts `windows\on_startup.exe`, then shows the login window full screen and always on top.
2. `on_startup.exe`, `on_login.exe` and `on_logout.exe` are compiled AutoHotkey helpers in the `windows` folder of the install directory. They hide or show the taskbar, Start button and desktop icons, and they try to write registry values under `HKLM` (which needs administrative rights and fails harmlessly for a standard user). They shell out to `cmd.exe` and `regedit.exe` for some of this.
3. On a successful patron login the client starts `C:\Windows\explorer.exe` itself, runs `windows\on_login.exe`, and runs the optional `run_on_login` program and `scriptlogin` script.
4. At the end of a session the client runs `taskkill /f /im explorer.exe`, `windows\on_logout.exe`, the optional `scriptlogout` script, and then the configured `logoutAction`: `reboot` runs `shutdown -r -f -t 0`, `logout` runs `shutdown -l -f`, and `no_action` just redisplays the login window.
5. The client has no guard against being started twice. Start it exactly one way (see below).
6. Libki cannot block Ctrl+Alt+Del, Task Manager or the Windows key on its own. Under Assigned Access the kiosk policies do that for you.

All settings live in `C:\ProgramData\Libki\Libki Kiosk Management System.ini`. See [[Libki client installation|libki-client-installation]] for the keys.

## Choosing a lockdown method

| Method | Windows 11 editions | Notes |
| --- | --- | --- |
| Assigned Access restricted user experience (Intune Multi-App Kiosk) | Pro, Enterprise, Education, IoT Enterprise | Gives you an application allow list (AppLocker rules are generated from it), a tailored Start menu and taskbar, and a managed auto sign-in account. Recommended starting point. |
| Shell Launcher with Libki as the custom shell | Enterprise, Education, IoT Enterprise | Equivalent to the installer's "shell replacement" startup mode, which is how Libki was originally designed to lock the login screen. Provides no application restrictions by itself; pair it with AppLocker or Intune application control policies. Fallback if the kiosk profile fights the client. |
| No OS lockdown (Run key only) | Any | The pre-Intune way of running Libki. Not recommended for cloud-only managed devices, since nothing stops a patron from opening another program before or around the client. |

Do not combine Shell Launcher with an Assigned Access profile; Microsoft does not support both on one device.

## Windows account and automatic sign-in

Use the Assigned Access `AutoLogonAccount`. Assigned Access creates and manages a local standard user that signs in automatically after every restart, and it works on Entra joined devices with no on-premises AD. Patrons never see a Windows sign-in screen; the Libki login window is the only login they see.

* Keep the kiosk account a standard user. Libki does not need administrative rights, and Microsoft does not support assigning a restricted user experience profile to an administrator.
* Do not use an Entra user account as the kiosk sign-in. It has to be excluded from Conditional Access and MFA (otherwise the device cannot sign in at all), it stores credentials on the device, and it gains nothing when Libki handles patron authentication.
* On Entra joined devices, local accounts are hidden on the sign-in screen by default. That only matters for staff maintenance; sign in with an Entra administrator account for that.

Example `Configs` section:

```xml
<Configs>
  <Config>
    <AutoLogonAccount rs5:DisplayName="Library kiosk" />
    <DefaultProfile Id="{YOUR-PROFILE-GUID}" />
  </Config>
</Configs>
```

## Assigned Access profile

### Allowed apps

The profile generates AppLocker rules from the allowed apps list, so anything not listed will not run. On 64-bit Windows the installer puts the client in `C:\Program Files (x86)\Libki`.

```xml
<AllAppsList>
  <AllowedApps>
    <App DesktopAppPath="%ProgramFiles(x86)%\Libki\libkiclient.exe" rs5:AutoLaunch="true" />
    <App DesktopAppPath="%ProgramFiles(x86)%\Libki\LibkiPrintDialog.exe" />
    <App DesktopAppPath="%ProgramFiles(x86)%\Libki\windows\on_startup.exe" />
    <App DesktopAppPath="%ProgramFiles(x86)%\Libki\windows\on_login.exe" />
    <App DesktopAppPath="%ProgramFiles(x86)%\Libki\windows\on_logout.exe" />
    <App DesktopAppPath="%windir%\explorer.exe" />
    <App DesktopAppPath="%windir%\System32\taskkill.exe" />
    <App DesktopAppPath="%windir%\System32\shutdown.exe" />
    <!-- Add the browser and any other programs patrons may use -->
    <App DesktopAppPath="%ProgramFiles(x86)%\Microsoft\Edge\Application\msedge.exe" />
  </AllowedApps>
</AllAppsList>
```

What each entry is for:

* `libkiclient.exe`: the client. `rs5:AutoLaunch="true"` starts it when the kiosk account signs in. Only one app in a profile can auto launch.
* `LibkiPrintDialog.exe`: only needed if you use Libki print management.
* `on_startup.exe`, `on_login.exe`, `on_logout.exe`: the helpers described above.
* `explorer.exe`: the client starts it after a patron logs in, and the kiosk profile needs it for the restricted desktop anyway.
* `taskkill.exe`: the client uses it to close Explorer while the login window is showing and at the end of a session.
* `shutdown.exe`: needed for `logoutAction=reboot` and `logoutAction=logout`.

`cmd.exe` and `regedit.exe` are used only by the helpers, for actions that either need administrative rights or that the client also performs itself. Allowing `cmd.exe` lets patrons run batch files, for example from a USB stick, so most sites will not want it in the list. Without them the stock helpers can show AutoHotkey "failed to launch" errors. Your options are:

* allow `cmd.exe` and `regedit.exe` anyway and keep the stock helpers, or
* remove or rename the three helper executables in a post-install step. The client ignores their absence. Under Assigned Access the kiosk policies already cover what the helpers do (taskbar, Start, Task Manager, shortcut keys), or
* replace them with your own helper, which is what Aberdeenshire did. Their AutoIt source is attached to discussion #313.

### Start menu and taskbar

Windows 11 multi-app kiosk signs in to a full screen Start menu rather than an empty desktop, and it has been reported to cover the Libki login window even though the window is set always on top. Make sure `taskkill.exe` is allowed so the client can close Explorer while it waits for a login, and test the login screen specifically after any change to the profile. If the Start menu still wins, the helper in discussion #313 handles the window ordering.

Configure `v5:StartPins` and the taskbar for the patron session as you would for any multi-app kiosk; Libki does not need anything pinned.

### Time remaining notifications

The client tells the patron how much time is left through Windows notifications (toasts). The Intune multi-app kiosk template suppresses them for the kiosk account. Two ways around it:

* Use the persistent on-screen timer instead. With client 2.4 and server 5.4, enable **Show time remaining in splash or tray** under **Client Behavior Settings** on the server. The older per-client equivalent is `showTimeRemainingInSplash=1` in the `[node]` section of the ini.
* Re-enable notifications for the kiosk account with the registry keys in discussion #327. That thread includes an Intune-delivered PowerShell script and scheduled task that applies them at every sign-in.

### Ctrl+Alt+Del, Task Manager and shortcut keys

Rely on the policy settings Assigned Access applies to the restricted user experience, and on Intune policies, rather than on Libki. See Microsoft's [Assigned Access policy settings](https://learn.microsoft.com/en-us/windows/configuration/assigned-access/policy-settings).

## Deploying the client with Intune

The installer is built with Inno Setup, so it packages as an ordinary Win32 app (`.intunewin`) installed in the system context.

**Install command** (all wizard questions are available as parameters since client 2.4; see [[Libki client installation|libki-client-installation]] for the full list):

```
Libki_Client_Installer.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /scheme="https" /host="libki.example.org" /port="443" /location="Main library" /startupmode="none" /rebootaction="reboot" /password="unlock-password"
```

* `/startupmode="none"` because Assigned Access auto launches the client. `normal` would also register an `HKLM` Run key and you would get two copies; `shell` is for Shell Launcher style setups only.
* Leave `/nodename` out and the client registers under the computer name, so one package serves every device.
* `/password` is the client unlock password (entered with an empty username to close the client when the server is unreachable). The installer stores its MD5 hash.
* `/location` is per site. Either build one package per branch, or install with a placeholder and set it from the hostname in a post-install script, which is what Aberdeenshire does. For example, with device names like `KH-MAIN-01`:

```powershell
$ini  = "$env:ProgramData\Libki\Libki Kiosk Management System.ini"
$site = ($env:COMPUTERNAME -split '-')[1]
(Get-Content $ini) -replace '^location=.*', "location=`"$site`"" | Set-Content $ini -Encoding UTF8
```

**Uninstall command:**

```
"%ProgramFiles(x86)%\Libki\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

**Detection rule:** file `%ProgramFiles(x86)%\Libki\libkiclient.exe` exists, with a version check if you want upgrades to re-detect.

Any other ini setting (labels, inactivity timeouts, `run_on_login`, `scriptlogout`, printers) can be managed with an Intune PowerShell script or a remediation that edits the ini. Save the file as UTF-8 if it contains non-ASCII characters.

## Clearing patron data between sessions

Libki does not clear browser sessions or user data itself. It gives you the hooks:

* `logoutAction` ends every session with a reboot or a Windows log-off.
* `scriptlogin` and `scriptlogout` run any script you like when a patron logs in or out. Whatever interpreter the script uses (`cmd.exe`, `powershell.exe`) must be in the allowed apps list.

What to pair them with:

* The most robust option, and what most Libki sites do, is `logoutAction=reboot` with a reboot-to-restore product such as Deep Freeze or Reboot Restore Rx. Every patron gets a clean machine and nothing has to be allowed for cleanup scripts.
* Without a restore product, push browser policies from Intune (Edge `ClearBrowsingDataOnExit`, or force private browsing with Edge `InPrivateModeAvailability=2` or Chrome `IncognitoModeAvailability=2`) and use `scriptlogout` to close the browser and delete its profile folder before the next login.
* Note that the Assigned Access auto-logon account is a persistent local profile. `logoutAction=logout` signs the account out and Windows immediately signs it back in, so a log-off on its own clears nothing.

## Checklist

1. Server upgraded to 5.4.0 or later, reachable from the kiosks over HTTPS.
2. Client 2.4.0 or later packaged as a Win32 app with `/startupmode="none"`.
3. Assigned Access profile: Libki executables, `explorer.exe`, `taskkill.exe`, `shutdown.exe` and the patron applications in the allowed apps list; `rs5:AutoLaunch="true"` on `libkiclient.exe`; `AutoLogonAccount` in `Configs`.
4. Decided what to do about the helper executables (allow `cmd.exe` and `regedit.exe`, remove them, or replace them).
5. Time remaining shown by the on-screen timer or notifications re-enabled.
6. `logoutAction` plus a restore product or a cleanup script tested end to end, including a patron who closes the browser themselves.
7. Login screen tested after every profile change: the Libki window must be on top and Explorer closed while it waits.

## Reporting back

If you run this configuration, please add what you learned to the discussions linked above or open an issue on this repository. Known gaps worth confirming: whether the stock helpers are needed at all under Assigned Access, and the cleanest way to keep the full screen Start menu from covering the login window.

## References

* Microsoft: [Assigned Access overview](https://learn.microsoft.com/en-us/windows/configuration/assigned-access/overview), [configuration file reference](https://learn.microsoft.com/en-us/windows/configuration/assigned-access/configuration-file), [Shell Launcher](https://learn.microsoft.com/en-us/windows/configuration/shell-launcher/)
* Microsoft: [Users can't sign in to Windows if a multi-app kiosk profile is assigned](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-configuration/users-cannot-logon-windows-multi-app-kiosk) (Conditional Access and MFA)
* Libki: [client installation and installer parameters](https://github.com/Libki/libki-client/wiki/libki-client-installation), [manual](https://manual.libki.org)
* Libki: [discussion #313](https://github.com/Libki/libki-server/discussions/313), [discussion #327](https://github.com/Libki/libki-server/discussions/327), [client issue #127](https://github.com/Libki/libki-client/issues/127)
