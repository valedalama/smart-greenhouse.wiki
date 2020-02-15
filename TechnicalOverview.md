- Parts List
    - Gateway:
        - Processor: [RAK7243 Gateway Pro LoRa Gateway PoC Raspberry Pi 3B+, RAK2245 HAT - EU 433MHz](https://www.ebay.co.uk/itm/223649512808) from eBay.UK
        - Antenna: [RAKwireless Antena Lora de Fibra de Vidrio (433 MHz/470 MHz/868 MHz/915 MHz/923 MHz), 5](https://www.amazon.es/RAKwireless-Antena-Lora-Fibra-Vidrio/dp/B07NKC44YZ/ref=sr_1_17?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=433+lora&qid=1581785222&s=industrial&sr=1-17) from amazon.es
        - cable (dean has, will check sex)
            - also: [cable connectors](https://www.amazon.es/Tangxi-Conector-Adaptador-coaxial-Hembra/dp/B07T3KC3HH/ref=sr_1_13?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=n+sma+f+cable&qid=1581787803&s=industrial&sr=1-13), male and female, kit
    - Remote Node:
        - Processor: [Adafruit Feather M0 RFM69 Packet Radio - 433MHz](https://www.amazon.es/Adafruit-Feather-RFM69-Packet-Radio/dp/B01HYLOVMK/ref=sr_1_fkmr1_1?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=adafruit+m0+lora+433&qid=1581785625&s=industrial&sr=8-1-fkmr1)
        - Circuitry: Don to provide...
            - Printable PCB design
            - spec: Breadboard and Cables
            - need to know dimensions for...
        - Waterproof Housing: [transparent box](https://www.amazon.es/Caja-conexiones-impermeable-electronico-transparente/dp/B01GNVVPKS/ref=sr_1_28?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=caja+conexiones&qid=1581787996&sr=8-28)
            - 158x90x60mm (right size for the above?)
        - 2x [spring antenna](https://www.amazon.es/Baoblaze-433Mhz-Transmisor-Inal%C3%A1mbrico-Distancia/dp/B07HVYWP93/ref=sr_1_10?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=433+spring+antenna&qid=1581785888&sr=8-10)
    - other (from local electrical supply shop
        - antenna holder/ L-bracket mount
        - nipples for the box/cable connections
            - check sizes of cable
        - power adapter for the remote node
            - will be inside the box (to transform the 220v in)



This part -the SMART aspect of our project- is very much in a flux, but the closest thing we have to a tech spec right now is [this Google doc](https://docs.google.com/document/d/1FrHuF05QnRLHHbyaSqAhwp4s-UR_cbKj81Xoq4ZPPv0/edit?pli=1) outlined by Don Blair of EdgeCollective, who maintains [a separate Github repo](https://github.com/edgecollective/valedalama) for software code and docs related to his part of this project, which essentially about Remote Sensing.

Beyond this, two other aspects under investigation are:
1. Data Processing: answers the question: What do we do with the dataflow that our Remote Sensing system is generating? The remote sensing system we have on polytunnel presently logs its data at 2h20m intervals to [this page in our farmOS instance](https://vdl.farmos.net/farm/sensor/quahog1) (login: guest :: guest1 to view), and it is possible to integrate data from any number of sensors here.
2. Remote Control: answers the question: What are those operations that might be better controlled by machine algorithms than human labor, in order to mitigate risk of error and/or free up humans for more appropriate work.  Some functions we are thinking to automate are: controlling irrigation, ventilation, light, etc... But always with the benefit of human oversight.

NB: What we mean by SMARTech:  not necessarily the most high-tech, big-data crunching, machine-learning driven, maximally roboticized "solution" under the sun;  in fact such a thing (if it existed) would be categorically ruled out.  Instead, the values we hold most important are:
- S= data/tech-Sovereignty:
  - users can decide what to do with own data
  - no tech lock-in
- M= userMaintainable:
  - routine procedures for operating the system and maintaining its flow of data are intuitive and minimally onerous to perform
  - when problems arise: user can generally intervene to fix it
- A= Agile development:
  - affirmative action for open-source
  - also values agile working relationships, even with closed source developers
  - antipattern: a black-box solution from an inaccessible/ unresponsive developer
- R= Regenerative impact on affected ecosystems:
  - Ecological: conserves natural resources
  - SocioEconomic:
    - creates opportunity for ALL those involved
    - antipattern: enslaves users and/or exploits developers, etc.
