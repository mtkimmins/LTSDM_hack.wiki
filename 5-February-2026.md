I have found that each region starts with a pointer that defines the size of the region body. Immediately following is the hex "80 3E" which can be translated into little endian as 16000. This could be the sample rate of ADPCM, however it seems that this pops up in Regions 13-24 as well as Regions 1-12. In speculating that Regions 13+ are conserved due to no audio encoding, it is curious that a sample rate would be included...

<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/21-January-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/8-February-2026">Newer ⟶</a></th>
</tr>
</thead>
</table>