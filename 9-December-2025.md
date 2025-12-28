Analyzed the discrepancy between the beginnings of region 13 and segment 4. It seems that there is uneven agreement between cartridges that led to the conclusion that everything 8556 bytes prior to the ending of Segment 4 are conserved. I am unsure what the significance of the 4 bytes before Region 13 are for (the discrepancy is just a shift in position of the values (04 F1) by one byte. I am assuming this is part of a table or something at the end of Region 12. To be discovered.

Another region-segment discrepancy is the Segment 3 and Region 1 beginning. There is a difference between the 3rd and 4th bytes, but I must look into what it suggests further. From prior observations of regions, it may be the length of the region, but why would it be conserved between some cartridges?
More to look into...

The following screenshots were taken from the corresponding cartridges. They highlight the transition into Region 13 and Segment 4. The bookmarks (red highlighted squares) mark 8556 bytes from the last byte of segment 4. If we take the byte sequence of 42 01 00 00 as our anchor (as it can be noticed that all bytes after this are identical between cartridges), we see that there is a discrepancy between cartridges between where -0x8556 from the end of segment 4 lands and our sure anchor. All bookmarks are 5 bytes away from our 42 01 00 00 anchor, but the bytes within are heterogenously variable: in "The Saggy Baggy Elephant" and "Big Shark Little Shark Baby Shark" we can observe that the bytes between the bookmark and anchor are 04 F1 00 00. In "The Pokey Little Puppy" we can see that the same byte pair is present, but in a different position: 00 04 F1 00. In checking another cartridge "The Tawny Scrawny Lion," it seems that it falls in the majority camp of 04 F1 00 00. I will have to purify more .bins to find the significance of this deviation in the puppy cartridge; I do only have 1 copy of purified puppy cartridges from group F, so perhaps group M would have something different? Upon looking at the raw files of Puppy's M group dump, it seems that they all agree (1 through 5) that 00 04 F1 00 is their structure. I would side with the pointer table in Segment 1 that the start of Region 13 is where Segment 4 should begin too. It is quite a coincidence that the same bytes are conserved in some while shifted one byte in a single other cartridge... I am unsure what the 04 F1 00 00 section means, but I would put that as the last 4 bytes of Segment 3.
![BSLSBS reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/BSLSBS-8556-highlight.PNG)
![Elephant reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Elephant-8556-highlight.PNG)
![Puppy reg13](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Puppy-8556-highlight.PNG)

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/30-November-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/10-December-2025">Newer ⟶</a></th>
</tr>
</thead>
</table>