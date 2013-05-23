## The easy way
Involves patching the launcher, `VanHelsing.exe`.

Open the file in a hex editor and search for the text string "VanHelsing_x64".

In the editor, change "64" into "86".

## Debugging and patching code
Again, target is `VanHelsing.exe`.

Search for references to text string "VanHelsing_x64".
### Code
```
CPU Disasm
Address   Hex dump                 Command                         Comments
00DC11E3      74 07                 je      short 00DC11EC
00DC11E5      68 8C65DC00           push    offset 00DC658C        ; ASCII "VanHelsing_x64.exe"
00DC11EA      EB 05                 jmp     short 00DC11F1
00DC11EC      68 7865DC00           push    offset 00DC6578        ; ASCII "VanHelsing_x86.exe"
```

### Patch
```
CPU Disasm
Address   Hex dump                 Command                         Comments
00DC11E3      EB 07                jmp     short 00DC11EC
00DC11E5      68 8C65DC00          push    offset 00DC658C         ; ASCII "VanHelsing_x64.exe"
00DC11EA      EB 05                jmp     short 00DC11F1
00DC11EC      68 7865DC00          push    offset 00DC6578         ; ASCII "VanHelsing_x86.exe"
```