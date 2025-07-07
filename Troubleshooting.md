## My instance won't start
This can happen for a multitude of reasons.

See the following list for some of the most common causes.

### The chosen user has no password assigned
Duo doesn't support password-less user accounts.

This is a hard requirement of **Network Level Authentication**.

### The chosen user's password doesn't satisfy the local password policy
The chosen user's password must comply with the host computer's local [password policy](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/password-policy).

### The chosen user's password is wrong or has expired
This is by far the most common cause and easily remedied by resetting the user's password and correcting it in **Duo Manager**.

### The chosen user is linked to a Microsoft account
User accounts that have been linked to a Microsoft account tend to fail **Network Level Authentication** requests.

Because of this, it is recommended, but not required, to use a separate, dedicated, local user account for your Duo instance.

To create one, follow these steps:
1. Open the start menu, search for **Command Prompt**, right-click it, and click on **Run as administrator**.
2. Execute the following commands, substituting **username** and **password** with your own values:
```
net user "username" "password" /add /passwordchg:no
net localgroup administrators "username" /add
```

Once done, update your instance's **User Name** and **Password** in **Duo Manager**.

### NTLM has been disabled
Duo doesn't support authentication via Kerberos.

### A group policy is forcing XDDM drivers for remote sessions
Duo captures all of its video data via a custom WDDM driver.

If a group policy forces XDDM drivers, that means Duo's monitor driver will never be able to load properly.

To solve this issue, find the offending group policy and alter it to fit Duo's requirements.

### The graphic card drivers are broken
Outdated or corrupted graphic card drivers can cause a range of adapter or encoder related errors that can prevent instances from firing up.

### The instance is sandboxed and this is the first start of the Sandbox
On the first start of the Sandbox Duo might need a considerable amount of time to initialize the Sandbox image.

How long depends on your internet connectivity, CPU core speed, available RAM, etc.

## My instance's display doesn't match my Moonlight settings
This is a known remote display driver limitation on Windows 10, leaving you with two options:

* You can either upgrade to Windows 11 23H2+, which doesn't have this issue.
* Or connect to your instance's Desktop via Moonlight, open the start menu, and **Sign Out** of your user profile.

Doing so will restart your instance, and its remote display driver, which, in turn, will apply your new display settings when it re-initializes.

## Some of my games don't run in full-screen mode
According to Microsoft MSDN this is intentional behavior for DirectX applications inside remote sessions, leaving us with three options:
* Run the game in borderless windowed mode (if available).
* Run the game in exclusive full-screen mode by translating DirectX to Vulkan via [DXVK](https://github.com/doitsujin/dxvk).
* Run the game in windowed mode and use [Borderless Gaming](https://github.com/Codeusa/Borderless-Gaming) to remove the window frame.

## Gamepad input affects all instances
This issue is usually caused by a faulty ViGEmBus installation.

To fix it, follow these steps:
1. Open the start menu, search for **Device Manager**, and execute it.
2. Unfold the **System devices** node by clicking on the small arrow to the left of it.
3. Right-click the **Nefarius Virtual Gamepad Emulation Bus** node and click on **Uninstall device**.
4. Tick the **Attempt to remove the driver for this device** checkbox.
5. Click the **Uninstall** button.
6. Repeat steps 3-5 until all instances of **Nefarius Virtual Gamepad Emulation Bus** are gone.
7. Right-click the start menu, click on **Installed apps**, uninstall the **ViGEm Bus Driver**, if present, and reboot your computer.
8. Restart the Duo service, which will re-install ViGEmBus for you.

## Steamworks doesn't work
This is a known limitation of **Steam isolation**, see [Known Issues](https://github.com/DuoStream/Duo/wiki/Known-Issues#steamworks-doesnt-work) for more information.

## Steam Input doesn't work (including Big Picture Mode navigation)
This is a known limitation of **Steam isolation**, see see [Known Issues](https://github.com/DuoStream/Duo/wiki/Known-Issues#steam-input-doesnt-work-including-big-picture-mode-navigation) for more information.

## My sandboxed instances don't show up in Moonlight
Sunshine and Moonlight find each other via mDNS, a protocol that can't be routed beyond subnet boundaries.

This means that sandboxed instances need to be manually added to Moonlight to get picked up properly:

1. Open **Duo Manager**.
> ![Duo Manager Start Menu screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/DuoManagerStartMenu.png)
2. Navigate to your instance.
> ![Instance Navigation Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/InstanceNavigationButton.png)
3. Click on your instance's **Pair New Client** button.
> ![Pair New Client Button screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/PairNewClientButton.png)
4. Follow the on-screen instructions to pair with your sandboxed instance.
> ![Pair Instructions screenshot](https://raw.githubusercontent.com/DuoStream/Duo/main/Files/Wiki/Images/PairInstructions.png)