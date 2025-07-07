## Minimum Host PC requirements
* Windows 10 21H2

## Recommended Host PC requirements
* Windows 11 23H2+

_Immediate display configuration, HDR and Sandbox support (Patreon-only) are only available on Windows 11 23H2+!_

## Quick Setup Instructions
1. Download Duo, either from [GitHub](https://github.com/DuoStream/Duo/releases/latest) or [Patreon](https://www.patreon.com/posts/duo-1-pc-users-89568993).
2. Should your browser give you a warning message, choose to **Keep the file anyway**.
3. Execute the downloaded file and follow the on-screen-instructions to finish installing it.
> ![Explorer screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/DuoExplorer.png)
4. Open the start menu, search for **Duo Manager** and execute it.
> ![Start Menu screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/DuoManagerStartMenu.png)
5. _Optional: Click on **Unlock Patreon Benefits** and follow the on-screen-instructions to unlock your Patreon benefits if you haven't done so yet._
> ![Unlock Benefits Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/UnlockPatreonBenefitsButton.png)
6. [Create your first instance](#creating-instances).
7. To make the initial set-up easier, toggle the instance's **Auto Start** setting.
> ![Start with service toggle screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/StartWithServiceToggle.png)
8. Click on the **Start** button in the left pane to start Duo.
> ![Start Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/StartButton.png)
9. Navigate to your instance via the left pane.
> ![Instance Navigation Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/InstanceNavigationButton.png)
10. Wait for the **Pair New Client** button to light up, and click on it.
> ![Pair New Client Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/PairNewClientButton.png)
11. Follow the on-screen-instructions to pair your Moonlight client.
> ![Pair Instructions screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/PairInstructions.png)

_At this point, your client is paired to your new instance, and you're ready to play games._

_If you're new to using Moonlight, now might be a good time to check their [Wiki](https://github.com/moonlight-stream/moonlight-docs/wiki) as well._

## Creating instances
1. Open the start menu, search for **Duo Manager** and execute it if you haven't already.
> ![Start Menu screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/DuoManagerStartMenu.png)
2. Click on the **New** button in the left pane and follow the on-screen-instructions to create a new instance.
> ![New Instance Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/NewInstanceButton.png)
3. Choose a local user account from the **User Name** list.
> ![User Name List screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/UserNameList.png)
4. Enter the chosen user's password into the **Password** text box.
> ![Password Box screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/PasswordBox.png)
5. _Optional: Adjust other instance parameters as needed._
> ![Instance Settings screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/InstanceSettings.png)

## Sandboxing instances
If you've enabled Patreon benefits on Windows 11 version 23H2 or later, you'll notice a new instance setting called **Run in Sandbox**.
> ![Run in Sandbox toggle screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/RunInSandboxToggle.png)

Enabling this option will fully isolate the instance from your host system by running it within the [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview).

This feature is particularly useful for dual-boxing certain games, enhancing gamepad isolation, or granting less tech-savvy friends access to a gaming environment without the risk of them inadvertently affecting your host system.

### Adjusting the amount of assigned RAM
The **Assigned RAM** can be changed to any value between 10% and 100% (memory overcommitment) under **Settings**.
> ![Assigned RAM slider screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/AssignedRAMSlider.png)

### Restarting GPUs on Sandbox Shutdown
Certain GPUs, especially muxed notebook GPUs, are prone to host monitor freezes upon Sandbox restarts.

By toggling the **Restart GPUs on Shutdown** setting you can work around this issue by forcing a host GPU reset after every Sandbox shutdown.
> ![Restart GPUs on Shutdown toggle screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/RestartGPUsOnShutdownToggle.png)

### Sharing folders
Additional folders can be shared with the Sandbox by clicking on the **Shared Folders** button under **Settings**.
> ![Manage Shared Folders Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/ManageSharedFoldersButton.png)

### Forwarding ports
Duo automatically forwards all the TCP and UDP ports it needs into the Sandbox.

If you need to forward additional ports, you can do so by clicking the **Forwarded Ports** button under **Settings**.
> ![Forward Ports Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/ManageForwardedPortsButton.png)

### Resetting the Sandbox
If you ever find yourself in a situation where the Sandbox becomes unreachable, as can be the case after a failed Windows Update, you can reset it by clicking the **Reset Sandbox** button under **Settings**.
> ![Reset Sandbox Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/ResetSandboxButton.png)

### Resetting the Zygote
The Zygote is the template which the Sandbox is based on.

It is, in essence, a snapshot of the Sandbox's operating system, which is created and cached during the very first Sandbox start to accelerate all future Sandbox (re-)generations.

In rare cases, for example after a badly timed unexpected host system shutdown, this image can corrupt, resulting in failed Sandbox starts.

Should you suspect a Zygote image corruption, you can reset it by clicking the **Reset Zygote** button under **Settings**, after which it will be implicitly re-generated upon the first attempted Sandbox start.
> ![Reset Zygote Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/ResetZygoteButton.png)

Average users will, most likely, never need this button.

## Using the Duo WebUI to start or stop instances
By default Duo's WebUI listens on port **38299**, but this port can be changed under **Settings**.

It is suggested to bookmark the WebUI link on a companion device of choice for easy remote starting & stopping of instances.

![WebUI screenshot](https://github.com/DuoStream/Duo/raw/main/Files/Wiki/Images/WebUI.png)

## Setting up HDR on the Steam Deck OLED
_HDR is only available on Windows 11 23H2 or newer, with enabled Patreon benefits!_

1. Ensure you've worked your way through the [Quick Setup Instructions](#quick-setup-instructions).
2. Install the latest [Moonlight Flatpak](https://flathub.org/apps/com.moonlight_stream.Moonlight) on your Steam Deck OLED.
3. Add Moonlight as a non-Steam game on your Steam Deck OLED.
4. Start Moonlight on your Steam Deck OLED in game mode, enable HDR in the settings, and pair it to your Duo instance.