# my-ipadz

Tools and notes for my iPad Air 1 (A7 chip).

Goal: take the iPad from iOS 12.5.8 down to iOS 10.3.3, then jailbreak it.

## What is here

| Path | What it is |
| --- | --- |
| `kdfu/` | My kdfu tool. The files are not in the repo yet. |
| `notes/setup.md` | The steps, the links and the open questions. |
| `README.md` | This file. |

## How to use it

kDFU starts from software, not from a button. So the iPad needs code running first.

1. Get the iPad jailbroken. Put the tool files in `kdfu/`.

   ```
   git clone https://github.com/haleyilove07-hash/my-ipadz.git
   cd my-ipadz
   mkdir -p kdfu
   cp -R <your kdfu files>/* kdfu/
   ```

2. Give the tool the iBSS image that matches the iPad Air 1 and its iOS version.
3. Connect the iPad to the computer with a data cable.
4. Start the tool. It loads iBSS and jumps to DFU. The iPad screen stays black. The computer then finds the iPad in DFU mode.
5. Do the restore or flash. Keep iTunes and Finder closed. They must not start an update. Do not pull the cable.

If the tool cannot run, use the hardware buttons: hold Power and Home, let go of Power, keep Home held. The iPad Air 1 can enter DFU this way.

Keep a backup first. A restore erases the iPad.

## Note

The kDFU option in Legacy iOS Kit (https://github.com/LukeZGD/Legacy-iOS-Kit) also puts the iPad in kDFU. Use it if my tool does not start.
