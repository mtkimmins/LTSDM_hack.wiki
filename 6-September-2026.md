## Establishing Conventions
While working on the Huffman decoding I realized that I had forgotten where I got this bitstream from. I will add it here for ease of copying, but also put a copy in `.txt` format to hold for reference. My naming convention will be the following:

$xxxx-rnfns$
Where 
* $xxxx$ is a 4-character abbreviation of the `.bin` this a1800 codec frame was derived from;
* $rn$ is the $n^{th}$ region number that it appeared in the aforementioned abbreviation;
* $fn$ is the $n^{th}$ frame number from the Region aforementioned;
* $s$ is the state of the frame, whether its verified to work on the physical projector ($w$), or it crashes on the physical projector ($c$).


### rat3-r1f46c
```hex
54 B1 69 04 A9 32 0F E4 26 D1 D6 41 D4 5A 98 52 3F 76 76 46 42 B0 36 52 43 EB B6 07 DA A3 21 18 D7 8F 7C 07 E2 8B 2B 8A
```
```binary
01010100101100010110100100000100101010010011001000001111111001000010011011010001110101100100000111010100010110101001100001010010001111110111011001110110010001100100001010110000001101100101001001000011111010111011011000000111110110101010001100100001000110001101011110001111011111000000011111100010100010110010101110001010
```

### sine-r1f1w
```hex
86 EB 2E 2F 3B 7F F1 8F 25 9E 85 06 F3 01 F6 1F AD 96 A6 54 70 49 E4 D1 A1 75 FF 04 B7 F9 45 81 00 80 00 00 00 00 00 00
```
```binary
10000110111010110010111000101111001110110111111111110001100011110010010110011110100001010000011011110011000000011111011000011111101011011001011010100110010101000111000001001001111001001101000110100001011101011111111100000100101101111111100101000101100000010000000010000000000000000000000000000000000000000000000000000000
```

### blbs-r1f1w
```hex
90 9A 4D 72 A1 0F B4 62 7C 51 56 A4 65 7F 4A 09 8A 3B 80 65 65 96 AE 6C 5E 13 E2 67 C4 77 74 CA 80 14 DF F9 FF 6E FF FF
```
```binary
10010000100110100100110101110010101000010000111110110100011000100111110001010001010101101010010001100101011111110100101000001001100010100011101110000000011001010110010110010110101011100110110001011110000100111110001001100111110001000111011101110100110010101000000000010100110111111111100111111111011011101111111111111111
```

### blbs-r13f2w
```hex
25 A5 FE 0C 7C D8 2A C6 09 C0 F2 86 20 B8 7E 0E 90 3B 0B 78 AE 56 A0 5B 2F 0A C8 9B E8 49 00 00 F7 05 6C 78 3D 01 AE 94
```
```binary
00100101101001011111111000001100011111001101100000101010110001100000100111000000111100101000011000100000101110000111111000001110100100000011101100001011011110001010111001010110101000000101101100101111000010101100100010011011111010000100100100000000000000001111011100000101011011000111100000111101000000011010111010010100
```
## Representation
I have just discovered mermaid diagrams. They're not perfect, but they work decently well for what I'm trying to convey. I am currently translating `GAIN_HUFFMAN_TREE` from John-K's [tables.rs](https://github.com/John-K/a1800_codec/blob/main/src/tables.rs) into more human-readable Huffman Graphs (see [a1800_fuffman.md](https://github.com/mtkimmins/LTSDM_hack/blob/main/a1800_huffman.md)).

## Cause of Crashes
I have a hypothesis that the reason the projector crashes is due to a compute that is out-of-range somewhere along the line of decoding the a1800 audio frame.
Preliminarily, I had fed the identified bad frame and all the good frames above into Claude with references to this repo and John-K's `a1800_codec` repo in hopes to find an obvious pattern to its crash etiology.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/5-September-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/7-September-2026">Newer ⟶</a></th>
</tr>
</thead>