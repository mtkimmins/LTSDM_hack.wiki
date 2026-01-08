### Segment 2 Compartments
I am taking it slow and hand-labeling segments and regions in several supposed "gold standards" using ImHex. Upon doing so, it seems that a few things are apparent:
* the first 2 bytes of Segment 1 don't change -- ChatGPT suggests these are "magic numbers" (yet to be investigated).
* the 3rd and 4th bytes of Segment 1 change between narratives (eg: TawnyLion vs PokeyPuppy)
* There are two potential pointers between these first 4 bytes and the pointer to Region 1
* The first of these pointers seems to point to the address right after the end of the Segment 1 table (0x6C)
* The second of these pointers seems to point to a random place in Segment 2, but it also looks like a pointer (XX XX 00 00).
* When you look at the first 4 bytes of each of these sub-regions, they seem to be the "size" of that sub-region. For example in BSLSBS, the two mystery pointers are [6C 00 00 00] and [3A 24 00 00]. Between all cartridges, these are constant address pointers. When you go to address 0x6C (the start of sub-region 1, you can see a 4-byte length of [CA 23 00 00]. The second sub-region address (0x243A) also starts with a 4-byte length of [AA 2A 00 00]. 0x6C plus 0x23CA = 0x2436 (4 bytes shy of the second sub-region). 0x243A + 0x2AAA = 0x4EE4 (4 bytes shy of Region 1). This would seem like these two starting 4-bytes are the number of bytes the computer must read next (this would exclude the length of the length-specifier bytes).

### Region 1 Beginning
* It looks like it starts with a pointer or "length" indicator
* BSLSBS = [42 88 00 00] (this series are shorter than the original three cartridges, so this is plausibly the size)
* SaggyElephant = [72 02 01 00]
* TawnyLion = [22 8E 01 00]
* BSLSBS Region 1 is 0x4EE8 (like all Region 1s), but 0x4EE8 + 0x8842 does not get to the end of the region. Instead, it ends at a low-entropy table-looking data structure.
* In the context of ADPCM audio, this table may be the storage of the deltas between samples. I would just have to know what the sampling algorithm would be in order to decompress the audio. At least, this is my current understanding of ADPCM...
* Additionally, it looks like a conserved piece between, not just cartridges, but regions is the two bytes [80 3E] immediately following the region's "size" (4-bytes). [80 3E] = 16000, which could be a sample rate? That would explain the cohesiveness between regions... however, it seems that its also consistently showing up in all 24 regions. For a second there, I had a suspicion that Regions 1-12 were the audio (the unique areas), and Regions 13-24 were the lights and motor (the conserved ones) -- but that itself seems inconsistent as lights would be unique, not conserved. Perhaps these "delta tables" I found are actually light commands? That's a lot for light commands per Region...


### Discoveries
* **Segment 2.1 and Segment 2.2:** According to the pointer table of Segment 1, it seems that Segment 2 should be split into two areas. I will have to correct my representation of the data in the Wiki.
* **Size Hypothesis:** It seems that each segment or region starts with stating a 4-byte "length" or size of that corresponding segment/region. In Regions, this initial size marks the end of the sampling and the beginning of the delta table (to be confirmed).
* **Delta Table Hypothesis:** It seems that each region ends with some sort of low-entropy table.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/30-December-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/7-January-2026">Newer ⟶</a></th>
</tr>
</thead>
</table>