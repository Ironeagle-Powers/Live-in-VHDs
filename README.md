# Live in VHDs

VHD and BCD knowledge for people who already know a little and hit the wall anyway. Not how to make a partition. The things people give up on, tested on a real machine, plus scripts that help.

## Rules that keep you alive

- Once you bcdboot /s /f a VHD, never do it again. After that, only bcdboot \Windows. Repeating /s /f on a recovery-enabled VHD can put it in a repair loop. At that point it is garbage, throw it away.
- Every VHD gets its own EFI, separate from the hard EFI. Never share the hard EFI you boot from. Ever.
- Standard install in a VHD: Windows Update works. LZX/compact install: it never will.
- Dynamic VHD will not shrink itself. Optimize it, or re-WIMBoot on top and absorb the balloon.
- Treat the VHD like a hard EFI.

## Doors

- Hard EFI is the ESP on the physical drive. It must exist and point onward, even if unused.
- Soft EFI is an ESP inside a VHDX, an anchor one step down.
- Boot through WinRE, not X: to C:.
- No beep means same session, same BCD object still live. Beep means a new BCD object loaded from scratch.
- Ramdisk stores evaporate. If Hiren loads through ramdisk, its BCD is not saved anywhere to inspect afterward.

## Dead ends, tested

- locate=\\?\Volume{GUID}\Device\HardDiskVolume5 as device/osdevice: auto repair loop in your own store. Locate wants a file path to hunt for, not a volume identity.
- Nested OS boot: EFI VHDXs nest five, six, ten deep and BCD boot finds them. An OS inside another VHD loads differently. Still unsolved.
- Hand-written BCD: Windows will not accept a hand-rewritten or copied BCD, only its own. Nobody writes a BCD better than Windows.

## Reading a BCD

Case is handwriting. Windows-written entries preserve on-disk filename case: vhd=[F:]\Vhdx\Recovery.VHDX, \Windows\System32\Winload.efi. Human-written entries look typed: YourVHD.vhdx, \Windows\system32\winload.efi.

## Guide and commands

- [General guide](guide.md) — VHDX sizing, BCD, all-locate, resume, recovery chain, WIM/WIMBoot, drivers, boot errors. No scripts, every block is a command you run by hand.
- [Rare commands](commands.md) — the forms guides skip, plus fixes that are not reinstalls.

## Scripts

Read-only first. Export before you touch anything.

- BCD store finder: every BCD on every mounted letter, identity lines only.
- BCD authorship scanner: caps .VHDX / Winload.efi means Windows wrote it.
- Porch audit: does this VHD have its own EFI, recoverysequence, and resume pair?
