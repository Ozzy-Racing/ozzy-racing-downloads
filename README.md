# Ozzy Racing app: downloads

Official downloads for the **Ozzy Racing** app, a free toolbox for Gran Turismo 7 on Windows, Mac and Linux. Turn any image into GT7 decals, make number plates and race number boards, design whole liveries, see live telemetry from your PS5, get a starting tune and check the Daily Races. No sign-up, no account.

## Download

**Download the latest version from [Releases](https://github.com/Ozzy-Racing/ozzy-racing-downloads/releases/latest).**

| Your computer | File to download |
|---|---|
| Windows 10 and 11 | the `x64-setup.exe` file |
| Mac (Apple Silicon and Intel) | the `universal.dmg` file |
| Linux (64-bit) | the `.AppImage` file, or the `.deb` file for Ubuntu, Debian and Mint |

The iPhone and Android apps come from the App Store and Google Play. Everything, with install help, is on the download page: https://www.ozzyracing.co.uk/download

This repository holds the installers only. There's no source code here.

## Linux: blank window and high CPU

On some Linux systems (found on Zorin OS 18 with WebKitGTK 2.52), the app opens to a **blank white window** and a process called `WebKitWebProcess` uses **100% CPU**. It's caused by WOFF font files installed on the system (for example the OpenDyslexic fonts in `/usr/share/fonts/woff/opendyslexic/`), which trigger a [WebKit bug](https://bugs.webkit.org/show_bug.cgi?id=325185). Other apps that use WebKitGTK can be affected too.

Newer versions of the app work around this themselves. If you still see it, run these commands in a terminal to tell your system to skip those font files:

```sh
mkdir -p ~/.config/fontconfig/conf.d
cat > ~/.config/fontconfig/conf.d/99-disable-woff.conf <<'EOF'
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <selectfont>
    <rejectfont>
      <glob>/usr/share/fonts/woff/opendyslexic/*</glob>
    </rejectfont>
  </selectfont>
</fontconfig>
EOF
fc-cache -f
```

Then close Ozzy Racing completely and open it again.

**To undo it** (for example if you want to use OpenDyslexic in other apps again):

```sh
rm ~/.config/fontconfig/conf.d/99-disable-woff.conf
fc-cache -f
```

If your WOFF fonts are in a different folder, change the path in the `<glob>` line to match (run `fc-list | grep -i woff` to find them).

Thanks to **Brian (Bigeasynz)** for tracking this down. More detail in the [Zorin forum thread](https://forum.zorin.com/t/solved-apps-show-white-windows-or-crash-after-update-opendyslexic-woff-fontconfig-webkitgtk/69449).

## Help and feedback

Join the Ozzy Racing Discord: https://discord.com/invite/QskphQWeeZ

Contact: race@ozzyracing.co.uk

Privacy policy: https://www.ozzyracing.co.uk/privacy-policy

---

Ozzy Racing is a fan-made app and isn't affiliated with or endorsed by Sony Interactive Entertainment or Polyphony Digital. Gran Turismo is a trademark of Sony Interactive Entertainment.
