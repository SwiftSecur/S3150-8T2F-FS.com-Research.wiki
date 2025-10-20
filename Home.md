# Introduction

The aim of this research was to identify security based issues within a range of switches manufactured by 'FS.COM Innovation LTD'. After working with several of the vendors enterprise level switches a number of quirks were noted within the web GUI administrative interface, CLI and firmware packaging that warranted further inspection under research conditions.

The vendor has a reputation for providing white labelled networking hardware, often at rates below that of comparable hardware from larger well know competitor brands.

The rationale for the research was to provide security based assurances on the use of the vendor's devices within corporate environments by conducting a series of targeted research projects that focused on the following areas of interest:

* Raw Firmware
* CLI administration interface
* Web based administrative GUI

The target device used for this initial piece of research was a model from the vendors entry level range: S3150-8T2F

![image.png](uploads/6467f3a4a86a25d35b148092a618b3ef/image.png)

The specifications from the device are outlined below and are take directly from the vendors page at the following URL:

https://www.fs.com/uk/products/163157.html

![image.png](uploads/df199adde4474dbf374f0c8cd6b86f19/image.png)

The firmware version used for this research was version 2.2.0D Build 118101. This was the current public release at the time of starting the research.

The current latest version of the firmware can be found on the vendors product page referenced above. In response to the findings in this paper being reported shortly after discovery, the vendor did release a patch for the majority of reported issues (version 2.2.0D_135103), however a number of key findings still exist which the vendor noted during communication directly with us, would not be possible to address.

# 