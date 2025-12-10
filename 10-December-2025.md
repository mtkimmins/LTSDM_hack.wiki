Took a look at some of the single-raw dumps like the Robert Munsch books (seahorse, cricket) and their Segment 4-Region 13 areas.  
Some conclusions that can be gleaned:
* Region 13 is definitely conserved
* All copies of the seahorse and cricket dumps agree (although not depicted) within this transitional 4-byte area.
Here are the byte ranges: (first pipe divides segment 3 and 4 [as they currently stand], while second pipe shows start of Region 13).
* Seahorse area = 82 | 0A 04 F1 00 | 42 01 00 00 
* Cricket area = 0A | 82 08 F1 00 | 42 01 00 00
I want to say that the "00" at the end of the 04 F1 00 that we see between the starts of Segment 4 and Region 13 is incidental, but it is curious that multiple books end in "04 F1 00" prior to Region 13...
![seahorse](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Seahorse-8556-diff.png)
![cricket](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/BinaryDiffs/Region-Segment-Comparison/Cricket-8556-diff.png)