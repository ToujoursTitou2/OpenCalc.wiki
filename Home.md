Welcome to the OpenCalc wiki.

* [Requirements](#Requirements)
* [Verify](#Verify)
* [Installation](#Installation)
* [Operations](#Operations)


<!--Requirements-->
# Requirements
### This section contains all the prerequisites necessary to install and/or use OpenCalc
```
* GCC Compiler
* Make
* Tar
* Unix-Like or GNU/Linux system
* Root permission on your system
```


<!--Verify-->
# Verify
## This section explains how to verify the integrity of the tarball by making sure it has not been tampered with or corrupted.

### Requirements
```
sha256sum
OpenCalc-vX.X.tar.gz
sha256sum.txt
```

### Commands
```
sha256sum -c sha256sum.txt
```

### Expected result(if not, try again)
```
OpenCalc-vX.X.tar.gz: Success
```


<!--Installation-->
# Installation
### This section explains how to install OpenBattery.
```
tar -xvf Opencalc-vX.X.tar.gz
cd OpenCalc
make
```


<!--Operations-->
# Operations
### This section lists OpenCalc supported operations.

| Operation       | Use                                                      |
|----------------|------------------------------------------------------------------|
| addition     | +                                                 |
| substraction     | -                       |
| multiplication     | * |
| division    | /                                           |
| modulo    | %                                         |
| exponent     | ^ |
| square root    | sqr                                          |
| absolute value    | abs                                          |

