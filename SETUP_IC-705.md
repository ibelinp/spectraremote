# Set up the IC-705

The radio joins your Wi-Fi like a phone does. Work down this list. Settings in **bold** are
the ones that usually cause trouble.

| On the radio | Setting | Set to |
|---|---|---|
| `MENU » SET > WLAN Set` | WLAN | OFF, so you can change the next item |
| | Connection Type | Station (Connect to Network) |
| | WLAN | ON |
| `… WLAN Set > Connection Settings (Station)` | Access Point | your network; **2.4 GHz only** |
| | Password | your Wi-Fi password, then touch Connect |
| | DHCP | ON |
| | **Default Gateway** | your router's address, required even at home |
| `… WLAN Set > Remote Settings` | **Network Control** | ON (ships OFF) |
| | Control / Serial / Audio Port | 50001 / 50002 / 50003 |
| `… Remote Settings > Network User1` | ID | your choice; upper and lower case matter |
| | Password | 8 to 16 characters, not all the same |
| | Administrator | YES |
| `MENU » SET > Connectors > MOD Input` | **DATA MOD** | WLAN (ships USB) |
| | DATA OFF MOD | MIC |
| `… Connectors > WLAN AF/IF Output` | Output Select | AF |
| | **AF SQL** | OFF (Open) (ships ON) |
| `… Connectors > CI-V` | CI-V Transceive | ON |

Older firmware has no Connection Type item.

**Now turn the radio off and on.** Find its address in your router's list of devices. In
SpectraRemote, click **Connect**, choose **IC-705**, and enter the address, port `50001`, and
the user ID and password you just made. **Find** beside the address fills it in for you. It helps to reserve that address in your router so it
doesn't change.

**To talk from the Mac, turn DATA on.** With these settings, DATA on uses the Mac's
microphone and DATA off uses the radio's own.

## If it doesn't work

| What happens | Try |
|---|---|
| Your Wi-Fi isn't listed | It may be 5 GHz only; the radio needs 2.4 GHz |
| No connection | Network Control ON, radio restarted, address still the same |
| Login refused | Upper and lower case in the user ID |
| PTT works but no audio goes out | DATA on, and DATA MOD to WLAN |
| Received audio cuts in and out | AF SQL to OFF (Open) |
| Transmit audio breaks up | Dropped Wi-Fi packets. Move the radio closer to the access point, or raise the TX buffer in Connect |

## Trying Escher

Escher is digital voice for FM channels, on 10 m and up. Both stations need the same
number; this is Escher 1.

1. Tune to a clear FM simplex frequency. The app's 2 m button lands on 144.174, which is for
   FT8, so move away from there first.
2. Click **ESCHER**. The app sets the radio's mode for you.
3. Press PTT, wait for **TALK**, then speak.
4. Click **ESCHER** again to go back to the mode you were in.

WLAN MOD Level, in the radio's MOD Input menu, sets how strongly you modulate. Lower it if the
other station says you sound distorted.

Escher goes through the radio's normal FM audio here, so it needs a much stronger signal than
it does with a software-defined radio. [Why](README.md#escher).
