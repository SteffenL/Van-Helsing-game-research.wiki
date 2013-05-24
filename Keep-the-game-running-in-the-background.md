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
Address   Hex dump                   Command                                           Comments
016D66A2      8B75 10                mov     esi, dword ptr ss:[ebp+10]                ; bWasActivated = wParam, case 1C of switch VanHelsing_x86.16D6657
016D66A5      83FE 01                cmp     esi, 1
016D66A8      75 26                  jne     short 016D66D0                            ; !bWasActivated?
016D66AA      803D 1468A401 00       cmp     byte ptr ds:[1A46814], 0
016D66B1      74 6C                  je      short 016D671F
```

### Patch
We need a code cave for this.

```
CPU Disasm
Address   Hex dump                   Command                                           Comments
016D66A2    E8 12E82200              call    cave
016D66A7    90                       nop
```

### Cave
```
CPU Disasm
Address   Hex dump                   Command                                           Comments
01904EB9      3E:807D 10 00          cmp     byte ptr ds:[ebp+10], 0                   ; bWasActivated (wParam)
01904EBE      75 09                  jne     short 01904EC9                            ; Window activated?
01904EC0      8B14E4                 mov     edx, dword ptr ss:[esp]                   ; Get return address
01904EC3      8B52 05                mov     edx, dword ptr ds:[edx+5]                 ; bIsActive (or something)
01904EC6      C602 01                mov     byte ptr ds:[edx], 1                      ; bIsActive = true
01904EC9      BE 01000000            mov     esi, 1                                    ; bWasActivated = true (let's say window was activated)
01904ECE      83FE 01                cmp     esi, 1
01904ED1      C3                     retn
01904ED2      8B75 10                mov     esi, dword ptr ss:[ebp+10]                ; Original code: bWasActivated = wParam
01904ED5      83FE 01                cmp     esi, 1
01904ED8      C3                     retn
```