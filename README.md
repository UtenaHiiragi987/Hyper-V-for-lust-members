# Hyper-V-for-lust-members
how to disable hyper-v

disable SVM in bios on AMD cpu's. For intel vt-x and anything named virtualization etc etc

Run in power shell as admin
```
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -NoRestart
Disable-WindowsOptionalFeature -Online -FeatureName Containers -NoRestart
```

cmd as admin 

```
bcdedit /set hypervisorlaunchtype off
bcdedit /set vsmlaunchtype off
```



Check if windows hello pin is off. If not make sure to sign in with your Microsoft account

Run in powershell:

```
# Delete VBS and Device Guard registry flags
REG DELETE "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v "EnableVirtualizationBasedSecurity" /f
REG DELETE "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v "RequirePlatformSecurityFeatures" /f
REG DELETE "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v "Locked" /f
REG DELETE "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity" /f
REG DELETE "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v "LsaCfgFlags" /f

# Delete Code Integrity policy if present
del "$env:windir\System32\CodeIntegrity\SIPolicy.p7b" -ErrorAction SilentlyContinue

# Mount EFI partition and stage SecConfig.efi
$FreeDrive = ls function:[s-z]: -n | ?{ !(test-path $_) } | random
mountvol $FreeDrive /s
Copy-Item "$env:windir\System32\SecConfig.efi" "$FreeDrive\EFI\Microsoft\Boot\SecConfig.efi" -Force

# Create BCD boot entry for one-time opt-out execution
bcdedit /create "{0cb3b571-2f2e-4343-a879-d86a476d7215}" /d DGOptOut /application osloader
bcdedit /set "{0cb3b571-2f2e-4343-a879-d86a476d7215}" path \EFI\Microsoft\Boot\SecConfig.efi
bcdedit /set "{0cb3b571-2f2e-4343-a879-d86a476d7215}" loadoptions "DISABLE-LSA-ISO,DISABLE-VBS"
bcdedit /set "{0cb3b571-2f2e-4343-a879-d86a476d7215}" device partition=$FreeDrive
bcdedit /set "{bootmgr}" bootsequence "{0cb3b571-2f2e-4343-a879-d86a476d7215}"

# Unmount EFI partition
mountvol $FreeDrive /d

```


Restart your pc. When prompted on restart select disable to both popups to disable vbs 

Run lust :)





