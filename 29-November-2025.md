I have looked briefly at the differences between regions for Big Shark, Little Shark, Baby Shark. In reviewing region-specific data, it seems that there may be a pointer of the first 4 bytes. I think it points to the beginning of another table. Since each region is so short, the 3rd and 4th bytes are the same between all regions, regardless of segment. However, the 5th and 6th bytes are all the same as well...  
![pointer 1-22](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20diff%201-22%20BSLSBS.PNG)
![pointer 1-3](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20diff%201-3%20BSLSBS.PNG)
![end table of region 1](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20pointer%201%20BSLSBS%20end.PNG)

As far as I understand, in Pulse-Code Modulation (PCM) audio there is a table of differences that are recorded for compression purposes. I think this is what the distal table suggests. I may have to design a tool that decodes this audio if its proprietary, as there are quite a few unique PCM methods of audio compression -- of course not compressed in the same way.
![ends of regions 1-3](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/GS-Region-Analysis/region%20ends%201-3%20BSLSBS.PNG)
