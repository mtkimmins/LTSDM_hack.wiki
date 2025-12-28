Dividing each region into their PCM components seems to reveal some areas of conservation. For example, it seems that each body in Segment 3 and segment 4 starts with the bytes "80 3E." So does segment 2. It also seems that the PCM Map sections all start with "04 F0 00" which would be 61444 in decimal, so its unlikely its a pointer of size judging from the small PCM Map size.

# G+ Eventor Manual Review
I suppose the first place to start an exploration of a software is its documentation. In fear of copyright, I will refrain from posting the application or its manual. In the top toolbar, there is a link to a documentation pdf (that gets stuck in the printer spooler when I try to print it to my computer). After a waiver of no liability for misuse and a table of contents, we get to the introduction on page 9 of 78. It mentions there that the formats exported from G+ Eventor are the following: .gea; .geax; .gem; gemx. Attempting to apply this, I tried to rename one of the purified binary files to .gea and import it into G+ Eventor. However, it simply offered to change it to a .geax (which I agreed), then spat out an error that it could not do so ("Not support this wave file format !" and "Convert file failure !"). I repeated the procedure with the other extensions in which they all said they did not support the wave file and failed to load.  
Import fails in a similar way for all the G+ extensions. Further exploring the "File" options of the top toolbar, we can see other options for data management. Exporting silence as text (as in test.txt within the G+ Eventor folder) reveals some of the audio specifications, but is not astoundingly elucidating. However, it seems that I can import .txt files as well. I am unsure what data a .txt must have in order to import properly yet, but it could be a promising avenue.  
Then we get to "Batch Format User Event" as the last option under "File." This pops up as a window with several options to choose and a file-select window. I entered the prompted "format" and added all the sound files from the /audio folder. I selected an output folder (the general G+ Eventor folder in the git repo), and it seemed to make identical copies of all the sounds from /audio to the general parent folder. I am unsure of this window's intended function.

![Batch Format User Event Window](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/GPlus-Exploration/G%2Bbatch-format-user-event-window.PNG)

After a while of smashing different buttons, nothing seems to alter the sine wave .wav. I save it as both .gea and .geax, and open them with ImHex, and it gives me a fully uncompressed version of a sine wave with legit headers that say RIFF and WAV. ImHex identified these patterns instantly upon opening the file. The fact that ImHex did not produce anything upon the opening of any cartridge data lends more evidence to its encryption or compression. This would mean that the task may be much harder. Is this even the right application? It certainly suggests that I can merge audio, light cues, and input cues. How do they get the audio compressed/encrypted? When I press "simulation" why is there a wall of bears?

![Simulation - Wall of Bears](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/GPlus-Exploration/G%2BEventor-simulation-interface.PNG)

There is a collection of samples within the G+ Eventor directory that functionally can play music and seems to control a series of lights. I can access some mode called "Emulation" that does not seem to produce any file -- perhaps because I do not have the intended hardware plugged in to my PC...

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/10-December-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/20-December-2025">Newer ⟶</a></th>
</tr>
</thead>
</table>