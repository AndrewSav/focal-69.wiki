There was a missing feature from Focal-69. It's not in the manual, but you can test it in the emulator.
Focal does not have string variables, but sometimes it might be advantageous to map string that is received by `ASK` statement to a number, so that it's possible to compare them.

In order to allow code like this:

```
10.10 A "ARE YOU SURE (YES/NO)" A
10.20 I (A-0YES) 10.30,10.40,10.30
10.30 T "YOU ARE NOT SURE"; R
10.40 T "YOU ARE SURE"
```

focal-69 interprets strings starting with 0 as numbers. Then it interprets letter as digits, A as 1, B as 2, and so on and so forth until Z, which is 26:

```
*T 0A, 0Z
=    1.0000=   26.0000*

*T %7.0 0ZA
=     261*
```
In the latest example since Z=26 and A=1, 26*10+1 = 261.

One notable exception is E, it's still used as the order:

```
*T %7.0 0ZEB
=    2600*
```

Here we have 26E+2 = 2600

The `ASK` statement does not require a string to start with 0 to be mapped to a number, this is always done automatically.

This behaviour can be tested with PSP-8 simulator:

- [PDP-8 Simulator](https://github.com/simh/simh)
- [Focal-69 ROM for PDP-8](http://simh.trailing-edge.com/software.html)
