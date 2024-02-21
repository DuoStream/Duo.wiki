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