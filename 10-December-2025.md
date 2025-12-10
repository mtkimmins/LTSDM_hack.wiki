Took a look at some of the single-raw dumps like the Robert Munsch books (seahorse, cricket) and their Segment 4-Region 13 areas.  
Some conclusions that can be gleaned:
* Region 13 is definitely conserved
* All copies of the seahorse and cricket dumps agree (although not depicted) within this transitional 4-byte area.
Here are the byte ranges: (first pipe divides segment 3 and 4 [as they currently stand], while second pipe shows start of Region 13).
* Seahorse area = 82 | 0A 04 F1 00 | 42 01 00 00 
* Cricket area = 0A | 82 08 F1 00 | 42 01 00 00
I want to say that the "00" at the end of the 04 F1 00 that we see between the starts of Segment 4 and Region 13 is incidental, but it is curious that multiple books end in "04 F1 00" prior to Region 13... I have updated the definition of Segment 4 to be 8552 bytes long instead of 8556 as originally thought. This will align the starts of Segment 4 and Region 13 nicely.

Also added the byte length and conserved Region 13-24 data in the data template. That would be all the conserved data that can be gleaned as of yet. Next steps would be to pick at the regions themselves and try to see if sub-regions can be delineated. It seems that preliminary results suggest there are -- if indeed they are PCM audio, then there is a table of differentials at the end of each of those regions. More to come.
![seahorse](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Seahorse-8556-diff.png)
![cricket](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Cricket-8556-diff.png)