## Another Attempt

I have been working on a [Web Application](https://github.com/mtkimmins/LTSDM-modder) that will make it simpler for normal parents to make their own cartridge data packages. It was an idea a long time ago, but for a desktop application. I figured that a browser-based setup would be more publicly accessible.

I had used Meta's Muse to walk me through how to set up a WASM -- a web-compatible version of John-K's a1800_codec crate. It seems to be working... kinda. Today, I had run the `RFM.wav` through the application to encode to `.a18` to which I hand-stitched it into the minimal template `.bin`. Unfortunately, it immediately crashes. I thought I had succeeded when I put the Ratadon's Region 1 `.wav` file through and got an exact copy of what I had saved as its `.a18`. However, I had tried to encode other known `.wav` files, like the RFM and SINE tests, but their products had significant errors compared to the known `.a18` counterparts. Perhaps my python implementation of John-K's a1800_codec is wrong, so the references are corrupted? I need to make a reliable manual converter. I should be able to shove a standardized `.wave` file through and get an `.a18` and vice-versa.


---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/26-October-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/6-December-2026">Newer ⟶</a></th>
</tr>
</thead>