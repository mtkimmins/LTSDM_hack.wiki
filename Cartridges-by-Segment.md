*All addresses are reported in hexadecimal.*
# Big Shark Little Shark Baby Shark
|Segment #|Starting Address|Ending Address (inclusive)|Size (Bytes)|Notes|
|:-:|:-:|:-:|:-:|:-:|
|1|0x0|0x6F||Pointer Table|
|2|0x70|0x4EE7|...|Fully conservative region|
|3|0x4EE8|0x3CB65|...|unique region|
|4|0x3CB66|0x3ECD1||Conservative terminal data|
|5|0x3ECD2|0xFFF7F||Blank "FF" data|
|6|0xFFF80|0xFFF8F||Series ID code|
|7|0xFFF90|0xFFFFF||Final padding of blank "FF" data|

# Pokey Little Puppy
|Segment #|Start Address|End Address (inclusive)|Size (Bytes)|Note|
|:-:|:-:|:-:|:-:|:-:|
1|0x0|0x6F|Pointer table|
2|0x70|0x4EE7|conserved region|
3|0x4EE8|0x769C0|unique region - the ending has that hash table of 08 80 again... but with different digits|
4|0x769C1|0x78B2B|Conservative terminal|
5|0x78B2C|0xFFF7F|FF...|
6|0xFFF80|0xFFF8F||Series ID|
7|0xFFF90|0xFFFFF|FF...|

# Tawny Scrawny Lion
|Segment #|Start Address|End Address (inclusive)|Size (Bytes)|Note|
|:-:|:-:|:-:|:-:|:-:|
1|0x0|0x6F|?pointer table|
2|0x70|0x4EE7|conserved region|
3|0x4EE8|0x73AB9|unique region|
4|0x73ABA|0x75C25|Conservative terminal|
5|0x75C26|0xFFF7F|FF...|
6|0xFFF80|0xFFF8F|conserved except for 00 01 06|
7|0xFFF90|0xFFFFF|FF...|

# Saggy Baggy Elephant
|Segment #|Start Address|End Address (inclusive)|Size (Bytes)|Note|
|:-:|:-:|:-:|:-:|:-:|
1|0x0|0x6F|?pointer table|
2|0x70|0x4EE7|conserved region|
3|0x4EE8|0x67EC7|unique region - the end is also some sort of table again...|
4|0x67EC8|0x6A033|Conservative terminal|
5|0x6A034|0xFFF7F|FF...|
6|0xFFF80|0xFFF8F||Series ID|
7|0xFFF90|0xFFFFF|FF...|