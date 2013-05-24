(WORK IN PROGRESS)

If you run the game in windowed mode, the main window will be hidden when you switch to another window.

## Patching code

Use Spy++ to find the windows's WindowProc.

Window title: `The Incredible Adventures of Van Helsing`.  
Class: `CORETECH2`.

### Find code
Attach to target: `VanHelsing_86.exe`.

Conditional breakpoint on the [`WindowProc`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633573(v=vs.85\).aspx): `(dword [esp+8] == 1c) && (dword [esp+c] == 0)`  
Explanation: `(uMsg == WM_ACTIVATEAPP) && (wParam == FALSE)`
```
CPU Disasm
Address   Hex dump                 Command                                      Comments
006866A2      8B75 10              mov     esi, dword ptr ss:[ebp+10]           ; wParam, case 1C of switch VanHelsing_x86.686657
006866A5      83FE 01              cmp     esi, 1
006866A8      75 26                jne     short 006866D0                       ; Window was deactivated?
```

Patch:
```
CPU Disasm
Address   Hex dump                 Command                                      Comments
006866A8      90                   nop                                          ; Let's say the window was activated
006866A9      90                   nop
```