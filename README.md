# Matra Connect

See, control and record your phone's screen on your PC, and send files both ways. Android and iPhone, up to 4K at 60 FPS.

![Matra Connect](shots/connect-1.png)

## Download

**On its own:** download **`Matra-Connect-Setup.exe`** from the [latest release](https://github.com/xMatthewv/Matra-Connect/releases/latest) and run it. You don't need any other Matra app.

**Or:** install it from **[Matra Hub](https://github.com/xMatthewv/Matra-Hub)**, which also keeps it up to date.

Windows 10 or 11 (64-bit). When Windows asks about the firewall, tick **Private networks**, then **Allow**, so your phone can find the PC.

> The installer isn't code-signed yet, so Windows may show a "Windows protected your PC" message. Click **More info**, then **Run anyway**.

## Features

- **Connect with a QR code.** Scan it once and your Android phone shows up by itself next time. On iPhone, tap Screen Mirroring.
- **Send photos, videos and files both ways.** Point your phone's camera at a code and tap the link. There's nothing to install on the phone, and files are encrypted on their way across your Wi-Fi.
- **The best picture your phone can send.** Every pixel it has, up to 4K, and up to 120 FPS on phones that manage it.
- **Use your phone from your PC.** Mouse, keyboard, scroll, pinch, copy and paste (Android).
- **Record it.** Full-quality MP4 with sound, screenshots, and instant replay for the moment you just missed.
- **Draw, talk and show your face.** Pens, arrows, your webcam and your voice go into recordings and screenshots, iPhone included.
- **Go live** to YouTube, Twitch or any website that takes RTMP.
- **Copy text from the picture.** Drag a box and the words are on your clipboard.
- **Play phone games on your PC** with a game controller, or with keys you place on the picture (Android).
- **Open one app in its own window**, or a desktop view, while the phone stays free (Android 11 or newer).
- **Up to four phones at once**, each in its own window.
- **Set the view up your way.** Turn, mirror, zoom, brightness, a phone frame, always on top.
- **Your phone as a camera.** Show the back or front camera instead of the screen (Android 12 or newer).
- **Drop files on the window** to send them to a phone, or to install an app on an Android phone.
- **Private.** No account, no ads, no website in the middle.

![Show your phone on this PC](shots/connect-2.png)

![Send files both ways](shots/connect-3.png)

## Android and iPhone

| | Android | iPhone and iPad |
|---|---|---|
| Needs | Android 11 for the QR code. Older phones can use a cable | Nothing to install |
| Connect by | QR code, Wi-Fi, USB cable, or the Internet with Tailscale | Screen Mirroring, on the same Wi-Fi |
| Picture | Up to 4K and 120 FPS | Up to 4K and 60 FPS |
| Sound | Android 11 or newer | Yes |
| Send files | Yes, both ways | Yes, both ways |
| Control from the PC | Yes | No, Apple doesn't allow it |

## Good to know

- Android needs **Developer options** and **Wireless debugging** turned on. The app shows each step.
- Hardly any phone has a 4K screen. You get the phone's real size, so nothing is stretched or lost. 4K comes from the phone's camera or from a phone with a 4K screen.
- 4K at 60 FPS likes 5 GHz Wi-Fi, or a USB cable.
- When you send files, your phone's browser says "Not Secure" because the page comes from your own PC, not a website. The files are still encrypted.
- No size limit from phone to PC. PC to phone is up to 2 GB a file. Keep the phone's screen on until it finishes.
- Films from some streaming apps appear black. Those apps block sharing.
- Some phones need one more switch in Developer options before the mouse works, such as "USB debugging (Security settings)" on Xiaomi.

Built with [scrcpy](https://github.com/Genymobile/scrcpy), [UxPlay](https://github.com/FDH2/UxPlay) and [FFmpeg](https://ffmpeg.org). Their licences, and the source for the parts that need it, are in the app's `licenses` folder.
