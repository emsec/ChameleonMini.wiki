Welcome to the ![](https://raw.github.com/wiki/emsec/ChameleonMini/Images/Chameleon-Logo.png) Project
===
![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/Chameleonmini_Lizzard.png)

The latest version of the Chameleon is termed **ChameleonMini**. The cost-efficient device comes in a small credit-card form factor and is packed with various features. 

***Breaking News***
Finally we made it: We aim to release a revised version of ChameleonMini with improved features, e.g., active RFID reader to clone cards autonomously, in a [Kickstarter Project](http://www.kasper-oswald.de/kickstarter).
The Project ends Fr, 26. Feb 2016, 17:01 CET, so make sure to spread the word and support the future of ChameleonMini, soon!

[Collection of new (2016) KAOS Videos about the latest ChameleonMini Revision G](http://www.dailymotion.com/ChameleonMini)


![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/ChameleonMini_small.jpg)

**ChameleonMini** is a versatile emulator for contactless smartcards compliant to ISO 14443 and ISO 15693. The freely programmable platform can create perfect clones of various existing commercial smartcards, including cryptographic functions and the Unique Identifier (UID). It can be employed to assess security aspects in RFID and NFC environments in different attack scenarios, such as replay or relay attacks, sniffing of RFID communication, or functional tests of RFID equipment. The firmware of **ChameleonMini** can be programmed via USB bootloader. A convenient user interface allows to configure its behavior and update the settings and content of up to eight internally stored contactless cards via USB port. During normal operation, an integrated button enables user interaction.

The Chameleon Project has been started by the [*Chair for Embedded Security*](http://www.emsec.rub.de/chair/home/) at the Ruhr University in Bochum, Germany. The whole project is published under an open-source license to let everyone benefit from the work that has been done so far. All information required to build your own ChameleonMini is available in the code repository. If you prefer a ready-assembled, pre-programmed and tested device, please contact [KAOS](http://www.kasper-oswald.de).

We are always looking forward to any means of contributing or contacting us. If you find RFID systems worldwide where **ChameleonMini** is useful, please let us know: Feel free to send us pics and videos, we will then summarize all practical use cases here on github.

We thank Simon Küppers for his skilled, affectionate and very professional development, for the great design of the MiniChameleon, the outstanding documentation and lots of useful gimmicks and improvements.

![ChameleonMini Family](https://raw.github.com/wiki/emsec/ChameleonMini/Images/ChameleonMini_family_small.jpg)

Features of the current Revision E
---
* Firmware support for ISO14443A Codec
* Firmware support for Mifare Classic 1K and (limited) 4K emulation (4 and 7-byte UID)
* Firmware support for Mifare Ultralight
* Hardware support for ASK modulation (Both 10% and 100%) to cover almost any card standard available
* Hardware support for ASK and BPSK load modulation using a subcarrier
* Modular firmware structure allows for easy expandability of other cards and standards
* Support for quick and reliable firmware update via Atmel DFU bootloader, thus programming hardware is required only once
* Can be controlled using a fully documented AT-like command set via CDC using the [LUFA USB stack](http://www.fourwalledcubicle.com/LUFA.php)
* Up to eight virtualized cards with a size of up to 8 kB per card can be stored in the non-volatile memory of ChameleonMini
* Most settings can be triggered just by pressing the button
* Card contents can be easily uploaded and downloaded by means of the command line and X-MODEM
* Thus allowing the ChameleonMini to be interfaced with standard terminal software as well as user written scripts and applications

Further information can be found in the [doxygen documentation](http://htmlpreview.github.io/?https://github.com/emsec/ChameleonMini/blob/master/Doc/Doxygen/html/index.html).

Videos
---
* [September 2015: ChameleonMini in the Moscow Metro](https://www.youtube.com/watch?v=MFSUhXVWZ9I)
* [December 2014: Talk about electronic locks](https://www.youtube.com/watch?v=nKkWq2tSnOk) (ChameleonMini demo towards the end)
* [February 2014: Emulate Contactless Payment Cards](http://youtu.be/n6mDucWv88k)
* [Emulating NFC tags with ChameleonMini](https://youtu.be/JvXSc0XV3ys?t=85)
* [29c3: Milking the Digital Cash Cow](http://www.youtube.com/watch?v=Y1o2ST03O8I)


Papers
---
* Attacking commercial PUF-based RFID tags with ChameleonMini [slides](https://www.cryptoexperts.com/ches2015/slides/day3/session2/talk2.pdf), [paper](https://www.emsec.rub.de/media/crypto/veroeffentlichungen/2015/06/17/beckerChes2015.pdf)
* [Paper describing the "Chameleon" (previous version)](http://www.emsec.rub.de/research/publications/chameleon-versatile-emulator-contactless-smartcard/)
* [Security Analysis Of Pervasive Wireless Devices](https://www.emsec.rub.de/media/attachments/files/2012/11/timo_phd_thesis.pdf)
* [An Embedded System for Practical Security Analysis of Contactless Smartcards](https://www.emsec.rub.de/media/crypto/veroeffentlichungen/2011/01/29/embedded_system.pdf)



Related Links
---
* [ChameleonMini on hackaday](http://hackaday.com/2013/12/28/chameleon-emulates-contactless-smart-cards/)
* [ATMEL Bits & Pieces from the Embedded Design World News, Insights & Tips](http://atmelcorporation.wordpress.com/2013/12/31/emulating-contactless-smart-cards-with-the-atxmega192a3/)
* MiniChameleon in the [German Press](http://www.abendblatt.de/ratgeber/wissen/article2189638/Forscher-entdecken-Mini-Chamaeleon-und-sorgen-sich-bereits.html) :)



First Test of Revision E
---
![RevE Test](https://raw.github.com/wiki/emsec/ChameleonMini/Images/RevE-Test.jpg)


