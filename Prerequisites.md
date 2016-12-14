# Cars

BlueSaab works with:
* 1998 - 2002 Saab 9-3s (and 2003 convertibles), referred to in some quarters as the OG9-3. 2003 and later 9-3 SS models (or 2004+ SS convertibles) are not supported;
* 1998 - 2009 Saab 9-5s that incorporate a CDC unit with a 12 pin connector in the luggage compartment. Note that 2004 models fitted with Kenwood NAV head units are reported to have different connectors/protocols and will not work. 2005- models with Denso NAV head units should work.

![12P CDC connector](http://2.bp.blogspot.com/-zD26pJJNwyA/UGCq5iX9lhI/AAAAAAAAAGA/ItUmkpsoWhg/s400/CDC_Connector.jpg)

## Some 9-5 models need an additional wiring harness

As noted by Karlis [on the forum](http://bluesaab-forum.2349123.n4.nabble.com/CD-changer-wiring-harness-td242.html), [Some models/years without a CDC factory fitted](https://www.genuinesaab.com/psi/files/9-5cd.htm) also need an additional wiring harness that connects to the car's main wiring harness and provides the 12 pin connector in the luggage compartment. Check the linked doc to verify whether this applies to your Saab and get the correct additional harness.

## Navigation head unit support

There are some reports that 9-5s with Denso Navigation fitted work with BlueSaab. See [this forum topic](http://bluesaab-forum.2349123.n4.nabble.com/BlueSaab-Navigation-td784.html). However, based on [this forum post](http://bluesaab-forum.2349123.n4.nabble.com/Functions-currently-supported-by-the-software-tp123p735.html), it looks like Kenwood units (e.g. as fitted to '04 models) have different connections/protocols, and won't work.

# Smartphone/Audio player

To supply music or podcasts or whatever to the BlueSaab module, you need a device that supports Bluetooth and has audio/music playback support, *including support for playback over Bluetooth using the [A2DP profile](https://en.wikipedia.org/wiki/List_of_Bluetooth_profiles#Advanced_Audio_Distribution_Profile_.28A2DP.29)*. Apple iPhones and Android devices have been used successfully. Of course, you'll need some audio files on the device's storage to playback.

# Tools

You'll need the following tools to build/install BlueSaab:
* Fine, curved tipped tweezers for holding SM components;
* A soldering iron (for best results, temperature controlled to 350&deg;C, with pointed tip);
* Solder paste for SM components (lead based recommended, as it's lower temperature, but note this is not RoHS compliant; but neither is the rest of your Saab!);
* Solder wire for through hole connectors (60/40 tin/lead (Sn/Pb) or similar recommended);
* De-soldering braid is also recommended, to wick up excess solder when dragging;
* (Optional) skillet or frying pan with thick base for re-flow soldering;
* A PCB holder (with at least 2x magnifier), or some other means to hold the PCB firmly while you work;
* If your holder doesn't have a magnifier, a headwear magnifier is recommended;
* A 10x geologist's lens or jeweller's loupe to examine SMT components in detail. You'll need this unless you have extremely sharp eyesight to make out the polarity of the diodes (including LEDs);
* A medium-small phillips/pozidrive screwdriver for the box and connector screws;
* For testing continuity/shorts and also double checking component polarity prior to mounting, a multimeter is recommended.

You'll also need a decent workbench or desk with good lighting for close work. A magnifier is recommended as the SMD components in this project are very small. 

One of the following PC options:
* A Mac with mac OS, with Xcode and the embedXcode plug-in installed (the Arduino IDE is an acceptable alternative, but not recommended)
* A PC running Windows or Linux, with the Arduino IDE installed and a terminal program (FIXME: provide example)

You'll need either an AVR-ISP programmer or another arduino board with USB interface to initially load the bootloader to the ATMEGA328P chip. You can use the Arduino IDE or AVRdude software with this. An alternative to burning a bootloader is buying an ATMEGA328P-AZ with a bootloader already installed. These are usually about double the cost of a blank 328 but may be worth the cost if you don't want to mess with burning the bootloader yourself.

To check the components during the build, it's very useful to be able to review the Schematic. Seth has kindly provided a PDF version with the design files, so you only need a standard PDF reader to open these.

You don't need Eagle or another Eagle compatible PCB design tool in order to have the PCB fabricated; The files as provided should be adequate. However, if you want to make any modifications, you'll need Eagle or similar:
* [Eagle Light Edition](https://cadsoft.io/) is available at no cost. There are significant limits on board size and layers, and it's non-commercial use only, but building your own BlueSaab (or variant) should comply with these limits. Supports Linux/Mac/Windows.
* [KiCad](http://kicad-pcb.org/download/) is free, and can read the .sch and .pcb files provided. Also supports Linux/Mac/Windows, with source available.

# Skills/experience

## Electronics fabrication

This project requires reasonable soldering skills and the right equipment. If you have never soldered before or don't feel confident after reading the following instruction sections (or it's uneconomic to buy all the tools you need), you can try the [classifieds section](http://bluesaab-forum.2349123.n4.nabble.com/Classifieds-f571.html) on the BlueSaab forum; BlueSaab units are occasionally offered for sale, particularly when a new board version is released. Given the cost of some of the components, don't learn/practice with this project; build something simpler/cheaper first. There are plenty of kits available, including for learning surface mount soldering techniques [(for example; not actually tried)](https://www.wayneandlayne.com/projects/blinky-smt/).

All that said, with the right tools, especially soldering iron, tweezers and a board holder/magnifier, surface mount soldering is not necessarily more difficult than regular through-hole work, except for the need to hold components in place as you solder them. Soldering paste really helps free up a hand for holding the component in place instead of applying solder in wire form, but you will need some practice to judge the correct amount of paste to apply; apply too much and a lot of clean-up with desoldering braid will be required.

The reflow technique for getting a lot of components quickly soldered is not that difficult, but you need to be able to control the heat applied, and heat up and cool reasonably rapidly to avoid damaging the components. It's important that the board is heated evenly, so if your heating element is a coil or otherwise has hotspots or isn't completely flat, a thick slab of aluminium or a heatsink can be useful to provide a flat, evenly heated surface. A temperature probe or similar is recommended to ensure the board is not overheated, but you can see the solder paste melt and become shiny to judge the timing if you're confident.

## Code development

No actual coding experience or skills are needed to setup and use a BlueSaab. However, you will need basic PC skills such as the ability to download and install software applications and follow step by step instructions in order to use the development tools suggested to configure the module and upload the software. Some steps are not "point-and-click"; you'll have to do some typing at a command line.

# Time and Money

Depending on your skills and experience, expect to spend time as follows:

1. Reading this guide before you start: 10 - 15 mins.
1. Ordering parts: 10 - 15 mins.
1. Checking part shipments received before starting build: 5 - 10 mins.
1. Place components, solder paste and reflow soldering top side: 30 - 50 mins (add 30 - 45 minutes if you hand solder).
1. Hand soldering bottom side: 20 - 30 mins.
1. (optional) Hand soldering top and bottom side of the amp shield: 0 - 25 mins.
1. Inspect and test: 5 - 10 mins.
1. ISP programming: 10 - 15 mins (includes assembly of Arduino programmer)
1. RN52 configuration: 5 - 10 mins.
1. SAAB-CDC code upload: 5 - 10 mins.
1. Box hole cut and module assembly: 10 - 20 mins.
1. Install in car: 10 - 45 mins (depends on harness location, existing CDC removal, etc).

*Total:* 2 to 5 hours approx. Does not include waiting for the PCBs to be fabricated and shipped; expect more than 2 weeks for this. Does not include time to obtain tools or set up working area or install software.

Costs to build the BlueSaab will vary depending on where components are sourced from vs. your location (affecting shipping costs), and the whether you need to purchase additional tools to complete the build. Also, given the minimum order quantities for PCBs and CDC connectors from some sources, your build costs per module will be lower if you elect to build more than one (e.g. if you have more than one Saab (yay!) or you're prepared to sell a module on the [Classifieds section of the forum](http://bluesaab-forum.2349123.n4.nabble.com/Classifieds-f571.html)).

However, as a guide, if you propose to build one v5.0 module and ignoring shipping costs, your minimum spend in US dollars will be:
* $29.75 for the PCB (you get three, shipping is free)
* $56.30 for the components from Mouser (US shipping is at least $7.99, includes a few spare SMD components)
* $18.99 for the CDC connector (from Connector People, you get two)

**Total:** $105.04

If you add the amp module:
* $3.00 for the PCB (you get three, shipping is free)
* $8.65 for the components from Mouser (shipping as above, but you could combine orders with main PCB parts for no extra shipping cost)

**Total:** $11.65

***Combined total:*** $116.69 + shipping.

As a point of the comparison, the SaabAux CDConnect unit with bluetooth which is mostly equivalent in functionality (it has no mic input), but is fully assembled, CE and RoHS certified costs about USD $205.