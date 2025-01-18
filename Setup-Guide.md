## Minimum Host PC requirements
* Windows 10 21H2

## Recommended Host PC requirements
* Windows 11 23H2+

_Immediate display configuration, HDR and Sandbox support (Patreon-only) are only available on Windows 11 23H2+!_

## Quick Setup Instructions
1. _Optional: Download and install [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/download/v1.22.0/ViGEmBus_1.22.0_x64_x86_arm64.exe) for gamepad support._
2. Download either the [GitHub](https://github.com/DuoStream/Duo/raw/main/Duo.exe) or [Patreon](https://www.patreon.com/posts/duo-1-pc-users-89568993) version of Duo.
3. Should your browser give you a warning message, choose to **Keep the file anyway**.
4. Execute the downloaded file and follow the on-screen-instructions to finish installing it.
5. After the setup finished, wait a minute for Windows' feature installer to catch up, then reboot your computer.
6. Open the start menu, search for **Duo Manager**, execute it, and [create your first instance](#creating-instances).
7. For the initial set-up, make sure to toggle the instance's **Auto Start** setting.
7. Click on the green play button to start Duo.
8. Open Moonlight on your client device and wait for your instance to become visible.
9. In **Duo Manager**, click on the instance's **Open Web User Interface** button to open it in your default browser, then follow the on-screen instructions to set up and log into it.
10. On your client device, tap your instance's icon in Moonlight to pair with it. You'll be given a 4-digit PIN, which you'll need in the next step.
11. In your instance's **Web Admin Panel**, click on the **PIN** button, enter the 4-digit PIN from the previous step, then press the Enter key to confirm your input.

_At this point, your client is paired to your new instance, and you're ready to play games._

_If you're new to using Moonlight, now might be a good time to check their [Wiki](https://github.com/moonlight-stream/moonlight-docs/wiki) as well._

## Creating instances
1. Open the start menu, search for **Duo Manager** and execute it if you haven't already.
2. Click the green plus button.
3. Enter a name for your instance and press the Enter key to confirm it.
4. Choose a local user account from the **User Name** list.
5. Enter the chosen user's password into the **Password** text box.
6. _Optional: Adjust other instance parameters as needed._

## Sandboxing instances
If you're using the Patreon build of Duo on Windows 11 version 23H2 or later, you'll notice a new instance setting called **Run in Sandbox**.

Enabling this option will fully isolate the instance from your host system by running it within the [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview).

This feature is particularly useful for dual-boxing certain games, enhancing gamepad isolation, or allowing less tech-savvy friends to access a gaming environment without the risk of them inadvertently affecting your host system.

By default, the instance user's Steam library, Epic Games library, and home folder will be accessible, allowing you to transfer documents and save games between the Sandbox and the host system without the need for duplicated files.

Additional folders can be shared with the Sandbox by explicitly adding them via the **Shared Folders** option in **Global Settings**.

You can also adjust the amount of **Assigned RAM** for the Sandbox there.

For further customization, you can place a PowerShell script named **customize.ps1** in **C:\Program Files\Duo\assets\sandbox** which will get executed during Sandbox initialization.

Sandboxed instances will, by default, reset on shutdown, unless the global **Persistent Storage** setting has been toggled on.

This setting is experimental and can result in loss of data after certain Windows Updates.

## Using the Duo WebUI to start or stop instances
By default Duo's WebUI listens on port **38299**, but this port can be changed in **Duo Manager's Global Settings**.

It is suggested to bookmark the WebUI link on a companion device of choice for easy remote starting & stopping of instances.

![WebUI screenshot](https://github.com/DuoStream/Duo/raw/main/Files/Wiki/Images/WebUI.png)

## Setting up HDR on the Steam Deck OLED
_HDR is only available on Windows 11 23H2 or newer, running the Patreon build of Duo!_

1. Install the latest [Moonlight Flatpak](https://flathub.org/apps/com.moonlight_stream.Moonlight) on your Steam Deck OLED.
2. Add Moonlight as a non-Steam game on your Steam Deck OLED.
3. If you haven't already, [create a new instance](#creating-instances) in Duo Manager with a minimum luminance of 0 nits, a full-frame maximum luminance of 1000 nits, and a maximum luminance of 1000 nits, then restart Duo.
4. Start Moonlight on your Steam Deck OLED in game mode, enable HDR in the settings, and pair it to your Duo instance by entering the pairing PIN via its Sunshine web admin panel.