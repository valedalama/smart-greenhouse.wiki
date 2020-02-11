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
