# What?

**RFIDler** is an open-source hardware, software and firmware platform for RFID/Prox. Currently it operates in the LF band (generally 125/134 KHz), but we have plans to implement HF (13.56 MHz) as well.

It is mostly software defined, with an analogue circuit providing the baseband communication to external tags & readers.

It implements the following basic features:

* READ
* WRITE
* EMULATE
* SNIFF

and is intended as a general purpose tool for examining and manipulating all tag types that operate in this frequency range.

Its extremely flexible and modular software design allows new tag types to be easily added, and the software controlled hardware allows for any modulation scheme to be reliably supported.

# Why?

**RFIDler** was created primarily as a tool for security researchers, to allow quick and easy implementation of widely known techniques for cloning and emulating insecure prox tags. It grew in capabilities during development to the point that it can now also be used as a replacement for many LF reader/writers, and could even provide a complete standalone access control solution.

# Who?
**RFIDler** was created by [Aperture Labs Ltd.](http://aperturelabs.com) as a [Kickstarter](https://www.kickstarter.com/projects/1708444109/rfidler-a-software-defined-rfid-reader-writer-emul/) project.

# How?
The user manual lives here: [How](https://github.com/ApertureLabsLtd/RFIDler/wiki/How)