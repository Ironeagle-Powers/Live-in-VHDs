# Rare commands

The forms guides skip. Run admin CMD. Export first, always:

```cmd
bcdedit /export C:\bcd-backup
```

## Point a loader at a VHD three ways

Drive letter, the normal way:

```cmd
bcdedit /set {guid} device vhd=[F:]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} osdevice vhd=[F:]\Vhdx\YourVHD.vhdx
```

Locate, no letter. Boot manager hunts the volumes for that exact path. Use a path nothing else on the machine shares, or it may find the wrong twin:

```cmd
bcdedit /set {guid} device vhd=[locate]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} osdevice vhd=[locate]\Vhdx\YourVHD.vhdx
```

HardDiskVolume, no letter and no hunting. You name the exact volume. BCD shows it back resolved to a letter, but you set identity, not nickname:

```cmd
bcdedit /set {guid} device vhd=[\Device\HardDiskVolume7]\Vhdx\YourVHD.vhdx
bcdedit /set {guid} osdevice vhd=[\Device\HardDiskVolume7]\Vhdx\YourVHD.vhdx
```

Find which HardDiskVolume you are standing on before you guess:

```cmd
mountvol C:\ /L
```

## Partition by identity

```cmd
bcdedit /set {guid} device partition=\Device\HardDiskVolume5
bcdedit /set {guid} osdevice partition=\Device\HardDiskVolume5
```

## Ramdisk a WIM that lives inside a VHD

Double brackets. Outer is the VHD file, inner is the WIM inside it. This is how a recovery door and an OS door can be siblings on one menu:

```cmd
bcdedit /set {guid} device ramdisk=[[F:]\Vhdx\Recovery.VHDX]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {guid} osdevice ramdisk=[[F:]\Vhdx\Recovery.VHDX]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {guid} winpe Yes
bcdedit /set {guid} detecthal Yes
```

## Resume object hunting hiberfil

```cmd
bcdedit /set {resume-guid} device partition=C:
bcdedit /set {resume-guid} filepath locate=\hiberfil.sys
```

## Paths with spaces

Quote the whole device value. bcdedit output will not show the quotes back, but they are what makes it take:

```cmd
bcdedit /set {guid} device "vhd=[G:]\WindowsImageBackup\YourPC\Backup DATE TIME\disk.vhdx"
bcdedit /set {guid} osdevice "vhd=[G:]\WindowsImageBackup\YourPC\Backup DATE TIME\disk.vhdx"
```

## See the stores nobody looks at

```cmd
bcdedit /enum firmware
bcdedit /enum bootapp
bcdedit /enum all /v
bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum all
```

## The one that does not work

Tested, auto repair loop. Locate wants a file path to hunt for, not a volume identity:

```cmd
bcdedit /set {current} device locate=\\?\Volume{GUID}\Device\HardDiskVolume5
```

## Credential Manager says access denied

> **Buyer beware:** the `takeown` / `icacls` commands in this section and below reset ownership and permissions on the named folder. They are scoped to one service folder at a time on purpose. Run them exactly as written, admin CMD, on the folder named — do not widen them to `C:\Users`, `C:\ProgramData`, or a whole drive. Resetting permissions broadly can break profile isolation and re-break the services you are fixing. If you are not sure the folder is the problem, stop and check first.

Reset ownership and permissions on the Vault folder. Run admin CMD:

```cmd
takeown /f "%ProgramData%\Microsoft\Vault" /r /d y
icacls "%ProgramData%\Microsoft\Vault" /reset /t /c
icacls "%ProgramData%\Microsoft\Vault" /inheritance:e /t /c
```

## Five-minute "Please wait" that is not your boot chain

If you hear desktop sounds and then sit on "Please wait," boot already finished. EFI, boot manager, and winload are done. Windows is alive and waiting on services. Check the boot times in Event Viewer (Diagnostics-Performance, Event 100): if they land on almost exactly the same ~300 seconds every time, that is timeout arithmetic, not slow storage. Nothing struggles to exactly five minutes three boots in a row. Something waits.

One culprit worth checking before you blame your BCD: Windows Search failing to start because a privilege it requires does not exist in the service account configuration (error 1297). Ask the service what it needs:

```cmd
sc qprivs WSearch
net start WSearch
```

WSearch asks for privileges including `SeTcbPrivilege` and `SeAssignPrimaryTokenPrivilege`. If `net start` answers 1297, the service account has lost rights it needs, and Search sits in the logon path through SearchHost, Start search, and shell integration, so the wait lands on your desktop. Repairing Search's service rights fixed this exact five-minute wait on a machine where everyone wanted to blame the boot chain. Fix the service, not the EFI.

If `net start WSearch` answers system error 5, access denied, it is the same family as Credential Manager: a folder permission. Reset the one folder the service itself uses:

```cmd
takeown /f "%ProgramData%\Microsoft\Search" /r /d y
icacls "%ProgramData%\Microsoft\Search" /reset /t /c
icacls "%ProgramData%\Microsoft\Search" /inheritance:e /t /c
net start WSearch
```

## "Portable workstation" errors in VHDX land

Windows Backup and friends refuse because the OS thinks it is a portable/Windows To Go install. Common on VHDX boots. Clear the flag, reboot, try again:

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Control" /v "PortableOperatingSystem" /t REG_DWORD /d 0 /f
```

## Common VHDX questions

**Duplicate boot entries keep breeding.** Quit using the `/f UEFI` switch. Every `bcdboot /s ... /f UEFI` registers another firmware entry. Once a VHD has its EFI, only `bcdboot \Windows` after that. Re-running `/s /f` on a VHD with recovery enabled can put it in a repair loop, and then it is garbage, throw it away.

**reagentc says enabled but WinRE does not work.** Reset the reagentc image path for their drive:

```cmd
reagentc /setreimage /path R:\Recovery\WindowsRE /target C:\Windows
reagentc /enable
reagentc /info
```

Index belongs to the push-button reset image, not WinRE. `/setreimage` is path only; `/setosimage` is path plus index:

```cmd
reagentc /setosimage /path R:\RecoveryImage /index 1 /target C:\Windows
```

A new WinRE WIM needs the main OS set to it, or `/enable` reports success and stays disabled.

**Can I nest VHDXs?** Not very well, and they won't boot if that's your intent. EFI VHDXs nest deep and BCD boot finds them. An OS inside another VHD loads differently.

**Clone won't boot.** Your clone is of a live hard drive and it matches the VHDX you are trying to boot, so it gets confused and fails. Same identity, two claimants. Safest first move: offline the twin, so only one claimant is present. Permanent fix: change the clone's disk signature, then re-point any BCD entries that referenced the old identity and verify with `bcdedit /enum` before rebooting.

```cmd
diskpart
list disk
select disk X
uniqueid disk
uniqueid disk id=XXXXXXXX
```

## Access denied on a service folder

Orphaned SIDs from a previous install or clone sit at the top of the ACL, and the service dies with access denied even though you are Administrator. Do not reset all of `C:\Users` or `C:\ProgramData`. Reset the one folder the service itself uses. Credential Manager (`%ProgramData%\Microsoft\Vault`) and Windows Search (`%ProgramData%\Microsoft\Search`) are above. The other usual suspects:

Windows Update — stop the services first:

```cmd
net stop wuauserv
net stop bits
takeown /f "%SystemRoot%\SoftwareDistribution" /r /d y
icacls "%SystemRoot%\SoftwareDistribution" /reset /t /c
icacls "%SystemRoot%\SoftwareDistribution" /inheritance:e /t /c
net start bits
net start wuauserv
```

Cryptographic Services:

```cmd
net stop cryptsvc
takeown /f "%SystemRoot%\System32\catroot2" /r /d y
icacls "%SystemRoot%\System32\catroot2" /reset /t /c
icacls "%SystemRoot%\System32\catroot2" /inheritance:e /t /c
net start cryptsvc
```

Your own folders after a reinstall or clone, same two lines instead of clicking through Security dialogs:

```cmd
takeown /f "D:\TargetFolder" /r /d y
icacls "D:\TargetFolder" /reset /t /c /q
```

## Networking fixes, mild to full reset

Start mild. A forced bad public DNS server (something set your DNS to a resolver that is dead, hijacked, or lying) looks like "internet is down" when only name resolution is. Check what you are actually using:

```cmd
ipconfig /all
nslookup example.com
nslookup example.com 1.1.1.1
```

If the second lookup works and the first does not, your DNS is the problem, not your connection. Set a known-good resolver on the adapter, or clear the forced one back to automatic:

```cmd
netsh interface ip set dns name="Ethernet" source=dhcp
netsh interface ip set dns name="Ethernet" static 1.1.1.1
netsh interface ip add dns name="Ethernet" 8.8.8.8 index=2
```

Full reset ladder, in order. Release and renew the lease, clear the ARP cache, purge and reload the NetBIOS name cache, flush and re-register DNS:

```cmd
ipconfig /release
ipconfig /renew
arp -d *
nbtstat -R
nbtstat -RR
ipconfig /flushdns
ipconfig /registerdns
```

Still broken after that, the stack itself:

```cmd
netsh winsock reset
netsh int ip reset
```

Reboot after the stack reset. And if networking only works after booting another OS first, suspect the adapter's early initialization — driver provenance matters, a WIMBoot with known drivers beats a Frankenbuild with mystery ones.
