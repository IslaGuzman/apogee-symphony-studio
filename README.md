<h1 align="center">Apogee Symphony Studio - USB-C Audio Interface Driver on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Apogee Symphony Studio - audio interface, USB-C driver, low latency recording, studio monitor control</i></p>

<p align="center"><img src="./assets/cover.png" alt="Apogee Symphony Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Now</h2>

<p align="center">
  <a href="https://islaguzman.github.io/apogee-symphony-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Apogee Symphony Studio

Apogee Symphony Studio is a USB-C audio interface from Apogee Electronics for recording, monitoring, and playback in a project or home studio. It converts analog input to digital audio for a Windows host and returns digital audio to its analog outputs.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or newer) |
| CPU | Intel Core i5 (8th gen) or AMD Ryzen 5 | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| Port | USB-C 3.0 port | Dedicated USB-C 3.1 controller |
| Storage | 20 GB free for driver and sessions | SSD with 100 GB free |
| Interface | Symphony Studio connected and powered | Symphony Studio on its own USB bus |

## Recipes

### Recipe 1: Install the Symphony Studio driver and confirm the device

Get the interface recognized by Windows before you open any DAW.

1. Download the Apogee Symphony Studio Windows installer from the Apogee support page and run it as administrator.
2. Connect the interface with the supplied USB-C cable to a rear port and let Windows finish driver enumeration.
3. Open Apogee Control 2 and check that Symphony Studio appears in the device list.
4. In Windows Sound settings, set Symphony Studio as the default playback and recording device.

**Gotcha:** A USB-C hub or front-panel port can fail enumeration; connect directly to a rear motherboard port.

### Recipe 2: Set buffer size for a low-latency recording pass

Reduce round-trip latency before tracking a live source.

1. Close all audio apps, then open Apogee Control 2.
2. Open the Settings tab and set the buffer size to 64 or 128 samples.
3. Launch your DAW and select the Apogee ASIO driver as the audio device.
4. Arm a track, monitor input, and raise the buffer to 256 if you hear dropouts.

**Gotcha:** Buffer values below 128 samples are unstable if other apps are holding the device in shared mode.

### Recipe 3: Route a condenser mic through the front preamp

Record a single microphone with phantom power and gain staged correctly.

1. Plug the XLR cable into input 1 and open Apogee Control 2.
2. Enable 48V phantom power on channel 1, then set input gain to the low end.
3. Ask the performer to speak at performance level and raise gain until peaks sit around -12 dBFS.
4. Engage the channel's high-pass filter if you hear rumble or handling noise.

**Gotcha:** Turn phantom power off before connecting or disconnecting a ribbon microphone.

### Recipe 4: Set up direct monitoring with zero software latency

Hear the performer through the interface instead of the DAW.

1. In Apogee Control 2, open the Mixer tab and raise the hardware input fader for the armed channel.
2. Pull the DAW return fader down so the software signal does not double the direct signal.
3. In your DAW, disable software input monitoring on the armed track.
4. Balance the direct input against the backing track with the mixer faders.

**Gotcha:** Direct monitoring bypasses DAW plugins, so the performer will not hear inserted EQ or compression.

### Recipe 5: Calibrate the monitor outputs for a mixing session
​
Match speaker level to a reference before you mix.

1. Connect monitors to outputs 1 and 2 on the rear panel and set the physical monitor knob to a mid position.
2. In Apogee Control 2, open the Outputs tab and confirm output 1 and 2 are assigned to the monitor pair.
3. Play a reference track you know well and set the DAW master so it reads about -14 LUFS.
4. Adjust the monitor knob to a comfortable level and leave it there for the session.

**Gotcha:** Changing the monitor knob mid-session invalidates any level decisions made earlier.

### Recipe 6: Record a stereo keyboard over two line inputs

Capture a line-level stereo source without a preamp in the path.

1. Connect the left and right outputs of the keyboard to line inputs 3 and 4.
2. In Apogee Control 2, switch inputs 3 and 4 from mic to line level.
3. Set both channel gains to unity and play the loudest passage to check headroom.
4. Create a stereo track in the DAW, select inputs 3 and 4, and arm it.

**Gotcha:** Sending a hot line signal into a mic-level input clips the preamp before the converter.

## FAQ

### Why does Apogee Control 2 show the interface as disconnected?

The driver is usually loaded but the USB link has dropped. Reconnect the cable to a rear port, reopen Apogee Control 2, and confirm Windows Device Manager shows the Symphony Studio without a warning icon.

### Can I use Symphony Studio with ASIO and WDM at the same time?
​
The Apogee ASIO driver can be exclusive to one application. Set Windows default playback to the Symphony Studio WDM device and keep ASIO assigned to your DAW, or use a loopback input if you need to capture system audio.

### Does the interface need phantom power enabled for a dynamic mic?
​
No. Dynamic and ribbon microphones do not use 48V. Leave phantom power off for those, and only enable it for condenser microphones that specify it.

### How do I update the Symphony Studio firmware?

Firmware updates ship inside the Apogee Control 2 installer or a separate Apogee updater. Close all audio applications, keep the interface connected, and run the updater without unplugging the cable until it finishes.

## Notes

Apogee, Symphony Studio, and Apogee Control are trademarks of Apogee Electronics Corp. Windows is a trademark of Microsoft Corporation. This page is an independent guide and is not affiliated with or endorsed by Apogee Electronics.

<!-- m:d37e9e62bf -->
