## My instance won't start
This can happen for a multitude of reasons.

See the following list for some of the most common causes.

### Memory integrity is enabled
Duo patches **RdpIdd.dll** & **IddCx.dll** inside **WUDFHost.exe** to enable image capture in remote sessions, but WUDFHost.exe is considered a high-security process by Windows, and as such, is protected from out-of-process patching when **Memory integrity** is enabled.

To disable **Memory integrity**, follow these steps:
1. Open the start menu, search for **Core isolation**, and click on it.
2. Toggle **Memory integrity** from **On** to **Off**.
3. Reboot your computer.

### The chosen user's password is wrong or has expired
This is by far the most common cause and easily remedied by resetting the user's password and correcting it in **Duo Manager**.

### The chosen user is linked to a Microsoft account
User accounts that have been linked to a Microsoft account tend to fail Network Level Authentication requests.

Because of this, it is recommended to use a separate, dedicated, local user account for your Duo instance.

To create one, follow these steps:
1. Open the start menu, search for **Command Prompt**, right-click it, and click on **Run as administrator**.
2. Execute the following commands, substituting **username** and **password** with your own values:
```
net user "username" "password" /add /passwordchg:no
net localgroup administrators "username" /add
```

Once done, update your instance's **User Name** and **Password** in **Duo Manager**.

### Your RdpWrap.ini is outdated
This can occur after Windows Update makes changes to **termsrv.dll**.

You can verify that this is the cause of your problem by checking your system's **Application Event Log** for **termsrv.dll**-related error messages.

This issue usually solves itself as Duo's **RdpWrap.ini auto-update system** updates the local copy of **RdpWrap.ini** on a regular basis.

### A group policy is forcing XDDM drivers for remote sessions
Duo captures all of its video data via a custom WDDM driver.

If a group policy forces XDDM drivers, that means Duo's monitor driver will never be able to load properly.

To solve this issue, find the offending group policy and alter it to fit Duo's requirements.

## My instance's display doesn't match my Moonlight settings
This is a known remote display driver limitation on Windows 10, leaving you with two options:

* You can either upgrade to Windows 11 23H2, which doesn't have this issue.
* Or connect to your instance's Desktop via Moonlight, open the start menu, and **Sign Out** of your user profile.

Doing so will restart the your instance, and its remote display driver, which, in turn, will apply your new display settings when it re-initializes.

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
7. Right-click the start menu, click on **Installed apps**, uninstall the **ViGEm Bus Driver**, and reboot your computer.
8. Download a fresh copy of [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/download/v1.22.0/ViGEmBus_1.22.0_x64_x86_arm64.exe), install it, and reboot your computer.