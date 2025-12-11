# Phenakist's Exploration of File Structure
u/Phenakist has delineated the general regions of the flash chip as follows (see below for Segment 4-Region 13 correction):
>So the structure of the firmware seems to be:  
>A) Chapter Map  
>B) Chapter  
>C) Transition  
>D) Chapter  
>E) Transtion  
>... (repeat for number of chapters in cassette) ...  
>F) [8552] bytes of code, common across all chip dumps  
>G) Empty space (FF FF FF FF...)  
>H) 16 byte chip ID and/or key (or possibly the chapter marks)  
>I) FF's to end of file  

They also mentioned that there seems to be 12 segments of "chapters" which correlates with the carousel's 12 windows.

![File Structure Diagram](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/file%20structure%20map.PNG)


# Segments
**Table 1. General stratification of cartridge data by segment. Addresses are reported in hexadecimal.**
|Arbitrary Designation|Address Start|Address End (inclusive)|Size (bytes)|Description|
|:-:|:-:|:-:|:-:|:-:|
|Segment 1|0x0|0x6F|112|This is a highly variable region with a few conserved markers. This is always the initial pattern to these cartridges. The pattern suggests that there are 4-byte addresses repeated here. In conversing with Gemini, it seems that these may make up a pointer-table. The first pointer seems to be always 0x4EE8 and the other 23 pointers are ascending and unique. In total, this will generate 12 unique regions and 12 conservative regions.|
|Segment 2|0x70|0x4EE7|20088|This region is completely conserved (needs validation).|
|Segment 3|0x4EE8|*variable*|*variable*|Unique data segment. The third and fourth byte may be conserved among cartridges (needs validation).|
|Segment 4|*variable*|*Variable*|8552|This is the last significant data chunk. It is completely conserved as well, except for possibly the first four bytes (see region 13 for explanation).|
|Segment 5|*variable*|0xFFF7F|*variable*|This is purely empty space. It takes up a decent amount of the chip.|
|Segment 6|0xFFF80|0xFFF8F|12|This is the last line of data unique to each book "series" (ie: Puppy, Elephant, and Lion).|
|Segment 7|0xFFF90|0xFFFFF|128|This is the last segment. It is simply empty space.|

### Cartridge Segment Specifications
[A list of cartridge-specific segment specifications](https://github.com/mtkimmins/LTSDM_hack/wiki/Cartridges-by-Segment)


# Regions
[Inter-Cartridge Region Comparisons](https://github.com/mtkimmins/LTSDM_hack/wiki/Inter%E2%80%90Cartridge-Region-Comparisons)  
[Table of Region References by Cartridge](https://github.com/mtkimmins/LTSDM_hack/wiki/Regions-by-Segment-1-Pointers)

### Segment 4 and Region 13 Reconciliation
Phenakist originally noted that 8556 bytes prior to the start of Segment 5 is conserved among all books ("Segment 4"). However, the pointer table in Segment 1 suggests that Region 13 starts 8552 bytes prior to Segment 5. This 4-byte difference seems to be possibly deviant between books. See [Segment 4 Region 13 Differentiation](https://github.com/mtkimmins/LTSDM_hack/wiki/Segment-4-%E2%80%90-Region-13-Analysis) for an analysis of this 4-byte area leading to the correction of Segment 4's starting address.

# PCM Areas
[PCM Breakdown for Regions 1-12 by Cartridge](https://github.com/mtkimmins/LTSDM_hack/wiki/PCM-Area-Breakdown-by-Cartridge)  
[Pulse-Code Modulation (PCM)](https://en.wikipedia.org/wiki/Pulse-code_modulation) is a type of compressed audio format. Each region can be further broken down into 2-3 distinguished parts. Regions 1-12 can be divided into Address, Body, and Map. Regions 13-24 can be simply divided into Address and Body.
### PCM Address
This area is a 4 byte segment, the very first 4 bytes of each region. These 4 bytes actually denote the size of the PCM Body of the Region when converted into decimal. *Remember retrograde conversion of hex to decimal (42 99 = 0x9942 = 39234 bytes).*
### PCM Body
This is suspected to be the area where the compressed audio is (in PCM format). To decompress the audio, a map of predictive changes based on the last value is provided to help reconstruct the audio coherently.
### PCM Map
As far as I understand, this is a map of values that help predict the holes in the sampled audio of the Body.

# Anatomy of a Blank Cartridge
[Blank Cartridge Data Template](https://github.com/mtkimmins/LTSDM_hack/wiki/Blank-Cartridge-Data-Template)
