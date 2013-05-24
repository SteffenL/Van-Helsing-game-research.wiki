(WORK IN PROGRESS)

Keep the game "The Incredible Adventures of Van Helsing" running in the background if you want to!

If you run the game in windowed mode, the main window will be hidden when you switch to another window.

## Patching code

Use Spy++ to find the windows's WindowProc.

Window title: `The Incredible Adventures of Van Helsing`.  
Class: `CORETECH2`.

### Find code
```
Executable modules, item 0
  Base = 00170000 (main)
  Size = 01499000 (21598208.)
  Entry = 00802E8E
  Name = VanHelsing_x86
  Type =
  File version = 1, 0, 0, 1
  Static links = ADVAPI32, d3d9, d3dx9_43, GDI32, KERNEL32, ole32, PhysXCooking, PhysXLoader, SHELL32, steam_api, USER32, VERSION, WINMM, WMVCore, WS2_32, XINPUT1_3
  Path = D:\Program Files (x86)\Steam\steamapps\common\The Incredible Adventures of Van Helsing\VanHelsing_x86.exe
```

Conditional breakpoint on the [`WindowProc`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633573(v=vs.85\).aspx): `(dword [esp+8] == 1c) && (dword [esp+c] == 0)`  
Explanation: `(uMsg == WM_ACTIVATEAPP) && (wParam == FALSE)`

```
CPU Disasm
Address   Hex dump                 Command                                      Comments
006866A2      8B75 10              mov     esi, dword ptr ss:[ebp+10]           ; wParam, case 1C of switch VanHelsing_x86.686657
006866A5      83FE 01              cmp     esi, 1
006866A8      75 26                jne     short 006866D0                       ; Window was deactivated?
006866AA      803D 14689F00 00     cmp     byte ptr ds:[9F6814], 0
006866B1      74 6C                je      short 0068671F
```

### Patch memory
```
CPU Disasm
Address   Hex dump                 Command                                      Comments
006866A2      C605 14689F00 01     mov     byte ptr ds:[9F6814], 1
006866A9      90                   nop
```

### Patch exe
```
File D:\Program Files (x86)\Steam\steamapps\common\The Incredible Adventures of Van Helsing\VanHelsing_x86.exe
Address   Hex dump          Command                                  Comments
00515AA2   C605 14689F00 01 mov     byte ptr ds:[9F6814], 1
00515AA9   90               nop
```