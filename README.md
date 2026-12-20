# SpectraRemote

<img src="images/icon.png" width="120" align="right" alt="SpectraRemote icon">

**Your Icom, on your Mac, from anywhere in the house.**

by Pieter Ibelings (N4IP)

SpectraRemote runs an IC-7300MK2 or IC-705 over your home network. You get the
radio's live spectrum and waterfall, its controls, and its audio both ways. FT8, JS8,
SSTV and digital voice are built in, so there are no virtual audio cables to set up and
no second program to run.

I wrote it because my radio is in one part of the house and I'm usually in another.

![SpectraRemote sending Escher digital voice on 2 meters through an IC-705](images/main.png)

## [Download for Mac](https://github.com/ibelinp/spectraremote/releases/latest/download/SpectraRemote.dmg)

Open the DMG and drag SpectraRemote to Applications. This is a beta: it's what I use
every day, and it still has rough edges.

Each version works for 180 days, so old betas don't linger. The days left are shown at
the top of the window, and the latest version is on this page. Updating keeps your settings.

**You need**

- a Mac with Apple silicon (M1 or later) and macOS 14 or later
- an **IC-7300MK2** on Ethernet, or an **IC-705** on Wi-Fi

The original IC-7300 has no network port, so it won't work. Neither will a USB cable.

## Set up the radio

The radio ships with network control turned off. The app shows you what to change the first
time you open it, and the same steps are here:

- [IC-7300MK2 setup](SETUP_IC-7300MK2.md)
- [IC-705 setup](SETUP_IC-705.md)

It takes about ten minutes, once.

## What it does

- **Tune by eye.** Click or scroll on the spectrum or waterfall.
- **Run the radio.** Bands, modes, filters, split, power, tuner and meters on one screen.
- **Talk** with your Mac's microphone.
- **Work FT8 and JS8** without another program.
- **See where the band is open**, worked out from the FT8 stations you hear.
- **Use digital voice:** FreeDV RADE, plus two of my own, Mondrian for HF and
  [Escher](https://github.com/ibelinp/escher-vocoder-demo) for FM.
- **Send and receive SSTV pictures.**
- **Record** what you hear as a WAV file.
- **Identify** with one click, in Morse or [drawn on the waterfall](#the-id-buttons).

## The ID buttons

Two buttons above PTT send your callsign for you. Enter your call in Settings first.

- **CW ID** sends it in Morse, at the speed you choose.
- **FFT ID** draws it. The app sends a set of audio tones shaped so that your callsign
  appears, one letter above the next, on the waterfall of anyone tuned to you. To the ear it's a
  strange warble; on the screen it's your call.

<img src="images/fft-id.png" width="320" alt="The callsign N4IP drawn on a waterfall, one letter above the next">

*FFT ID for N4IP, on a simulated waterfall. It takes about five seconds to send, and a
six-character call about seven.*

Both **transmit as soon as you click**, then go back to receive by themselves. FFT ID is as
wide as a voice signal, about 2.4 kHz, so the other station needs to zoom in to read it. If the
letters come out upside down, their waterfall scrolls the other way: switch between "Newest at
top" and "Newest at bottom" in Settings.

## What's still experimental

| | |
|---|---|
| IC-705 | Works, but newer and less tested than the IC-7300MK2 |
| Escher | Receives on the air. Transmit is not confirmed yet |
| Mondrian | New, so expect changes |
| FT8 transmit | Goes out on the air, but I haven't finished a contact with it yet |
| SSTV | Not yet proven on the air |

You are the control operator. Keep an eye on the radio when you transmit, start with low
power, and don't leave it unattended.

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
