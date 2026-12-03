# plymouth-sound: Boot sound playback for Debian and Ubuntu initramfs images

## Description

`plymouth-sound` is a Debian package that plays a configurable boot sound
during the early stages of the Debian or Ubuntu boot process. It is built on
top of [initramfs-audio](https://github.com/m4dm4x1337/initramfs-audio) and
uses ALSA's `aplay` command, so playback can start before the real root
filesystem is mounted.

The package installs one default WAV file, registers it through
`update-alternatives`, copies the selected sound into the initramfs, and starts
playback in the background when the kernel command line enables the splash
screen.

## Demo

https://github.com/user-attachments/assets/299a112b-b89c-4cfe-ac44-0d6201e5af09

The recording shows the sound playing alongside the Plymouth boot animation
before the desktop session starts.

Package installation and boot sound playback have been tested with Debian
Trixie and Ubuntu Trusty and Resolute. Playback has been tested in QEMU,
VirtualBox, and on physical systems including laptops and an Intel NUC. The
package is expected to work on other Debian and Ubuntu releases that use
`initramfs-tools` and ALSA.

## Installation

Run the administrative commands in this guide from a root shell.

Install `initramfs-audio` 1.2 or newer, then install this package:

```bash
apt-get install ./initramfs-audio_1.2_all.deb
apt-get install ./plymouth-sound_1.0_all.deb
```

The package updates existing initramfs images automatically during
installation.

## Activation

Playback starts only when the exact `splash` parameter is present in the
kernel command line. The following parameters disable playback:

```text
nosplash
plymouth.enable=0
```

The current command line can be checked with:

```bash
cat /proc/cmdline
```

No separate enable/disable setting is needed. Removing `splash`, adding one of
the disabling parameters, or uninstalling the package prevents playback.

## Sound Themes

The selected sound is managed by this alternative:

```text
/usr/share/plymouth/sound-themes/default.plymouth-sound
```

Additional sound-theme packages can register their own WAV files under the
`default.plymouth-sound` alternative. Select an installed theme with:

```bash
update-alternatives --config default.plymouth-sound
update-initramfs -u -k all
```

The hook copies the selected file into the initramfs and creates a stable link
at:

```text
/usr/share/plymouth-sound/themes/default.plymouth-sound.wav
```

Changes to the selected sound take effect only after rebuilding the initramfs.

## Playback Device

The playback device is selected by `initramfs-audio-select-device`. Its
automatic mode prefers these connected outputs in order:

1. USB audio
2. Analog headphones or a headset
3. HDMI or DisplayPort audio

Set `AUDIO_DEVICE` in `/etc/initramfs-audio/initramfs.conf` to select an
explicit ALSA device or to force ALSA's `default` device. Run the diagnostic
tool on the fully booted system to see suitable values:

```bash
initramfs-audio-diagnose
```

Rebuild the initramfs after changing the audio configuration:

```bash
update-initramfs -u -k all
```

## Troubleshooting

If the sound is not played, first verify all of the following:

- `splash` is present in `/proc/cmdline`.
- `initramfs-audio-diagnose` detects a usable playback device.
- Manual playback works with the reported device.
- The selected WAV file and playback helper are present in the initramfs.

For example:

```bash
initramfs-audio-diagnose
aplay -D default /usr/share/plymouth/sound-themes/default.plymouth-sound
lsinitramfs /boot/initrd.img-$(uname -r) | grep plymouth-sound
```

Some early HDMI audio paths require a graphics driver such as `i915` in
addition to the sound driver. `initramfs-audio-diagnose` reports such drivers
when they can be associated with a connected display and shows whether they
are already configured for inclusion in the initramfs.

For lower-level ALSA, firmware, mixer, and driver troubleshooting, see the
[initramfs-audio documentation](https://github.com/m4dm4x1337/initramfs-audio#troubleshooting).

## Related Projects

- [initramfs-audio](https://github.com/m4dm4x1337/initramfs-audio) provides the
  low-level ALSA support used by this package.
- [Debian/Ubuntu Encrypted Image Builder](https://github.com/m4dm4x1337/debian-ubuntu-encrypted-image-builder)
  builds portable encrypted Debian and Ubuntu disk images and can install both
  packages automatically.

## Contributing

Contributions are welcome. Feel free to fork this repository and submit pull
requests.

## License

The package source is licensed under the GNU General Public License version 3
or later. See [COPYING](COPYING) for the complete license text.

The bundled default sound is derived from
[Cyberpunk Moonlight Sonata v2.mp3](https://opengameart.org/content/cyberpunk-moonlight-sonata)
by Joth and is used under CC0 1.0. Attribution is appreciated but not required.

## Author

The `plymouth-sound` Debian package was created by m4dm4x1337.

## Donations 🥺

 ❤️ Please donate ❤️

![QR code for donations](https://raw.githubusercontent.com/m4dm4x1337/tor-router-gnome/master/tor-router-gnome/usr/share/pixmaps/tor-router-gnome-donation.png)

This project is open source, and the only income comes from the donators. If you like the project, please donate, thank you!

[bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx](bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx)
