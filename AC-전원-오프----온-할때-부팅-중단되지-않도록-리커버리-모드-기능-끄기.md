참고: https://forum.ethereum.org/discussion/10443/how-to-disable-recovery-mode-in-windows-10
```
   > bcdedit /set bootstatuspolicy ignoreallfailures
   > bcdedit /set recoveryenabled No
   > bcdedit /set {default} bootstatuspolicy ignoreallfailures
   > bcdedit /set {default} recoveryenabled No
```