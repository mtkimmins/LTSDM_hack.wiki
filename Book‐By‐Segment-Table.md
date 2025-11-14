*For information on segmentation of binary book data, see [File Structure Analysis](https://github.com/mtkimmins/LTSDM_hack/wiki/File-Structure-Analysis).*
# Big Shark Little Shark Baby Shark
## Pointer Table. All addresses are reported in hexadecimal.
|Segment|Starting Address|Ending Address (inclusive)|Binary|Notes|
|:-:|:-:|:-:|:-:|
|1|0x0|0x6F|1A 00 0C 00 6C 00 00 00 3A 24 00 00 **E8 4E 00 00** 76 D8 00 00 0A F7 00 00 32 53 01 00 14 B0 01 00 36 FA 01 00 12 46 02 00 B6 7C 02 00 0A B4 02 00 D8 E0 02 00 AE 51 03 00 14 95 03 00 6A CB 03 00 B0 CC 03 00 4E D0 03 00 3C D4 03 00 2A D8 03 00 50 DB 03 00 26 DE 03 00 84 E0 03 00 32 E3 03 00 F0 E4 03 00 66 E8 03 00 FC E9 03 00 CA 23 00 00|
|2|0x70|0x4EE7|...|Fully conservative region|
|3|0x4EE8|0x3CB65|...|unique region|
|4|0x3CB66|0x3ECD1||Conservative terminal data|
|5|0x3ECD2|0xFFF7F|FF rpt...|Blank "FF" data|
|6|0xFFF80|0xFFF8F|Variable region = 00 01 06|Id code or something... Address will be same for all chips.|
|7|0xFFF90|0xFFFFF|FF rpt...|Final padding of blank "FF" data|

### Conclusions
If Segment 1 is a pointer table like suggested by Gemini (in the format of tri-byte addresses in reverse order), I should have tri-byte pointers in segment 1 of [E8, 4E, 00, 00], [66 CB 03], [D2, EC, 03], 