# Set up the IC-7300MK2

Run an Ethernet cable from your router to the radio's **[LAN]** port, then work down this
list. Settings in **bold** are the ones that usually cause trouble.

| On the radio | Setting | Set to |
|---|---|---|
| `MENU » SET > Network` | DHCP | ON |
| | **Default Gateway** | your router's address, required even at home |
| `… Network > Remote Settings` | **Network Control** | ON (ships OFF) |
| | Control / Serial / Audio Port | 50001 / 50002 / 50003 |
| | Power OFF Setting | Standby/Shutdown, optional: lets you switch the radio on remotely |
| `… Remote Settings > Network User1` | ID | your choice; upper and lower case matter |
| | Password | 8 to 16 characters, no spaces or `\`, not all the same |
| | Administrator | YES |
| `MENU » SET > Connectors > MOD Input` | **DATA MOD** | LAN (ships USB) |
| | DATA OFF MOD | a choice that includes LAN, to talk in SSB from the Mac |
| `… Connectors > LAN AF/IF Output` | Output Select | AF |
| | **AF SQL** | OFF (Open) (ships ON) |
| `… Connectors > CI-V` | CI-V Transceive | ON |

**Now turn the radio off and on.** The network settings do nothing until you do.

Touch **QUICK MENU > IP Information** and note the IP address. In SpectraRemote, click
**Connect**, choose **IC-7300MK2**, and enter the address, port `50001`, and the user ID and
password you just made. **Find** beside the address fills it in for you. It helps to reserve that address in your router so it doesn't change.

## If it doesn't work

| What happens | Try |
|---|---|
| No connection | Network Control ON, gateway filled in, radio restarted |
| Login refused | Upper and lower case in the user ID |
| PTT works but no power in FT8 | DATA MOD to LAN |
| PTT works but no power in SSB | DATA OFF MOD to a choice with LAN |
| Received audio cuts in and out | AF SQL to OFF (Open) |
| Transmit audio too low or too high | Set the app's mic gain below clipping, then adjust LAN MOD Level on the radio. The radio's MIC GAIN has no effect here |
