In order to get the latest, greatest board, refer to the [Hardware forum section](http://bluesaab-forum.2349123.n4.nabble.com/Hardware-f2.html) to obtain the Schematics/PCB layouts and BoMs for the latest version. It's worth reviewing subsequent posts in the new release announcement topic in case any errors or changes have been made. The Mouser BoM tool is not 100% error free, so in the event of a discrepancy between the Schematic and the matching bill of materials, you should assume the Schematic is correct, unless otherwise advised.

# Printed Circuit Boards
The schematics for the main PCB are available in Eagle format. These can be provided to PCB fabricators in order to produce boards. OSH Park has a prototyping service that produces boards 3 at a time.

Version 5.0 of the main board provides for a 2x (+5dB) amplifier between the BT module and IHU. This is on a separate daughter board.

# Components/connectors

A project Bill-of-Materials (BoM) for the main board is available from Mouser, but again, components can be sourced from anywhere. This BoM includes the plastic box and necessary screws and nuts to affix the CDC connector to the PCB and the PCB to the box, but not the CDC connector itself (Mouser does not sell this connector in single units or at a reasonable cost).

If adding the amplifier board, there is a separate BoM for this; you can add it to your order to save postage. The Amplifier daughterboard is described in [this announcement topic on the forum](http://bluesaab-forum.2349123.n4.nabble.com/BlueSaab-Amp-pcb-tp737.html).

## The CDC Connector

This is a [Tyco (TE connectivity, was Amphenol) 12-P MINI-TIMER, P/N 827229-1](http://www.te.com/usa-en/product-827229-1.html). To get it, you can:

* **$0, free shipping:** write to Tyco (TE connectivity) for [free samples](http://www.te.com/usa-en/product-827229-1.html), click the "Get Sample" button. You have to register and provide some project information justifying the need for samples, but once application approved, the shipping is very fast; or
* **$8.99 each, min 2 + shipping:** purchase via [Connector People](http://connectorpeople.com/Connector/TYCO-AMP-TE_CONNECTIVITY/8/827229-1) (min order 2, and they don't have online payment facility; have to fax or e-mail CC details, shipping reported to be slow); or
* **$26.43 each + shipping:** If Connector People's lack of online payment is a deal-breaker, "[Online Components](http://www.onlinecomponents.com/te-connectivity-amp-brand-8272291.html?p=10511571)" have a price match option you could try (since Connector People's price is better); select "Price Match Request", but I'm not sure they'd bother for 1 unit, since their base price is over $26 USD. If you only need one, it's not a million miles from CP's $18 minimum even at full price... Shipping speed is unknown. **FIXME: Need feedback on this option.**
* **$8.16 each, min 5 free shipping:** purchase via [Aliexpress](https://www.aliexpress.com/item/827229-1-car-seat-50011-12AW-12P-PCB-pin-connector-connector-plastic-shell-jacket/32391277297.html). Aliexpress has a reputation for being slow. Also note that the connectors from this source have slightly longer mounting lugs where they're attached with screws to the PCB. To preventing fouling the JP2 header, the right lug may need to be shortened to match the standard size. Based on this size difference, these connectors are not genuine but other than the fit issue (which is fixable) there are no reports of issues with these.

*Note: guide prices quoted in USD, current as at November 2016.*
