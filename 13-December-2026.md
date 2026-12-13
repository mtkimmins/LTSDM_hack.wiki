# A possible solution
I’ve been wondering why all the audio files I uploaded have been seemingly correct as per beta-testing the WebApp for the A1800 Codec.

We’ve extended the lights table with more entries, and it seems that it is sufficient, and the audio works. We’ve put 8x the amount of bytes in the lights table, and it works (transitions and all). We then reduced it to x4 bytes and it again worked. We then reduced to x2 bytes and it also worked.
1x bytes seem to crash, albeit much later in the slide than with a simple START-STOP (progress, I suppose).

We’ve noticed that Poky Puppy has several second of narration prior to lights kicking in. This would signify that the light table is much smaller than what I’ve ever managed to do manually. How?

We’ve tested if the first 4 bytes (the magic numbers I thought were useless) modulated the light table reading. With testing (blanking out the Poky Puppy magic numbers), it looks like it doesn’t matter what the magic numbers are, the cartridge runs the exact same.

We’ve transplanted Quiet Cricket’s light table (that is notoriously short in Region 10), into our custom audio. It crashes, so there must be something outside the light table that also factors into what is read.

I should also check to see if the light table for Poky Puppy is not initially filled with blanks, like we’ve done for testing purposes.

Anyway, we can play custom audio. It’s now just a matter of “how much *can* we put on the chip?” It’s not the 20-30 minutes like we previously predicted.

---
<
---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/26-November-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/-December-2026">Newer ⟶</a></th>
</tr>
</thead> table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/6-December-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/-December-2026">Newer ⟶</a></th>
</tr>
</thead>