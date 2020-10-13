## 3.1
## 1. Hver er munurinn á Arduino Uno og Raspberry Pi, nefndu helstu atriði?
* Helsti munurinn á milli þeirra er Arduino er microcontroller borð en hindberjum pi er lítill tölva. Þannig er Arduino bara hluti af Raspberry Pi. Raspberry Pi er góður í hugbúnaðarforritum en Arduino gerir vélbúnaðarverkefni einföld.

## 2. Hvenær og afhverju getur það verið gagnlegt að tengja Arduino og Raspberry Pi saman? Komdu með dæmi.
* Til að sinna hlutum eins og notendaviðmóti, nettengingum, netþjónum ofl.

# 3.2:

## mynd 

![mynd](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.2.jpg)

## kóði

[arduino kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.2.ino)

[python kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.2.py)

# 3.3:

## myndbond 

[myndband](https://youtu.be/n0Dv-SNzGDQ)


## kóði

[arduino1 kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.3.ino)

[python1 kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.3.py)

# 3.4:

## kóði 

[python2 kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.4.py)

![mynd](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/Verk3.4.jpeg)

# 3.5:

## myndbond

[mundbond](https://youtu.be/V583EKF6ndY)

## kóði 


[python kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.5.py)

# 3.8:

## 1. Hvað er SPI
* Serial Peripheral Interface (SPI) er tengibúnaður sem er almennt notaður til að senda gögn milli örstýringar og lítilla jaðartækja eins og vaktaskrár, skynjara og SD korta. Það notar aðskildar klukku- og gagnalínur ásamt völdum línu til að velja tækið sem þú vilt tala við.
1. kosti:
* Það hefur fullkominn sveigjanleika fyrir bitana sem fluttir eru þ.e.a.s ekki takmarkað við 8 bita orð.
* Það hefur mjög einfalt tengi vélbúnaðar.
* Ekki takmarkað við neinn hámarkshraða klukku, sem gerir mögulega háan hraða kleift
* Það styður marga þræla
* Það styður full tvíhliða samskipti.
* Það hefur eitt einstakt strætómerki á hvert tæki sem kallast flísaval og öllum öðrum merkjum er deilt.
* Enginn háttur á gerðardómi.
* Það hefur enga senditæki er þörf.
2. ókostir:
* Það þarf meiri pinna á IC-pakka til að bera saman við I²C.
* Það styður ekki heitt skipti (með því að bæta við hnútum).
* Það styður aðeins eitt aðal tæki.
* Engar villuleiðbeiningar.
* SPI þarf venjulega aðskilin SS línur við hvern þræll, sem getur verið vandasamt ef þörf er á fjölmörgum þrælum.

## 2.Hvenær er betra að nota SPI fremur en Serial Ports (TX og RX)?
* SPI is better for high speed and lower power applications. It is also better when you need to use multiple slaves. It is better able to synchronize information it sends and is able to send and receive at the same time.

## 3.Hver er helsti munurinn á SPI og I2C og hvenær myndir þú frekar nota SPI?
### I2C                                                                                                                     
    1. I2C can be multi-master and multi-slave, which means there can be more than one master and slave attached to the I2C bus.
    2. I2C is a half-duplex communication protocol.
    3. I2C is slower than SPI.
### SPI 
    1. SPI can be multi-save but does not a multi-master serial protocol, which means there can be only one master attached to the SPI bus.
    2. SPI is a full-duplex commination protocol.
    3. In comparison to I2C, SPI is faster.
     
# 3.9 

## mynd 

![mynd](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/verk3.9.jpg)

[trans kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/tran.py)

[rev kóði](https://github.com/OmarAltabbaa/VESM_VERK_3/blob/main/rsv.py)