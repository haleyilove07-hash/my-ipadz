# my-ipadz

Tools and notes for my iPads. I use them to downgrade an iPad and to jailbreak it.

## What is here

| Path | What it is |
| --- | --- |
| `kdfu/` | My kdfu tool. The files are not in the repo yet. |
| `notes/setup.md` | The steps, the links and the open questions. |
| `README.md` | This file. |

## How to use it

1. Get the files:

   ```
   git clone https://github.com/haleyilove07-hash/my-ipadz.git
   cd my-ipadz
   ```

2. Read `notes/setup.md`. Pick the steps for your iPad model.
3. Connect the iPad to the computer with a data cable.
4. Put the iPad in the mode the tool needs: DFU, kDFU or pwned DFU.
5. Run the tool. Wait for it to finish. Do not pull the cable.
6. Keep iTunes and Finder closed. They must not start an update.

Keep a backup first. A downgrade erases the iPad.

## About kDFU

kDFU is a pwned DFU mode for 32-bit iPads (A5 and A6 chips). A 64-bit iPad (A7 or A8 chip) does not use it. A 64-bit iPad uses checkm8 tools.

## Status

The tool files are not in the repo yet. Copy them to `kdfu/` first. Run `git status` to check what you added.
