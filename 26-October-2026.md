## Button Functionality

|Button Name|Intended Function|Active Conditions|Disabled Conditions|Warnings|
|:-:|:-:|:-:|:-:|:-:|
|Compile Data to .ltsm|Convert all audio and lights into a binary file|All frames have audio|>1 frame doesn't have audio|* If no lights = you sure?|
|Compile Data to .svg|Convert all images into a 1:1 scale film carousel in SVG form|All frames have an image locked|>1 frame has unlocked image, or no image at all|* you sure everything is positioned right? Preview?|
|Compile Data to .pdf|Convert all images into a 1:1 scale PDF that can be printed on paper|All frames have an image locked|>1 frame has unlocked image, or no image at all|* you sure everything is positioned right? Preview?|
|Upload Audio|Select audio file, start conversions|--Always--|--Never--|* If there already is a file selected = you sure? overwrite?|
|Play/Pause|Play or pause std WAV playback|When audio file uploaded for that frame|When no audio file selected for that frame|--none--|
|Stop|Reset WAV playback index to beginning|When audio file uploaded for that frame|When no audio file selected for that frame|--none--|
|Cut|Mark a duration in the light table to fill with a certain colour|If the audio index is not on an edge|If the audio index is at an index that is an edge of a colour already|--none--|
|Assign Colour|Assign a colour to fill the selected duration(s), the duration between the current index and the last boundary|When any duration of time lapsed after 00:00|If index is on 00:00|* If multiple duration cuts selected = warning, merge|
|Upload Image|Attach an image user can crop and size to make their film frame|Always|Never|* If file already selected = you sure? overwrite?|
|Edit/Lock|Toggle between editable/locked state of frame's image; prevents accidental bumps and edits|When an image is selected|When an image is not yet selected|--none--|
|Full Compile|Run compile .ltsdm, .svg, and .pdf all in one button|When all dependent button conditions are met|When >1 dependent button condition are unment|--none--|

Buttons to consider adding:
* Save project
* Clear frame
* Clear all Data
* New project
* Load Project
* Load Images from .SVG

Upon reflection, the simple *cut and assign* method for making light sequences is quite limited. Not that I am going to focus on that now, but I need to sit down and really work through the UX of building a lights sequence and what is desired.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/25-October-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/26-November-2026">Newer ⟶</a></th>
</tr>
</thead>