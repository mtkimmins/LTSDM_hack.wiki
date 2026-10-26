## Pseudocode for Buttons
### Upload button
Status = no file selected yet
1. opens file selector accepting audio formats (wav, ogg, mp3, mp4,) and one file only. 
2. Once selected, take metadata (length, name, format, size) and pass to `row2-1`
3. Once file selected, change button text to “change audio”. 
4. Convert using ffmpeg to 16-bit signed mono WAV. 
5. Take metadata (size) and pass to `row2-1`. 
6. Convert using a1800 codec to `.a18`. 
7. Gather metadata (size, header length, payload length) and send to `row2-1`.

Status = file already selected
1. Flash warning, are you sure? Data will be erased.
2. Same as above





——
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/25-October-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/-October-2026">Newer ⟶</a></th>
</tr>
</thead>