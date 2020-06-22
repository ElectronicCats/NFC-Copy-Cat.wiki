Once you have installed the arduino core, you have available [examples by Salavador Mendoza](https://salmg.net/2020/04/13/nfc-copy-cat-magstripe-nfc/) and that he explains in his blog.

All examples are found in this repository in the folder [Examples](https://github.com/ElectronicCats/NFC-Copy-Cat/tree/master/Examples)

For all the examples you must have in your sketch the following configuration

**If using the breakout with SPI, define the pins for SPI communication.**

`#define PN532_SCK  (17)`

`#define PN532_MOSI (16)`

`#define PN532_SS   (18)`

`#define PN532_MISO (19)`

**For Magpoof coil**

`#define L1         (14)  //LED1`

`#define L2         (5)   //LED2`

`#define L3         (4)   //LED3`

**For Buttons**

`#define MPIN       (28) //MagsSpoof Button`

`#define NPIN       (27) //NFC Button`

Example List:
* [MagSpoof](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/MagSpoof/MagSpoof.ino): This example demonstrates how to use NFC Copy Cat as Magspoof magnetice stripe
* [NFCopy-CheckPDOL](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/NFCopy-CheckPDOL/NFCopy-CheckPDOL.ino): Example to read a Visa NFC card 
* [NFCopy-MSD](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/NFCopy-MSD/NFCopy-MSD.ino): Example to replay a Visa MSD transaction by NFC using a static value.
* [NFCopy-ReadCard](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/NFCopy-ReadCard/NFCopy-ReadCard.ino): Example to read a Visa NFC card  
* [Read_replay_spoof](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/Read_replay_spoof/Read_replay_spoof.ino): Example to extract track 2 from a NFC transaction and emulate a Visa MSD transaction or spoof magnetic data with MagSpoof 
* [iso14443a_uid](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/iso14443a_uid/iso14443a_uid.ino): This example will attempt to connect to an ISO14443A card or tag and retrieve some basic information about it that can be used to determine what type of card it is.
* [readMifare](https://github.com/ElectronicCats/NFC-Copy-Cat/blob/master/Examples/readMifare/readMifare.ino): This example will wait for any ISO14443A card or tag, and
    depending on the size of the UID will attempt to read from it.

