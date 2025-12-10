# Phenakist's Exploration of File Structure
u/Phenakist has delineated the general regions of the flash chip as follows:
>So the structure of the firmware seems to be:  
>A) Chapter Map  
>B) Chapter  
>C) Transition  
>D) Chapter  
>E) Transtion  
>... (repeat for number of chapters in cassette) ...  
>F) 8556 bytes of code, common across all chip dumps  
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
|Segment 4|*variable*|*Variable*|8556|This is the last significant data chunk. It is completely conserved as well, except for possibly the first four bytes (see region 13 for explanation).|
|Segment 5|*variable*|0xFFF7F|*variable*|This is purely empty space. It takes up a decent amount of the chip.|
|Segment 6|0xFFF80|0xFFF8F|12|This is the last line of data unique to each book "series" (ie: Puppy, Elephant, and Lion).|
|Segment 7|0xFFF90|0xFFFFF|128|This is the last segment. It is simply empty space.|

### Cartridge Segment Specifications
[A list of cartridge-specific segment specifications](https://github.com/mtkimmins/LTSDM_hack/wiki/Cartridges-by-Segment)


# Regions
[Inter-Cartridge Region Comparisons](https://github.com/mtkimmins/LTSDM_hack/wiki/Inter%E2%80%90Cartridge-Region-Comparisons)  
[Table of Region References by Cartridge](https://github.com/mtkimmins/LTSDM_hack/wiki/Regions-by-Segment-1-Pointers)

### Segment 4 and Region 13 Reconciliation
Phenakist notes that 8556 bytes prior to Segment 5 is conserved among all books. However, the pointer table in Segment 1 suggests that Region 13 starts 8600 bytes prior to Segment 5. This 4-byte difference seems to be possibly deviant between books. Upon further investigation, it may seem that each region starts with a potential 4-byte address, usually ending in 00 00.

The following screenshots were taken from the corresponding cartridges. They highlight the transition into Region 13 and Segment 4. The bookmarks (red highlighted squares) mark 8556 bytes from the last byte of segment 4. If we take the byte sequence of 42 01 00 00 as our anchor (as it can be noticed that all bytes after this are identical between cartridges), we see that there is a discrepancy between cartridges between where -0x8556 from the end of segment 4 lands and our sure anchor. All bookmarks are 5 bytes away from our 42 01 00 00 anchor, but the bytes within are heterogenously variable: in "The Saggy Baggy Elephant" and "Big Shark Little Shark Baby Shark" we can observe that the bytes between the bookmark and anchor are 04 F1 00 00. In "The Pokey Little Puppy" we can see that the same byte pair is present, but in a different position: 00 04 F1 00. In checking another cartridge "The Tawny Scrawny Lion," it seems that it falls in the majority camp of 04 F1 00 00. I will have to purify more .bins to find the significance of this deviation in the puppy cartridge; I do only have 1 copy of purified puppy cartridges from group F, so perhaps group M would have something different? Upon looking at the raw files of Puppy's M group dump, it seems that they all agree (1 through 5) that 00 04 F1 00 is their structure. I would side with the pointer table in Segment 1 that the start of Region 13 is where Segment 4 should begin too. It is quite a coincidence that the same bytes are conserved in some while shifted one byte in a single other cartridge... I am unsure what the 04 F1 00 00 section means, but I would put that as the last 4 bytes of Segment 3.
![BSLSBS reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/BSLSBS-8556-highlight.PNG)
![Elephant reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Elephant-8556-highlight.PNG)
![Puppy reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Puppy-8556-highlight.PNG)
![Lion reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Lion-8556-highlight.PNG)
![Puppy raw diff reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Puppy-RAW-8556-diff.PNG)


# Anatomy of a Blank Cartridge
[Blank Cartridge Data Template](https://github.com/mtkimmins/LTSDM_hack/wiki/Blank-Cartridge-Data-Template)
