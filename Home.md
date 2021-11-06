Welcome to the WeatherStation wiki!

This project expands on a multi-sensor weather station design originally published at http://cactus.io/projects/weather/arduino-weather-station. Rather than the Ethernet-based backhaul of that original design, this current integration adopts LoRaWAN radio technology to web-connect the weather station via The Things Network (TTN) https://www.thethingsnetwork.org. The project has had two implementations - the wiki for the initial implementation is available at https://github.com/kbarrell/Arduino-WeatherStation.wiki.git.  The current, second generation implementation is described here.

The project objective has been to deploy a full-capability station to collect weather observations and upload them to a web hosting platform for reporting and analysis. Taking advantage of the back-end integrations available via TTN, the TagoIO cloud IoT platform, https://tago.io has been used to provide the primary reporting dashboard. In addition, it further enables onward distribution of data to a public-interest weather observations website providing community access to both Australian Bureau of Meteorology and private citizen-supplied observations: http://bom-wow.metoffice.gov.uk. In the current implementation, publication to  Weather Underground, https://www.wunderground.com/dashboard/pws/IMELBO2422 has been added.

The initial implementation had chosen hardware, gateways, device libraries etc. based on browsing related community online forums.  Multiple improvements were introduced in the current, second implementation:
* Replaced ABP static LoRaWAN configuration by OTAA procedures for activation of the station on TTN
* Migrated the LoRaWAN backhaul to The Things Stack - Community Edition in advance of TTN v2 retirement
* Update to the latest available MCCI LMIC library version
* Migrated the code from Arduino IDE to Visual Studio Code/PlatformIO to improve maintainability


