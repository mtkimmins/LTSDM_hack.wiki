*For information on segmentation of binary book data, see [File Structure Analysis](https://github.com/mtkimmins/LTSDM_hack/wiki/File-Structure-Analysis).*
# Big Shark Little Shark Baby Shark
### Table 1. Proposed Pointer Table; All addresses are reported in hexadecimal.

|Segment|Starting Address|Ending Address (inclusive)|Binary|Notes|
|:-:|:-:|:-:|:-:|:-:|
|1|0x0|0x6F|1A 00 0C 00 6C 00 00 00 [3A 24 00 00]() [E8 4E 00 00]() [76 D8 00 00]() [0A F7 00 00]() [32 53 01 00]() [14 B0 01 00]() [36 FA 01 00]() [12 46 02 00]() [B6 7C 02 00]() [0A B4 02 00]() [D8 E0 02 00]() [AE 51 03 00]() [14 95 03 00]() [6A CB 03 00]() [B0 CC 03 00]() [4E D0 03 00]() [3C D4 03 00]() [2A D8 03 00]() [50 DB 03 00]() [26 DE 03 00]() [84 E0 03 00]() [32 E3 03 00]() [F0 E4 03 00]() [66 E8 03 00]() [FC E9 03 00]() [CA 23 00 00]()|
|2|0x70|0x4EE7|...|Fully conservative region|
|3|0x4EE8|0x3CB65|...|unique region|
|4|0x3CB66|0x3ECD1||Conservative terminal data|
|5|0x3ECD2|0xFFF7F|FF rpt...|Blank "FF" data|
|6|0xFFF80|0xFFF8F|Variable region = 00 01 06|Id code or something... Address will be same for all chips.|
|7|0xFFF90|0xFFFFF|FF rpt...|Final padding of blank "FF" data|

### Conclusions
#### Pointers by Currently Identified Segments
If Segment 1 is a pointer table like suggested by Gemini (in the format of quad-byte addresses in reverse order), I should have pointers in segment 1 of:

* [E8 4E 00 00] (checks out)
* [66 CB 03 00] (almost)
* [D2 EC 03 00] (doesnt go that high)
* [80 FF 0F 00]
* [90 FF 0F 00]

#### Pointers by Table Analysis
As per Gemini's suggestion, there should be separate segments at the following addresses:
|Proposed pointer address|Conserved in Pointer Table?|Points to conserved region?|String of bytes prior (of any interest)|String of bytes starting|Notes|
|:-:|:-:|:-:|:-:|:-:|:-:|
|[0x0C001A]|some|--|--|--|This may be a cartridge signature and event #|
|[0x6C]|conserved|--|--|--|???|
|[0x243A]|unique|conserved seg2|--|--|???|
|[0x4EE8]|conserved|unique seg3|--|--|Points to the start of Segment 3's unique region|
|[0xD876]|unique|unique seg3|00 08 80 F9 81 F9 08 80 E5 81 E5 08 80 D1 81 D1 08 80 BD 81 BD 08 80 A9 81 A9 08 80 95 81 95 08 80 81 81 81 08 80 6D 81 6D 08 80 59 81 59 08 80 45 81 45 08 80 30 81 30 08 80 1C 81 1C 0C 80 08 81 08 F1 00 00|02 1E 00 00 80 3E 9E 08 12 E1 C5 85 0A 5A 45 BD 6E 6B 07 7A 53 88 B6 D7 C7 92 3C 82 32 25 20 4D...|Prior bytes seem to repeat in 08 80 couples with 3 bytes in between. Some such "between" sequences repeat byte 1 and 3.|
|[0xF70A]
|[0x15332]|||||the "01 of 32 53 01 is conserved among many cartridges, but not all (YES in: BSLSBS, Elephant, Puppy; NO in: Lion)|
|[0x1B014]||||||
|[0x1FA36]||||||
|[0x24612]||||||
|[0x27CB6]||||||
|[0x2B40A]||||||
|[0x2E0D8]||||||
|[0x351AE]||||||
|[0x39514]||||||
|[0x3CB6A]|||||This could correlate with the beginning of the terminal segment 4 section. Differs from /u/_phenakist_'s analysis, though, by 4 bytes.|
|[0x3CCB0]||||||
|[0x3D04E]||||||
|[0x3D43C]||||||
|[0x3D82A]||||||
|[0x3DB50]||||||
|[0x3DE26]||||||
|[0x3E084]||||||
|[0x3E332]||||||
|[0x3E4F0]||||||
|[0x3E866]||||||
|[0x3E9FC]|||||This is the last unique pointer. It ends before segment 5 begins, so that is reassuring.|
|[0x23CA]|||||This is conserved. I have doubts that its an address based on the first "pointer" being likely a signature.|

I would also analyze 0x60100 as the address-converted segment of the unique portion of the ID (segment 6).  
The pointers in the table seem to only ascend, and stop before segment 5 (most contained in the unique segment 4). It may be logical to deduce that these are indeed specific addresses instead of any specified lengths.

### Proposed Tests
* Double check _phenakist_'s address analysis for segment 4. 
* Analyze all Table pointers before- and after- bytes. Compare to other relative regions.
* check segment 6 address.
* Save certain segments and import them into Audacity as raw binary. See if anything plays.

# Pokey Little Puppy

# Tawny Scrawny Lion

# Saggy Baggy Elephant
