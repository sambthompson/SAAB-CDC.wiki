BlueSaab:
* [blog](http://bluesaab.blogspot.com/)
* [forum](http://bluesaab-forum.2349123.n4.nabble.com/)
* [news/announcements](http://www.facebook.com/BlueSaabCDC)
* designs (schematics and PCB layouts) (check [this forum topic](http://bluesaab-forum.2349123.n4.nabble.com/PCB-and-SCH-files-td4.html) for the latest version):
    * [BlueSaab v5.0](https://www.dropbox.com/sh/u0j9vqowqfld0hy/AABLnSYcV8Qko8dA2LEGo5Hoa?dl=0)
* code repositories (check [this forum topic](http://bluesaab-forum.2349123.n4.nabble.com/Software-releases-f353.html) for the latest release):
    * [Bluetooth module programmer](https://github.com/kveilands/RN52-BT-PRG)
    * [SAAB-CDC](https://github.com/kveilands/SAAB-CDC)

Suppliers:
* [OSH Park](https://oshpark.com/):
    * [Seth's shared projects](https://oshpark.com/profiles/se4587/)
* [Mouser](http://www.mouser.com/):
    * [BoM for BlueSaab v5.0](https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=18daaaaa77) (excluding CDC connector and Amp)
    * [BoM for the Amp daughterboard](https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=7386d4e698)
* [RS Components/Allied Electric](http://www.rs-components.com/) (RN52 modules at lower price than Mouser)
    * [RN52 module with v1.16 firmware](http://www.alliedelec.com/microchip-technology-inc-rn52-i-rm116/70574102/)
* [Connector People](https://www.connectorpeople.com/)
    * [CDC Connector](https://www.connectorpeople.com/Connector/TYCO-AMP-TE_CONNECTIVITY/8/827229-1)
* [Tyco (TE Connectivity)](http://www.te.com/usa-en/home.html)
    * [CDC Connector](http://www.te.com/usa-en/product-827229-1.html)

Tools:
* [Arduino IDE](https://www.arduino.cc/en/Main/Software)
* [AVR Downloader/UploaDEr](http://savannah.nongnu.org/projects/avrdude); source only, but executables also shipped with the Arduino IDE if you have installed this.
* [Xcode](https://developer.apple.com/xcode/) - Mac only, needs recent OS version and additional embedded dev template:
    * [embedXcode](http://embedxcode.weebly.com/download.html) - Basic version only needed, not "+" version.

* [Eagle Light](https://cadsoft.io/)
* [KiCad](http://kicad-pcb.org/download/)

Datasheets:
* [Atmel](http://www.atmel.com/):
    * [ATMEGA328P-15AZ microcontroller](http://www.atmel.com/devices/atmega328p-automotive.aspx) - [PDF](http://www.atmel.com/Images/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)
* [Microchip](http://www.microchip.com/):
    * [RN52 bluetooth module](http://www.microchip.com/wwwproducts/en/RN52) - [PDF](http://ww1.microchip.com/downloads/en/DeviceDoc/70005120A.pdf)
    * [MCP2515-E/SO CAN bus interface IC](http://www.microchip.com/wwwproducts/en/mcp2515) - [PDF](http://ww1.microchip.com/downloads/en/DeviceDoc/21801G.pdf)
* [FTDI](http://www.ftdichip.com/):
    * [FT232RL USB to serial interface IC](http://www.ftdichip.com/Products/ICs/FT232R.htm) - [PDF](http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232R.pdf)
* [Texas Instruments](http://www.ti.com/):
    * [SN65HVD234DR CAN bus tranceiver IC](http://www.ti.com/product/SN65HVD234) - [PDF](http://www.ti.com/lit/ds/symlink/sn65hvd234.pdf)
    * [THS4522 2 channel Op Amp (used on Amp board)](http://www.ti.com/product/THS4522) - [PDF](http://www.ti.com/lit/ds/symlink/ths4522.pdf)
* [ON Semiconductor](http://www.onsemi.com/PowerSolutions/home.do):
    * [NCP1117ST33T3G 3.3V regulator](http://www.onsemi.com/PowerSolutions/product.do?id=NCP1117) - [PDF](https://www.onsemi.com/pub/Collateral/NCP1117-D.PDF)
