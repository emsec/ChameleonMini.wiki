Welcome to the ![](https://raw.github.com/wiki/skuep/ChameleonMini/Images/Chameleon-Logo.png) Project
===
*A former [Sourceforge](http://sourceforge.net/p/chameleon14443/home/Home/) project. We now entirely use GitHub!*

**Chameleon** is a versatile emulator for contactless smartcards. It is meant to be a programmable platform to assess security aspects in RFID environments and can be used in different attack scenarios like replay or relay attacks and even for emulating an existing smartcard, thus behaving as a perfect clone of a given card.

The Chameleon Project has been started by the [*Chair for Embedded Security*](http://www.emsec.rub.de/chair/home/) at the German University in Bochum and has been licensed as open source to let everyone benefit from the work that has been done so far. 
We are always looking forward to any means of contributing or contacting us.

For a small demonstration of the Chameleon's capabilities, watch the 29C3 talk "Milking the Digital Cash Cow" by Timo Kasper linked below. 

Also, you should look forward to the 30C3. There will be a talk mentioning the new Chameleon-Mini.

Chameleon-Mini
---
The newest version of the Chameleon is the Chameleon-Mini. It is a small credit-card shaped and feature-packed device cheaply available to everyone.

![](https://raw.github.com/wiki/skuep/ChameleonMini/Images/RevE-Test.jpg)

The whole project is published under a open-source license. See the code repository for all the files that are freely available.

Features:
---
* Firmware support for ISO14443A Codec
* Firmware support for Mifare Classic 1K and 4K emulation
* Hardware support for ASK modulation (Both 10% and 100%) to cover almost any card standard available
* Hardware support for ASK and BPSK load modulation using a subcarrier
* Modular firmware structure allows for easy expandability of other cards and standards
* Support for quick and reliable firmware update via Atmel DFU bootloader, thus programming hardware is required only once
* Can be controlled using a fully documented AT-like command set via CDC using the excellent [LUFA USB stack](http://www.fourwalledcubicle.com/LUFA.php)
* 1MByte of card memory allows for multiple card emulations to reside on the device simultaneously
* These settings can be switched even without a USB connection, just by pressing the button
* Card contents can be easily uploaded and downloaded by means of the command line and X-MODEM
* Thus allowing the Chameleon to be interfaced with standard terminal software as well as user written scripts and applications

Related Publications:
---
* [Paper describing the "Chameleon"](http://www.emsec.rub.de/research/publications/chameleon-versatile-emulator-contactless-smartcard/)
* [Security Analysis Of Pervasive Wireless Devices](https://www.emsec.rub.de/media/attachments/files/2012/11/timo_phd_thesis.pdf)
* [29c3: Milking the Digital Cash Cow](http://www.youtube.com/watch?v=Y1o2ST03O8I)
* [An Embedded System for Practical Security Analysis of Contactless Smartcards](https://www.emsec.rub.de/media/crypto/veroeffentlichungen/2011/01/29/embedded_system.pdf)
