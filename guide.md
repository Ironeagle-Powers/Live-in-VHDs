# Live in VHDs — general guide

Commands and rules for people who live in VHDs. No scripts: every block is a command you run by hand, so you see what makes it work. Run elevated where noted. Back up your BCD before you touch it:

```cmd
bcdedit /export C:\bcd-backup
```

## VHDX sizing: the Bouncer Rule

To pass a door, settle total possible costs up front. Outer boundaries are absolute; no phantom space, no deferring costs inward. The tab is charged on declared size, not used space, at every level of nesting. Leave room to grow, not merely room to pass. A dynamic VHDX is the ideal topology case: declared big, used small, but every container above it must still be able to pay the declared tab.

## Create, attach, merge

DiskPart, works everywhere including WinPE/WinRE:

```cmd
diskpart
create vdisk file="D:\VHD\YourVHD.vhdx" maximum=51200 type=expandable
attach vdisk
detach vdisk
```

Differencing child (parent stays immutable, writes land in the child):

```cmd
diskpart
create vdisk file="D:\VHD\Child.vhdx" parent="D:\VHD\YourVHD.vhdx"
```

Merge a differencing child back into its parent:

```cmd
diskpart
select vdisk file="D:\VHD\Child.vhdx"
merge vdisk depth=1
```

PowerShell one-liners (live Windows with Hyper-V only; stock WinPE/WinRE has no Mount-VHD):

```powershell
New-VHD -Path D:\VHD\YourVHD.vhdx -SizeBytes 50GB -Dynamic
Mount-VHD -Path D:\VHD\YourVHD.vhdx
Get-VHD -Path D:\VHD\YourVHD.vhdx
Dismount-VHD -Path D:\VHD\YourVHD.vhdx
```

Mount care: never mount the VHDX you booted from, or a parent in use by a child. Read-only for backup/system-image VHDXs. Native VHD boot needs no mounting at all — winload mounts it.

Check a disk's GUID:

```powershell
Get-Disk | Select-Object Number, FriendlyName, Guid
```

Dynamic VHDX won't shrink? Optimize it:

```powershell
Optimize-VHD -Path D:\VHD\YourVHD.vhdx -Mode Full
```

## BCD

Read before you write:

```cmd
bcdedit /enum all /v
bcdedit /enum firmware
bcdedit /enum bootapp
bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum all
```

Point a loader at a VHD (drive letter, locate, and HardDiskVolume forms are on the [commands page](commands.md)):

```cmd
bcdedit /set {guid} device vhd=[F:]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} osdevice vhd=[F:]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} path \Windows\System32\Winload.efi
```

One-time next boot, without changing the default:

```cmd
bcdedit /bootsequence {guid}
```

Menu order and default:

```cmd
bcdedit /displayorder {guid} /addlast
bcdedit /default {guid}
bcdedit /timeout 10
```

Inherit is settings, displayorder is the menu. Inheriting a settings object does not merge menus, and the Advanced/Reset path is governed by WinRE and a loader's recoverysequence, not by inherit.

Rules that save you:

- Once you `bcdboot /s ... /f UEFI` a VHD, never again. Only `bcdboot \Windows` after that. Re-running `/s /f` with recovery enabled can put it in a repair loop, and then it is garbage, throw it away.
- Every VHD gets its own EFI, separate from the hard EFI. Never share the hard EFI boot. Ever. Windows checks that you have an EFI, not where it is.
- Duplicate firmware entries breeding means you keep using the `/f UEFI` switch. Quit.
- Verify by reading back (`bcdedit /enum`) before you reboot.

Reading authorship: Windows preserves on-disk case — `Recovery.VHDX`, `\Windows\System32\Winload.efi`. Hand-written entries tend to be lowercase `.vhdx`, `\Windows\system32\winload.efi`. Case tells you who wrote an entry.

## All-locate

Locate hunts volumes for an exact file path, no drive letter needed. Use a path nothing else on the machine shares, or it may find the wrong twin:

```cmd
bcdedit /set {guid} device vhd=[locate]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} osdevice vhd=[locate]\Vhdx\YourVHD.vhdx
```

Locate wants a file path to hunt for, not a volume identity. `locate=\\?\Volume{GUID}\Device\HardDiskVolume5` is tested: auto repair loop.

## Resume objects

Resume objects carry `filepath \hiberfil.sys`, sometimes `filedevice`, sometimes `custom:21000026 partition=...`. Image-made resume objects may lack filedevice/custom entirely. A resume object hunting its hiberfil:

```cmd
bcdedit /set {resume-guid} device partition=C:
bcdedit /set {resume-guid} filepath locate=\hiberfil.sys
```

## Recovery chain

Boot through WinRE, not X:-to-C:. A recovery door and an OS door can be siblings on one menu — ramdisk a WIM that lives inside a VHD (double brackets: outer is the VHD file, inner is the WIM inside it):

```cmd
bcdedit /set {guid} device ramdisk=[[F:]\Vhdx\Recovery.VHDX]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {guid} osdevice ramdisk=[[F:]\Vhdx\Recovery.VHDX]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {guid} winpe Yes
bcdedit /set {guid} detecthal Yes
```

Default ramdiskoptions:

```cmd
bcdedit /create {ramdiskoptions} /d "Ramdisk options"
bcdedit /set {ramdiskoptions} ramdisksdidevice boot
bcdedit /set {ramdiskoptions} ramdisksdipath \boot\boot.sdi
```

reagentc says enabled but WinRE does not work? Reset the image path for the drive. A new WinRE WIM needs the main OS set to it, or `/enable` reports success and stays disabled:

```cmd
reagentc /setreimage /path R:\Recovery\WindowsRE /target C:\Windows
reagentc /enable
reagentc /info
```

Index belongs to the push-button reset image, not WinRE. `/setreimage` is path only; `/setosimage` is path plus index:

```cmd
reagentc /setosimage /path R:\RecoveryImage /index 1 /target C:\Windows
```

By hand in WinRE, when you need to change what boots next:

```cmd
bcdedit /enum
bcdedit /default {guid}
bcdedit /displayorder {guid} /addfirst
exit
```

Letters shift in WinPE/WinRE. Prove which drive is Windows before writing BCD entries.

## WIM and WIMBoot

Capture:

```cmd
dism /Capture-Image /ImageFile:"D:\Images\YourImage.wim" /CaptureDir:C:\ /Name:"YourImage" /WIMBoot /Verify
dism /Get-ImageInfo /ImageFile:"D:\Images\YourImage.wim"
```

Apply as WIMBoot (pointers into the WIM, writes land on the volume):

```cmd
dism /Apply-Image /ImageFile:"D:\Images\YourImage.wim" /Index:1 /ApplyDir:V:\ /WIMBoot
```

Compact underneath, WIMBoot on top, is a compressed-but-not-compressed full OS. Capture ancestry consolidates: capturing a WIMBoot descendant resolves content through the backing WIM, so the new capture is bigger and less compressed. That is the tax coming due, not bad compression.

Check what backs a volume:

```cmd
dism /Get-WIMBootEntry /Path:C:\
fsutil wof queryfile C:\Windows\System32\ntoskrnl.exe
compact /compactos:query
```

Export/merge indexes:

```cmd
dism /Export-Image /SourceImageFile:"D:\Images\A.wim" /SourceIndex:1 /DestinationImageFile:"D:\Images\B.wim"
```

LZMS (`/compress:recovery`, ESD) squeezes hardest and mounts worst. Cold archive only. Working images that you mount, hollow, or WIMBoot stay LZX.

Updates: standard install in a VHD updates fine. LZX/compact never will.

## Win7 system image

Windows Backup writes a drive-sized VHDX and, the part that matters, a clean ESP/BCD. Weekly system images are how you keep a clean BCD and a soft EFI anchor if the hard EFI gets deleted.

```cmd
wbadmin start backup -backupTarget:G: -include:C: -allCritical -quiet
```

"Portable workstation" errors in VHDX land: the OS thinks it is a Windows To Go install. Clear the flag:

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control" /v "PortableOperatingSystem" /t REG_DWORD /d 0 /f
```

## Networking and PXE

PXE/WDS/DHCP options, WinPE networking, and WinRE-only offline commands live here in general form: prove the drive letters first, bring the network up in WinPE before you reach for a share, and remember stock WinPE/WinRE has no PowerShell and no Mount-VHD — DiskPart and bcdedit are what you have.

IP and portproxy, by hand:

```cmd
ipconfig /all
netsh interface portproxy add v4tov4 listenport=8888 connectaddress=192.168.1.10 connectport=8888
netsh interface portproxy show all
```

## Drivers

Export from a running system, inject into an offline image:

```cmd
dism /Online /Export-Driver /Destination:D:\Drivers
dism /Image:V:\ /Add-Driver /Driver:D:\Drivers /Recurse
dism /Image:V:\ /Get-Drivers
dism /Image:V:\ /Remove-Driver /Driver:oemXX.inf
```

## Service errors that are not reinstalls

Credential Manager access denied, and Windows Search error 5, are folder permissions. Reset the one folder the service itself uses — see the [commands page](commands.md) for both, plus the five-minute "Please wait" Search privilege diagnostic (`sc qprivs WSearch`).

## Boot errors

- `0x0000000F` from a WIMBoot volume: reload alarm, the backing WIM is not reachable.
- Repair loop after re-running `bcdboot /s /f` on a VHD: that VHD is garbage, throw it away and redeploy.
- BCDEdit can't explain a loader does not mean Boot Manager can't boot it. Unknown-device loaders can still be the default that boots.

## Common questions

**Duplicate boot entries keep breeding.** Quit using the `/f UEFI` switch.

**Can I nest VHDXs?** Not very well, and they won't boot if that's your intent. EFI VHDXs nest deep and BCD boot finds them. An OS inside another VHD loads differently.

**Clone won't boot.** Your clone is of a live hard drive and it matches the VHDX you are trying to boot, so it gets confused and fails. Same identity, two claimants. Safest first move: offline the twin, so only one claimant is present. Permanent fix: change the clone's disk signature, then re-point any BCD entries that referenced the old identity and verify with `bcdedit /enum` before rebooting.

```cmd
diskpart
list disk
select disk X
uniqueid disk
uniqueid disk id=XXXXXXXX
```

## defaultuser0 and RID 1000

During setup, Windows creates a placeholder user, `defaultuser0`, sitting at RID 1000. Your real user is created next, at RID 1001. Setup does its work as the placeholder, then deletes `defaultuser0` at the end, and everything it set up is inherited by your user.

That is why a minimal unattend that lands you at RID 1000 is not a hack: you are taking the seat setup itself uses. Identity is assigned last in the setup map — contents and index first, name this PC and user at the end. Whoever sits at 1000 when setup finishes owns what setup built.
