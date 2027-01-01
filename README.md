# SpectraRemote

<img src="images/icon.png" width="120" align="right" alt="SpectraRemote icon">

**Your Icom, on your Mac, from anywhere in the house.**

by Pieter Ibelings (N4IP)

SpectraRemote runs an IC-7300MK2, IC-705, IC-7610 or IC-7760 over your home network. You get the
radio's live spectrum and waterfall, its controls, and its audio both ways. FT8, JS8,
APRS, SSTV and digital voice are built in, so there are no virtual audio cables to set up and
no second program to run.

I wrote it because my radio is in one part of the house and I'm usually in another.

![SpectraRemote on 20 meters with RADE on, through an IC-7300MK2](images/main.png)

## [Download for Mac](https://github.com/ibelinp/spectraremote/releases/latest/download/SpectraRemote.dmg)

Open the DMG and drag SpectraRemote to Applications. This is a beta: it's what I use
every day, and it still has rough edges.

Each version works for 180 days, so old betas don't linger. The days left are shown at
the top of the window, and the latest version is on this page. Updating keeps your settings.

**You need**

- a Mac with Apple silicon (M1 or later) and macOS 14 or later
- an **IC-7300MK2**, **IC-7610** or **IC-7760** on Ethernet, or an **IC-705** on Wi-Fi

**About the IC-705 and Wi-Fi:** Wi-Fi is the IC-705's only network connection, so some packets
get dropped on the way. You may hear short gaps, and your transmit audio can break up, which is most
noticeable in digital voice. The app asks for lost packets again, but it can't save them all. Keep the radio
close to your Wi-Fi access point, and raise the TX buffer in Connect if it still breaks up.
The IC-7300MK2, IC-7610 and IC-7760 use a cable, so they don't have this problem.

The original IC-7300 has no network port, so it won't work. Neither will a USB cable.

## Set up the radio

The radio ships with network control turned off. The app shows you what to change the first
time you open it, and the same steps are here:

- [IC-7300MK2 setup](SETUP_IC-7300MK2.md)
- [IC-705 setup](SETUP_IC-705.md)
- IC-7610 and IC-7760: the steps are in the app. On the IC-7760 the cable goes to the RF deck's
  [LAN] port, not the controller.

On the IC-7610 and IC-7760 the app checks the radio's transmit audio settings when it connects
(LAN MOD Level, DATA OFF MOD and DATA1 MOD) and says if one would keep your audio off the air.
On the IC-7610 it shows the main receiver's scope.

It takes about ten minutes, once. When it's done, click **Find** beside the address in
SpectraRemote: it looks for Icom radios on your network and names them, so you don't have to
look up the address.

## What it does

- **Tune by eye.** Click or scroll on the spectrum or waterfall. With **AUTO** on, the levels set
  themselves: the spectrum stays on the screen and the noise stays dark.
- **Run the radio.** Bands, modes, filters, split, power, tuner and meters on one screen.
  Right-click a filter button for every width the radio offers.
- **Shape the filter.** SHIFT and WIDTH slide and narrow the passband while you listen, and
  **CENTER** puts it back. In USB and LSB, SHIFT shows the centre of what you hear in Hz, and
  WIDTH reaches the widest filter, so you can set the passband without the FIL buttons.
- **Talk** with your Mac's microphone.
- **Work [FT8](#ft8) and JS8** without another program, by hand or with the FT8 robot.
- **Use [APRS](#aprs)** on 2 meters with the IC-705: a map, weather, beacons and messages.
- **See where the band is open**, worked out from the FT8 stations you hear.
- **Talk in digital voice:** [RADE V1 and V2, Mondrian 1, NORA V1 and V2, PACE, and Escher 1](#digital-voice), with
  nothing else to install.
- **Send and receive SSTV pictures.**
- **Record** what you hear as a WAV file.
- **Read and send CW** with a [decoder that copies every station in the passband](#cw) at once.
- **Read what people say** in [live captions](#captions), translated into your language if you like.
- **Identify** with one click, in Morse or [drawn on the waterfall](#the-id-buttons).
- **Connect other programs** through the [Bridge](#bridge): WSJT-X, loggers and anything that
  speaks Hamlib's rigctld.

## FT8

Pick a band from the menu at the top of the FT8 panel and SpectraRemote tunes to its FT8
frequency in USB-D, from 160 to 6 meters. Your own transmissions show in red in the list.

Every contact goes into the log, with its date and time in UTC, and into an ADIF file you can
import into QRZ, LoTW or your logbook. When a station answers with a report and never sends its
grid, the grid heard from it earlier, usually in its CQ, goes into the log. The **ADIF** button shows the file in Finder.

**Robot.** Turn on **Robot** and SpectraRemote calls CQ, answers the strongest station that
calls you, completes the contact, logs it and calls CQ again. Its settings are under the button:

- **GIVE UP:** how many times a message is repeated without an answer before the contact is
  dropped and CQ starts again.
- **HUNT:** after this many unanswered CQs, call a station heard calling CQ, then go back to
  CQ. **CALLS** is how many times that station is called. **PICK** chooses the strongest or the
  farthest, and **+73s** also calls stations heard finishing a contact with RR73 or 73.
- **SKIP:** stations to leave out when hunting: the US, any continent (NA, SA, EU, AF, AS, OC),
  or prefixes you type. A station already in your log on that band is never called.
- **STOP:** stop after a set time, or **Never**.

Everyone who calls you is answered. Halt, Clear or turning off Enable TX stops the robot.

**Directed CQ.** The **CQ** row under the six messages picks what your CQ says: plain, **DX**, or a
continent, so **AS** sends `CQ AS N4IP EM73`. Type your own word of up to four letters, such as
POTA, in the box next to them.

Continents come from AD1C's country file, the one WSJT-X and most loggers use. Drag the line
between the decodes and the QSO to share the panel's width the way you like.

## The ID buttons

Two buttons above PTT send your callsign for you. Enter your call in Settings first.

- **CW ID** sends it in Morse, at the speed you choose.
- **FFT ID** draws it. The app sends a set of audio tones shaped so that your callsign
  appears, one letter above the next, on the waterfall of anyone tuned to you. To the ear it's a
  strange warble; on the screen it's your call.

<img src="images/fft-id.png" width="320" alt="The callsign N4IP drawn on a waterfall, one letter above the next">

*FFT ID for N4IP, on a simulated waterfall. It takes about five seconds to send, and a
six-character call about seven.*

Both **transmit as soon as you click**, then go back to receive by themselves. You can send
FFT ID in any digital voice mode without turning it off: in Escher the radio goes to USB for
the ID and back to FM afterwards. FFT ID is as
wide as a voice signal, about 2.4 kHz, so the other station needs to zoom in to read it. If the
letters come out upside down, their waterfall scrolls the other way: switch between "Newest at
top" and "Newest at bottom" in Settings.

**BEEP**, next to them, adds a roger beep at the end of each over you talk on SSB, AM or FM. It
plays a moment after your last word, just before the radio unkeys. Right-click it to choose
the sound: a 1000 Hz beep, a two-tone, a rising chirp, or Morse K. It doesn't play in the digital
voice modes, which can't carry a tone.

## CW

Put the radio in CW and the CW panel opens in the main window. It finds every CW signal in the
passband and decodes them all at once, each with its own copy of
[DeepCW](https://github.com/e04/deepcw-engine), a neural Morse decoder that copies well into
the noise. Text shows about two seconds after it's sent. Open the filter up to see more stations.

- **Stations** are listed by their offset from your CW pitch and their strength. Click one to
  read it. The station you're tuned to is always at the top.
- **Tune to it** puts the chosen station on your CW pitch.
- **Type and press Return** to send. The radio's own keyer sends it at the speed shown in the
  panel; **Esc** stops it. Buttons send CQ, a call, 5NN, TU, your call and AGN?, and the
  other station's call is picked out of what they sent.
- What you send has its own TX line, apart from what you receive.
- **BK-IN** (Off, Semi or Full) is set on the radio each time it goes to CW. It starts on
  **Semi**, which keys the radio, and an amplifier, once per over. With Off the keyer won't
  transmit.

The **CW** button in the top bar opens and closes the panel in any mode.

## Captions

Click **CC** in the top bar for five lines of captions above the band buttons: what's being
said, as text. It uses Apple's speech recognition on your Mac or iPad, so nothing is sent
anywhere. In RADE, Mondrian, NORA, PACE and Escher it captions the decoded voice.

- Spelled-out callsigns are written as calls: "November Four India Papa" shows as N4IP.
- Click the language button on the strip to choose the language you **hear** and the
  language to **show** it in. Hearing a German station and showing English, each sentence
  is translated as it ends, also on the device. macOS downloads each language the first
  time you use it.

Captions need macOS 26 or later. A clear signal captions well; a weak, noisy one comes out
rougher.

## APRS

Click **APRS** and the app puts the IC-705 on 144.390 MHz, the North American channel, in the right
mode. You can pick another channel. The stations you hear show up on a map and in a list, with their
distance, weather reports and the packets themselves. When you leave APRS, the radio goes back to
where it was.

- **Beacon** sends your position once. Click the gear next to it to enter where you are, how exactly
  to show it (about a mile unless you change it), your symbol and a comment. You can also have it sent every 10, 30 or
  60 minutes. That is off each time you start the app.
- **Messages** go to one station and are repeated, up to four times in all, until that station confirms.
  The app can confirm messages sent to you by itself, if you turn that on.

The app waits until it hears no other packets before it sends. If you run APRS on more than one
radio, give each one its own suffix, such as -7 or -9. Beacons are public and end up on sites such
as [aprs.fi](https://aprs.fi).

The IC-7300MK2 doesn't have 2 meters, so APRS is for the IC-705.

## Digital voice

Five kinds are built in, all for both receive and transmit. Click one, and when a signal
comes in you hear the voice instead of the radio's audio. To talk, hold PTT as usual. In
Mondrian, NORA and Escher, wait for the green **TALK** light first: it means the other station has
had time to lock on. In PACE you can talk at once.

| | Where | Who you can talk to |
|---|---|---|
| **RADE V1 and V2** | HF, on SSB | anyone using FreeDV RADE |
| **[Mondrian](https://ibelinp.github.io/mondrian-vocoder-demo/)** | HF, on SSB | other Mondrian stations |
| **[NORA V1 and V2](https://github.com/ibelinp/nora-vocoder)** | HF, on SSB, narrower | other NORA stations on the same version |
| **PACE** | HF, on SSB, 0.6 kHz wide | other PACE stations on the same version |
| **[Escher](https://ibelinp.github.io/escher-vocoder-demo/)** | FM, on 10 meters and up | other Escher stations |

Mondrian and Escher have numbers, as RADE does. This version has **Mondrian 1** and
**Escher 1**, and the panel shows the number. Stations with the same number can talk to each
other, whatever program they use.

Each panel shows what it hears on one steady line: a green light when locked, the version,
the signal-to-noise ratio in dB, and a small LED meter of it from -12 to +21 dB: red when
speech is breaking up, amber when it's usable, green when it's good. While a signal is locked at
least one LED is lit, however weak it is.

**FIND DV**, in the top-right corner of the spectrum, listens on USB for RADE, NORA, PACE and
Mondrian, and shows which one is on the air: a bracket over the signal and a small tag with its
name, how far off tune it is, a rough signal-to-noise ratio and how fast the signal fades, in Hz,
from steady to very fast. It only shows what it hears, and
never changes your mode, tuning or settings. It pauses while you transmit and is off until you
turn it on.

### RADE V1 and V2

[RADE](https://freedv.org) is the FreeDV project's digital voice, which uses a neural network
to send clear speech in less space than SSB. SpectraRemote listens for V1 and V2 at the same
time and shows which one it's hearing, so there's nothing to choose on receive. For
transmit, you pick:

- **V2** is the one FreeDV 3.0 uses, and the app starts on it. It carries your callsign
  all through each over.
- **V1** is the earlier version, for stations that haven't moved to FreeDV 3.0 yet. It sends
  your callsign at the end of each over.

The panel shows the callsign of the station you're hearing.

**V2EXP** sends the same V2 signal, but receives V2 with RADE2-RX, my own experimental
receiver: a neural network that goes straight from the received carriers to speech. It hears
the same stations, so you can switch between V2 and V2EXP while listening and compare. It
reads the V2 callsign too.

**Clean transmit (RADE V2)**, in Settings, keeps your V2 signal inside its own 1.1 to 1.9 kHz.
RADE V2 on its own lets some splatter out right beside the signal, about 26 dB down; with this
on it is about 88 dB down. It changes nothing else and is off until you turn it on.

Tick **REPORT** to show your station on the public
[FreeDV Reporter](https://qso.freedv.org) list while RADE is on, and **HAMDV** to show it on the
[HF Digital Voice Reporter](https://hamdv.rfcake.com) list. The two are separate, and both are
off until you tick them.

### Callsigns and the station list in Mondrian, NORA, PACE and Escher

Your callsign and grid go out with every Mondrian, NORA and Escher over. PACE sends your
callsign in front of an over when it hasn't gone out for 5 minutes, and in your pauses. The panel shows the
station you're hearing in orange, with its grid. In Mondrian and NORA it also shows how far away
that is from your own grid (Settings → Station); hover over it for the bearing. An earlier
station stays dimmed as "last:" until the new station's callsign comes through.

Tick **REPORT** in the Mondrian, NORA, PACE or Escher panel (**HAMDV** in RADE) to show your station on the
[HF Digital Voice Reporter](https://hamdv.rfcake.com) list, with the stations you hear. It's
off until you do.

### Mondrian

Mondrian is my own neural digital voice for HF. One neural network turns your voice into
a signal, and a second one at the other end turns it back into speech. It goes out as an ordinary
SSB transmission about 2.4 kHz wide, and comes back as clear, full speech with no hiss. As the signal
fades, the voice gets rougher little by little instead of cutting out. It tunes
itself within about 200 Hz, and your callsign and grid go out along with your voice.

**[Hear Mondrian](https://ibelinp.github.io/mondrian-vocoder-demo/)** next to SSB and RADE ·
[About it, and a Mac demo](https://github.com/ibelinp/mondrian-vocoder-demo) ·
[Code](https://github.com/ibelinp/mondrian-vocoder)

### NORA

NORA is a narrow experiment based on Mondrian, for weak signals and crowded bands. It comes in
two versions: **V2**, about 0.8 kHz wide, and **V1**, about 1.4 kHz. Mondrian is 2.4 kHz. Pick
one with the **V1 / V2** switch in the NORA panel; it starts on V2.

**Each is a signal of its own:** Mondrian stations can't hear NORA, and NORA V1 and V2 can't hear
each other, so both ends must click NORA and choose the same version. Mondrian sounds better
when there is room for it. Callsign, grid, TALK light and REPORT work as in Mondrian; the map
shows which NORA you use.

[About it, and the code](https://github.com/ibelinp/nora-vocoder)

### PACE

PACE is my newest digital voice for HF, only 0.6 kHz wide, sitting between 1200 and 1800 Hz
in USB. It is a signal of its own: only other PACE stations hear it.

This is **PACE 1.0**, the released voice, shown as V1.0.0 in the PACE panel. Both stations
need SpectraRemote 0.9.30 or later: 0.9.28 and 0.9.29 had an earlier voice that can't talk
with 1.0.

You can talk as soon as you key. Your callsign goes out by itself, in short bursts at the start
and end of every over and in your pauses. The band is muted while a PACE signal is heard and for
2 seconds after it, and the map shows PACE stations in blue.

### Escher

Escher is the same idea for FM: 10 and 6 meters on both radios, plus 2 meters and 70 cm
on the IC-705. The network steers the FM signal directly, so it fits an ordinary FM channel
and any FM transmitter can send it at full power. You get a fuller voice than FM, with no hiss and no squelch
tail, and your callsign and grid go out with it. Click ESCHER, and the app puts the
radio in FM for you.

**[Hear Escher](https://ibelinp.github.io/escher-vocoder-demo/)** next to ordinary FM ·
[About it, and a Mac demo](https://github.com/ibelinp/escher-vocoder-demo) ·
[Code](https://github.com/ibelinp/escher-vocoder)

**You won't get Escher's full performance here.** It was designed for a software-defined radio,
working directly on the raw signal. These radios don't offer that over the network, so
SpectraRemote has to go through the radio's normal FM audio, both ways. It works, but
it needs a much stronger signal than Escher does with an SDR. The weak-signal results on the
Escher page are for an SDR, so don't expect them from this setup.

## Bridge

Turn on **Bridge** in the connection window and other programs can run the radio through
SpectraRemote: control on port 4532 in Hamlib's rigctld dialect, and audio on port 4533. In
WSJT-X, choose **Hamlib NET rigctl** with `localhost:4532`. Frequency, mode with DATA, PTT,
split, VFO, power and the S, power and ALC meters all work. The Bridge comes back on by itself
when SpectraRemote starts.

When a program keys the radio through the Bridge, the audio it sends on port 4533 goes on the
air, in SSB and in the digital voice modes alike, and your microphone stays closed for that over.
With `\audio_source speech`, port 4533 gives the decoded speech of a digital voice signal
instead of the radio's audio.

## On the air

You are the control operator. Keep an eye on the radio when you transmit, start with low
power, and don't leave it unattended.

**Transmit time-out.** If the radio has been transmitting for 5 minutes without a break,
SpectraRemote unkeys it and says so in the status bar. The time starts again at every
key-down. Change it or turn it off in Settings → Audio. Also set the radio's own time-out
timer, which still works if the network goes down.

## Coming: iPad

An iPad version is on the way, with the same waterfall, controls and digital modes. It already
runs here, but it isn't ready to share yet.

![SpectraRemote on an iPad, receiving Escher digital voice through an IC-705](images/ipad.png)

## Something not working?

Check the setup page for your radio first; it's nearly always one setting. If that
doesn't fix it, [open an issue](https://github.com/ibelinp/spectraremote/issues) with your
radio, your macOS version and the build number at the top of the window. Please leave out
passwords. Reports of things that work are welcome too.

## License

Free for personal, non-commercial use. Please share the link to this page, not the DMG.
SpectraRemote is not open source, and later versions may have different terms. See
[LICENSE.txt](LICENSE.txt), and [THIRD_PARTY.txt](THIRD_PARTY.txt) for the open-source work
it builds on, with thanks.

GitHub adds "Source code" links to every release. Here they contain only these pages.

SpectraRemote is not made, endorsed or supported by Icom. Icom and its model names are
trademarks of Icom Inc.

73, Pieter N4IP
