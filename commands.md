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

Reset ownership and permissions on the Vault folder. Run admin CMD:

```cmd
takeown /f "%ProgramData%\Microsoft\Vault" /r /d y
icacls "%ProgramData%\Microsoft\Vault" /reset /t /c
icacls "%ProgramData%\Microsoft\Vault" /inheritance:e /t /c
```
