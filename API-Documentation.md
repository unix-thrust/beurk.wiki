# API Documentation

  - [Debug Mode](#debug-mode)
  - [Ptrace Hooking](#ptrace-hooking)

-------------------------------------------------------------------------------

## Debug mode
The rootkit provides a debug mode, which can be enabled by defining
the **DEBUG_LEVEL** macro at compile time.

_**If enabled, debug mode impacts the hooking library in some points:**_
* _Core debug message are written to **stderr**._
* _BEURK's [uninstallation feature][uninstall] is enabled._
* _Symbols are not stripped from evil hooking library._


#### Enabling debug mode
This macro enables debug mode at compile time.

Usage:
```c
    #define DEBUG_LEVEL (1)
```

* if DEBUG_LEVEL == 1:
    > enable basic debugging
    >
    > E.G: ```[BEURK_INFO]: init() constructor loaded```

* if DEBUG_LEVEL == 2:
    > enable debugging, providing informations about concerned
    > file and line number.
    >
    > E.G: ```[BEURK_INFO<init.c:83>]: init() constructor loaded```


#### Setting default debug output file
The **DEBUG_FILE** macro can be set in order to infer
where debug messages will be written.

Usage:
```c
    #define DEBUG_FILE "/tmp/beurk-rootkit.log"
```

* *Default value:* ```/dev/stderr```


#### Changing debug output file at runtime
The destination file for debug messages can be overridden at runtime,
through the **BEURK_DEBUG_FILE** environment variable.

Note that if the rootkit hasn't been compiled with **DEBUG_LEVEL**,
this option has no effect.

Usage:
```sh
    BEURK_DEBUG_FILE="/dev/stdout" ls -la
```

#### Using the DEBUG() macro

##### Flavour (1st argument)
The debug macro take a `flavour` as first argument, which indicates
what kind of debug message it provides.
If **D_INFO** is provided as flavour, lines will start with '[BEURK_INFO',
while the **D_ERROR** flag outputs lines starting with '[BEURK_ERROR'.

##### Variadic format printf
2nd and following arguments are designed to be used as for printf(3).

Usage:
```c
    DEBUG(D_INFO, "this is an '%s' message", "info");
    DEBUG(D_ERROR, "this is an '%s' message", "error");
```

[uninstall]: #uninstall
[debug]: #debug

-------------------------------------------------------------------------------
## Ptrace Hooking
Enable hooking on [ptrace(2)](http://man7.org/linux/man-pages/man2/ptrace.2.html)
within the rootkit.

> By default, ptrace hooking is **enabled**;


#### Disabling ptrace hooking
This macro disables ptrace hooking at compile time.

Usage:
```c
    #define ENABLE_PTRACE (1)
```
* if ENABLE_PTRACE == 1:
    > enable ptrace hooking (default value)

* if ENABLE_PTRACE == 0:
    > disable ptrace hooking


#### Use cases
Disabling ptrace hooking is a must do while debugging the rootkit
with gdb or similar tools.