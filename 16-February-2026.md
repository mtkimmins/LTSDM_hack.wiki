### Compression Maximum Estimates
John K has pointed out that compression for this codec is 1:16. In order to calculate the hard maximum that is to be flashed, we must take the whole file size (1048576 bytes) and minus the filled, conserved regions (segment 7, segment 6, segment 4, segment 1, segment 2.1 segment 2.2), which equals:
1048576 - 128 - 12 - 8552 - 112 - 20088 = 1019684 bytes.  
This amount is the number of compressed bytes a given cartridge could maximally contain. If light data are excluded from this estimate, we can assume that all of this space is compressible space for audio. By this assumption, we may reach a (hopefully) slight overestimate of the amount of audio we can upload to the P25D80SH.
With a compression ratio of 1:16, we times 1019684 by 16 = 16314944 bytes, 15932.5625 KiB, or 15.5591430664 MiB.
File size was calculated using [this calculator](https://www.colincrawley.com/audio-file-size-calculator/), with the following settings:
* Bit Rate (kbps) = 16
* Sample rate = 16khz
* Bit depth = 1-bit
* Channels = mono
Titrating the time to 15.5 MiB under uncompressed WAV, I can get to 2 hours 15 minutes (135 minutes). Prima facie, this looks really impressive. However, logically, this makes little sense -- so I am assuming I did it wrong. From previous analyses of byte length, ~10 minute capacity is much different than 135 minutes, over 10x the last prediction. Of course, we have omitted the light tables, which would proportionally reduce the space for each segment 3 region.




<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/9-February-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/-February-2026">Newer ⟶</a></th>
</tr>
</thead>
</table>