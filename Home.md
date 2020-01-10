Welcome to the ![](https://raw.github.com/wiki/emsec/ChameleonMini/Images/Chameleon-Logo.png) Project
===
The Chameleon Project has been started by the [*Chair for Embedded Security*](http://www.emsec.rub.de/chair/home/) at the Ruhr University in Bochum, Germany. More than 1700 backers on [kickstarter](https://www.kickstarter.com/projects/1980078555/chameleonmini-a-versatile-nfc-card-emulator-and-mo?lang=de) made it possible for [KAOS](http://www.kasper-oswald.de) to develop the improved Revision G of the ChameleonMini. The whole project is published under an open-source license to let everyone benefit from the work that has been done so far.

For ordering a ChameleonMini directly from its creators, please use our [webshop](https://shop.kasper.it/).

![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/RevG-top.JPG)

**Introducing the new ChameleonMini Revision G:**
- Have you ever wondered how contactless card systems, e.g., used for door openers and micro payments, work and whether they provide protection against digital fraud?
- Did you ever want to check the security level of an NFC / RFID access control system?
- Do you want to develop your own NFC tag or contactless card, including your own state machine and security algorithms, or even your own physical specification for an RFID system?

These and many more applications were the reason for the "birth"  of ChameleonMini: a versatile NFC emulator, log tool, and a basic RFID reader.

The credit-card shaped ChameleonMini is a versatile tool for practical NFC and RFID security analysis, compliance and penetration tests, and various end-user applications. The freely programmable platform can create perfect clones of various existing commercial smartcards, including cryptographic functions and the Unique Identifier (UID). It can be employed to assess security aspects in RFID and NFC environments in different attack scenarios, such as replay or relay attacks, state restoration attacks, sniffing of NFC communication, or functional tests of RFID equipment. New firmware for the ChameleonMini can be comfortably uploaded via a USB bootloader. A convenient, human-readable command set allows to configure its behavior and update the settings and content of up to eight internally stored, virtualized contactless cards. During battery-powered stand-alone operation, the integrated buttons and LEDs enable user interaction and feedback.

![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/RevG-boarddetail.JPG)

**Hardware**

The new hardware supports Amplitude-Shift Keying (ASK) modulation (10% and 100%), can generate ASK or Binary Phase-Shift Keying (BPSK) load modulation with a subcarrier, and can decode the requests of an NFC reader. Thus, the ChameleonMini hardware is capable to emulate various ISO 14443, NFC, and ISO 15693 cards, as well as other types of RFID transponders operating at 13.56 MHz. Cards that the ChameleonMini can emulate in principle include: NXP Mifare Classic, Plus, Ultralight, Ultralight C, ntag, ICODE, DESfire / DESfire EV1, TI Tag-it, HID iCLASS, LEGIC Prime and Advant, Infineon my-d, and many other NFC tags. Note that the inital firmware only supports a subset of these tags.

The ChameleonMini Rev.G hardware comprises a PCB antenna, which can be driven by power transistors on the board to generate a 13.56 MHz RFID field. This will allow the Rev.G to work as a basic active RFID reader. An on-board Li-Ion battery can be recharged via USB.

We are always looking forward to any means of contributing or contacting us. If you find RFID systems worldwide where **ChameleonMini** is useful, please let us know: Feel free to send us pics and videos, we will then summarize all practical use cases here on github. You can contact us by writing to chameleon@kasper-oswald.de.

![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/RevG-workbench.JPG)

Features of the current Revision G
---
* Firmware support for ISO14443A Codec (emulation and reader)
* Firmware support for Mifare Classic 1K and 4K emulation (4 and 7-byte UID)
* Firmware support for Mifare Ultralight emulation
* Hardware support for ASK modulation (Both 10% and 100%) to cover almost any card standard available
* Hardware support for ASK and BPSK load modulation using a subcarrier
* Modular firmware structure allows for easy expandability of other cards and standards
* Support for quick and reliable firmware update via Atmel DFU bootloader, thus programming hardware is required only once
* Can be controlled using a fully documented AT-like command set via CDC using the [LUFA USB stack](http://www.fourwalledcubicle.com/LUFA.php)
* Up to eight virtualized cards with a size of up to 8 kB per card can be stored in the non-volatile memory of ChameleonMini
* Card contents can be easily uploaded and downloaded by means of the command line and X-MODEM
* UID of ISO14443A cards can be obtained easily in reader mode
* Identifying the type (Mifare Ultralight, Mifare Classic 1k etc.) of ISO14443A cards is also possible in reader mode
* Transparent/manual ISO14443A reader: send custom bit strings and obtain the cards answer 
* Thus allowing the ChameleonMini to be interfaced with standard terminal software as well as user written scripts and applications

Videos
---
* [Collection of new (2016) KAOS Videos about the latest ChameleonMini Revision G](http://www.dailymotion.com/ChameleonMini)
* [Talk of Timo on ACM CCS with ChameleonMini RevG, starting after minute 33](https://www.youtube.com/watch?v=GNCFUQfK1yI)
* [Authenticating at e-mobility stations in Germany](https://twitter.com/OCCloud/status/906914234264702976)
* [34C3 talk about German e-mobility stations](https://media.ccc.de/v/34c3-9092-ladeinfrastruktur_fur_elektroautos_ausbau_statt_sicherheit#video&t=750)
* [36C3 talk about hacking an NFC toy](https://media.ccc.de/v/36c3-108-hacking-an-nfc-toy-with-the-chameleonmini)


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
* [Heise article about the 34C3 talk about German e-mobility stations](https://heise.de/-3928264)
* MiniChameleon in the [German Press](http://www.abendblatt.de/ratgeber/wissen/article2189638/Forscher-entdecken-Mini-Chamaeleon-und-sorgen-sich-bereits.html) :)
* [ChameleonMini Workshop at 36C3](https://events.ccc.de/congress/2019/wiki/index.php/Session:ChameleonMini_Workshop)


![ChameleonMini](https://raw.github.com/wiki/emsec/ChameleonMini/Images/Chameleonmini_Lizzard.png)
