# WakeOnLan

<div align="center">

  [![C](https://img.shields.io/badge/language-C-a9bacd)](https://www.c-language.org/ "Link to web page") \
  [![Visual Studio Code](https://img.shields.io/badge/IDE-Visual%20Studio%20Code-0065a9)](https://code.visualstudio.com/ "Link to web page")
  [![Eclipse](https://img.shields.io/badge/IDE-Eclipse-3f3179)](https://www.eclipse.org/ "Link to web page")

</div>

A simple program for sending a magic packet/Wake-On-LAN (WOL) packet to a network card of a computer to wake up the PC.

The used module can be used in C and C++ under Windows and Linux.

## Using

After compiling, the program can be used with various parameters.
Use `.exe` at the end under Windows or without anything under Linux.

The broadcast address of the network or the IP address of the end device should always be used.

```bat
WakeOnLan.exe <-i <"192.168.178.255">> <-m <"FF:FF:FF:FF:FF:FF">> [-p {60000}] [-h] [-s]
```

## Parameter description

| Switch | Description          | Optional |
|:-------|:---------------------|:--------:|
| -i     | Sets the IP address  |          |
| -m     | Sets the MAC address |          |
| -p     | Sets the port        |    x     |
| -h     | Shows this help      |    x     |
| -s     | Mute output          |    x     |

## Compile for Linux

To compile the program, use the Visual Studio Code IDE or the Eclipse IDE. However, you can also build the program from the command line. Run the command from the same folder where you find this README file:

```bash
gcc -Wall -Wextra -O3 -o WakeOnLan-linux-x86-64 ./app/WakeOnLan_c/main.c ./src/wake_on_lan.c -I./inc/ && strip WakeOnLan-linux-x86-64
```

For Linux, [`musl`](https://www.musl-libc.org/how.html) can be used to create a portable version:

```bash
musl-gcc -static -Wall -Wextra -O3 -o WakeOnLan-linux-x86-64-portable ./app/WakeOnLan_c/main.c ./src/wake_on_lan.c -I./inc/ && strip WakeOnLan-linux-x86-64-portable
```

## Compile for Windows

```bat
cmd /c "x86_64-w64-mingw32-gcc -Wall -Wextra -O3 -o WakeOnLan-windows-x86-64.exe ./app/WakeOnLan_c/main.c ./src/wake_on_lan.c -I./inc/ -lws2_32 && strip WakeOnLan-windows-x86-64.exe & exit"
```
