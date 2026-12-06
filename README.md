# <img src="assets/logo.png" width="32" height="32" alt=""> XMB Music

**[Download XMB Music 1.4 for Android](https://github.com/m1sh7777/xmb-music/releases/download/v1.4/XMB-Music-v1.4.apk)**

I made XMB Music because I’ve always liked the PSP menu. I wanted to browse and play the music on my Android phone with the same kind of menus and movement.

<p>
  <img src="screenshots/xmb-home.webp" width="48%" alt="XMB home with Duvet playing">
  <img src="screenshots/xmb-player.webp" width="48%" alt="Black music player with the control panel open">
</p>
<p>
  <img src="screenshots/xmb-wave.webp" width="48%" alt="Purple XMB Waves visualizer">
  <img src="screenshots/xmb-spectrum.webp" width="48%" alt="XMB Spectrum visualizer">
</p>

## Install

Open the APK on your phone. If Android asks, allow installs from the app that opened it. Then open XMB Music and tap **Import Music**.

You can install 1.4 over 1.3 Beta 1. Earlier debug-signed betas require a fresh install.

[Read the 1.4 release notes](https://github.com/m1sh7777/xmb-music/releases/tag/v1.4).

## How I built it

I made the menus with HTML, CSS and JavaScript, and used GSAP for the transitions. Capacitor connects the interface to the Android code.

Android’s Media3 player handles playback and keeps the music going when I leave the app or lock the phone. The app reads titles, artists and cover art from the files. Waves draws the audio signal on a canvas, and Spectrum shows how much energy is in different frequency bands.

## Credits

[Made by mesh3al](https://github.com/m1sh7777)

XMB Music is a PSP fan project. It has no affiliation with Sony Interactive Entertainment.

XMB icons by innercy. Startup visuals are adapted from the supplied *PSP Game Start Remade* project. The background wave draws inspiration from [fchavonet’s XMB Wave Background](https://github.com/fchavonet/creative_coding-xmb_wave_background). The opening wave includes work by Mart (linkev) under the [MIT license](assets/startup-wave-LICENSE.txt).
