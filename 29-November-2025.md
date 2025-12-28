I have looked briefly at the differences between regions for Big Shark, Little Shark, Baby Shark. In reviewing region-specific data, it seems that there may be a pointer of the first 4 bytes. I think it points to the beginning of another table. Since each region is so short, the 3rd and 4th bytes are the same between all regions, regardless of segment. However, the 5th and 6th bytes are all the same as well...  
![pointer 1-22](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20diff%201-22%20BSLSBS.PNG)
![pointer 1-3](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20diff%201-3%20BSLSBS.PNG)
![end table of region 1](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20pointer%201%20BSLSBS%20end.PNG)

As far as I understand, in Pulse-Code Modulation (PCM) audio there is a table of differences that are recorded for compression purposes. I think this is what the distal table suggests. I may have to design a tool that decodes this audio if its proprietary, as there are quite a few unique PCM methods of audio compression -- of course not compressed in the same way.
![ends of regions 1-3](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20ends%201-3%20BSLSBS.PNG)

The comparison of these distal tables between regions 1 and 3 of BSLSBS show that there indeed is a pattern. It seems that the first 4 bytes of each region are also pointers to these tables. As both lead to a table, and they supply addresses that are before its termination.
![terminal tables region 1-3](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%201-3%20terminal%20alignment%20BSLSBS.PNG)

I think the next step is to figure out how to decompress the audio. I have bashed my head against vgmstream for 2 hours now with no success (just announces that it failed to open even with various alterations to the .bin file, including a .txth, different versions of vgmstream, using the online version, dragging the file onto the .exe, and using the command line directly). In searching, I came across another community that uses the same chips, but for [Furbies](https://github.com/Jeija/bluefluff/blob/master/doc/generalplus.md). I'll investigate that community for possible help.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/20-November-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/30-November-2025">Newer ⟶</a></th>
</tr>
</thead>
</table>