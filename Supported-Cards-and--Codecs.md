This page shows which codecs / cards are supported by the Chameleon hardware and software.

# Emulation
| Card | used codec | codec support (hardware) | codec support (software) | application layer support | notes
| - | :-: | :-: | :-: | :-: | -
| any non 13.56&nbsp;MHz tag | | NO | NO | NO | 
| Mifare Ultralight | ISO 14443 A 106&nbsp;kbit/s | yes | yes | yes |
| Mifare Ultralight EV1 | ISO 14443 A 106&nbsp;kbit/s | yes | yes | yes |
| Mifare Classic 1K/4K 4B/7B | ISO 14443 A 106&nbsp;kbit/s | yes | yes | yes |
| Mifare DESFire | ISO 14443 A with higher data rates | low bit rate yes, possibly also higher bit rates | only low bit rate | yes | 
| Mifare DESFire EV1 | ISO 14443 A with higher data rates | low bit rate yes, possibly also higher bit rates | only low bit rate | yes | backward compatible
| Mifare DESFire EV2 | ISO 14443 A with higher data rates | low bit rate yes, possibly also higher bit rates | only low bit rate | yes | backward compatible
| Mifare PLUS | ISO 14443 A with higher data rates | low bit rate yes, possibly also higher bit rates | only low bit rate | no |
| any NTAG | ISO 14443 A 106&nbsp;kbit/s | yes | yes | no |
| LEGIC prime | LEGIC prime / ISO 14443 A / ISO 15693 | probably / yes / yes | no / yes / [work in progess](https://github.com/emsec/ChameleonMini/pull/136) | no |
| HID iCLASS | 125 kHz / ISO 15693 / ISO 14443 B | no / yes / yes | no / yes / no | no |
| ePass | ISO 14443 A / B | yes (possibly also higher data rates) / yes | only low bit rate / no | no |
| any ISO 15693 | ISO 15693 | yes | yes | yes |

# Sniffing
| codec | codec support (hardware) | codec support (software) | application layer support | notes
| - | :-: | :-: | :-: | -
| any non 13.56&nbsp;MHz codec | NO | NO | NO | 
| ISO 14443 A 106&nbsp;kbit/s | PCD->PICC direction yes, possibly other direction also | currently only PCD->PICC direction | yes |
| ISO 14443 A higher datarates | possibly | no | basically the same like for lower data rates |
| ISO 15693 | yes | VCD->VICC yes, VICC->VCD only single subcarrier | not yet | [configurable threshold in work](https://github.com/emsec/ChameleonMini/issues/312) | 

# Reader
| Card | used codec | codec support (hardware) | codec support (software) | application layer support | notes
| - | :-: | :-: | :-: | :-: | -
| any non 13.56&nbsp;MHz tag | | NO | NO | NO | 
| Mifare Ultralight | ISO 14443 A 106&nbsp;kbit/s | yes | yes | yes | command `dump_mfu`
| Mifare Classic 1K/4K 4B/7B | ISO 14443 A 106&nbsp;kbit/s | yes | yes | no | no command for reading a MF classic card implemented yet, cryptographic functions already implemented
| Mifare DESFire | ISO 14443 A with higher data rates | low bit rate yes, possibly also higher bit rates | only low bit rate | no | no command for reading implemented yet, cryptographic functions work on progress
