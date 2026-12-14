# Setup notes

## The iPad

- Current iOS: 12.5.8
- Target iOS: 10.3.3
- Goal: untethered jailbreak
- Model: not known yet. iOS 12.5.8 runs only on A7 and A8 iPads (iPad Air 1, iPad mini 2, iPad mini 3, and the A8 models iPad Air 2 and iPad mini 4).

## Step 1 - find the model

Settings > General > About > Model. Then read the A number on the back of the iPad (for example A1474).

## Step 2 - get to iOS 10.3.3

**A7 iPads** (iPad Air 1, iPad mini 2 except iPad4,6) can restore to the signed OTA iOS 10.3.3 without saved blobs:

- LeetDown: https://github.com/rA9stuff/LeetDown
- Legacy iOS Kit: https://github.com/LukeZGD/Legacy-iOS-Kit (also saves SHSH blobs)

All iPad mini 3 models are not supported by this method.

**A8 iPads** (iPad Air 2, iPad mini 4) cannot use this method. They need saved SHSH blobs and futurerestore or surrealra1n.

## Step 3 - jailbreak

- On 12.5.8: unc0ver 8.1.0. Source: https://unc0ver.dev . It is a semi-untethered jailbreak, so the iPad needs the app again after each reboot.
- On 10.3.3: the known jailbreaks are semi-untethered too. As far as I know, a true untethered jailbreak does not exist for this iPad. Check the device list of the tool before you use it.

## kDFU

kDFU mode is a pwned DFU mode for 32-bit iPads (A5, A6). This iPad is 64-bit. It uses checkm8 tools instead (checkra1n on iOS 12 and newer, LeetDown for the 10.3.3 restore).

The `kdfu/` folder stays for the 32-bit work.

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
