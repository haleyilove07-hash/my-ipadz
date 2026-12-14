# Setup notes

## The iPad

- Model: iPad Air 1 (A7 chip).
- Current iOS: 12.5.8
- Target iOS: 10.3.3
- Can go to 10.3.3 with no saved blobs.

## Step 1 - jailbreak 12.5.8

unc0ver 8.1.0 adds iOS 12.5.6 to 12.5.8. It is semi-untethered, so the iPad needs the app again after each reboot. Source: https://unc0ver.dev

The jailbreak gives the iPad code execution. kDFU needs this to start.

## Step 2 - go to iOS 10.3.3

Use one of these on the computer:

- LeetDown: https://github.com/rA9stuff/LeetDown
- Legacy iOS Kit: https://github.com/LukeZGD/Legacy-iOS-Kit (also saves SHSH blobs)

Both handle the DFU, pwned DFU and kDFU steps. Legacy iOS Kit also has an "Enter kDFU Mode" option.

## Step 3 - jailbreak 10.3.3

See the next section.

## Semi-untethered on 10.3.3: no erase, no computer at boot

This iPad (A7) can use one of these on 10.3.3:

| Tool | iOS range | Devices |
| --- | --- | --- |
| doubleH3lix | 10.0 to 10.3.3 | A7 to A9(X) |
| MeridianFix (LukeZGD fork of Meridian) | 10.0 to 10.3.3 | A7 to A10(X) |

- doubleH3lix: https://doubleh3lix.tihmstar.net
- MeridianFix: https://github.com/LukeZGD/MeridianFix

Semi-untethered means this: the jailbreak stops after a reboot, but you turn it on again from an app on the iPad. No computer is needed at boot.

### Install once, from the computer

1. Download the IPA and pick the iPad Air 1 build (iPad4,1 for Wi-Fi, iPad4,2 for cellular).
2. Sideload it. Use Legacy iOS Kit -> Sideload IPA, or PlumeImpactor.
3. On the iPad: Settings -> General -> Profiles & Device Management. Trust your Apple ID.
4. Open the app. Tap the jailbreak button. Wait for the reboot. Cydia shows up on the home screen.

### After each reboot

1. Open the same app. It is still on the iPad.
2. Tap the jailbreak button again. No computer, no cable.

The first run of the app can take a few tries. If Cydia does not show up, open the app and tap the button again.

### Keep it safe

- Do not use Erase All Content and Settings. These jailbreaks do not need it.
- Do not let the iPad update to a newer iOS.
- Make a backup before you start.
- Do not add tweaks from unknown repos. They are the usual cause of a broken system.

### The 7-day limit

A free Apple ID signs an app for 7 days only. When the jailbreak app stops opening, sideload it again from the computer. This is not needed at each boot, only when the sign runs out.

A paid Apple Developer account signs for 1 year.

## kDFU on this iPad

- kDFU is started from software. The iPad needs a jailbreak, SSH or a ramdisk first.
- The tool loads the iBSS image for the iPad Air 1 and the iOS version, then jumps to DFU.
- The screen stays black. The computer sees the iPad in DFU mode.
- The button combo also works on an iPad Air 1: hold Power and Home, let go of Power, keep Home.

## Next steps

To do when the computer is on, with Freebuff Desktop open:

1. Send the message again to Freebuff.
2. Freebuff reads the kdfu folder on the WD drive.
3. Freebuff adds those files to `kdfu/` in this repo.
4. Freebuff puts the real start command in the README.

Freebuff needs two things for this: the mount point of the drive and the folder name. On CachyOS an outside drive is usually at `/run/media/<user>/<label>`.

To find it on the computer:

```
lsblk -f
ls /run/media/$USER
```

## Local files

The tool files and the notes on my USB drive are not in this repo yet. Run this on the computer:

```
git clone https://github.com/haleyilove07-hash/my-ipadz.git
cd my-ipadz
mkdir -p kdfu
cp -R /media/<drive>/<kdfu-folder>/* kdfu/
git add .
git commit -m "Add kdfu files"
git push
```
