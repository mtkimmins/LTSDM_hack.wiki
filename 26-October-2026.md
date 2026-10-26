## Pseudocode for Buttons
### Upload button
First click = opens file selector accepting audio formats (wav, ogg, mp3, mp4,) and one file only. Once selected, take metadata (length, name, format, size) and pass to `row2-1` and change button text to “Reset audio”. Convert using ffmpeg to 16-bit signed mono WAV. Take metadata (size) and pass to `row2-1`. Convert using a1800 codec to `.a18`. Gather metadata (size, header length, payload length) and send to `row2-1`.

Second+ click, none previously selected = same as First click

Second click, file already selected = change file. Change button to “reset audio”. Rest is same as First click afterwards




——
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/25-October-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/-October-2026">Newer ⟶</a></th>
</tr>
</thead>