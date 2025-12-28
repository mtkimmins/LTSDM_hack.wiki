Finally got a copy of GeneralPlus' G+ Eventor. It is thought that this is the application used to make cartridge data. I will explore this to see if its will be useful in modifying our data.
![GPlusEventor](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/Gplus.PNG)

I will explore what silence produces, what a sine wave produces, and then attempt to crack the ADPCM algorithm so I can translate the audio to reveal what each region holds. It looks like Eventor does not allow import of raw binary, so I will have to attack it from the inside out.

Next steps:
* Make a silent G+ file of 1 second
* Make a sine wave G+ file of 1 second
* Find a way to translate the data produced by G+ to binary and look at it in ImHex.
* Make a sine wave G+ file of 10 seconds and analyze the difference in time makes on data.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/29-November-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/9-December-2025">Newer ⟶</a></th>
</tr>
</thead>
</table>