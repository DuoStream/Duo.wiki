## Antivirus False-Positives
Duo performs several actions that Windows typically discourages.

Consequently, many antivirus programs quickly raise concerns and require manual exclusion rules for Duo to function properly.

Here's a list of activities undertaken by Duo that might trigger suspicion from your antivirus software:
- It adds selected local user accounts to the **Remote Desktop Users** group so they can be used as headless session logon accounts
- It patches **termsrv.dll** (in RAM) to enable the possibility of running multiple concurrent active terminal sessions
- It disables **Memory integrity** and patches **IddCx.dll** & **RdpIdd.dll** (in RAM) to enable the possibility of capturing uncompressed SwapChain frames from remote terminal sessions
- It initiates headless localhost RDP connections to prompt **termsrv.dll** to create new remote terminal sessions

## Only 4 gamepads are supported (across all sessions)
This is a [limitation of XInput](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput#multiple-controllers), which becomes especially apparent when mixed with multiple concurrent sessions because they share a common XInput device pool.