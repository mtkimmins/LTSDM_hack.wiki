### The Notion of Encryption
Had a thought the other day about the state of high-entropy shown by the cartridge data. Here are some points that seems to me to suggest the data is not encrypted, but compressed:
* Segment 1 shows 4-byte pointers that cleanly correlate with unique/conserved edges.
* Each region starts with a 4-byte "length" label of its corresponding region.
* I was going to mention that the existence of conserved regions would suggest the lack of encryption, however, the argument could be made that identical regions encrypted the same way would still be conserved (I suppose it depends on the encryption...).

I can "read" these addresses without having to "decode" anything. A counter-argument could be that only certain sections of the data are encrypted while some regions are kept unencrypted as keys or metadata for the encrypted portion of the data. I do not know enough about encryption to identify what standard practice is, or what is actually possible; These are just thoughts of a layperson speculating the ethereal realm of cryptography.

### Ghidra and G+ Eventor
I had an idea to perhaps return to Ghidra for the breakdown of G+ Eventor app. I don't know if this would even work, but another attempt pathway on my list is to see if I can tear the app apart with Ghidra and see if I can find the proprietary PCM compression method. If this works, I could use that method to decompress the audio into something audible. A likely outcome from this would be coding a custom application apart from G+ Eventor that is specifically for manufacturing custom narratives.

---
<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/29-December-2025">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/3-January-2026">Newer ⟶</a></th>
</tr>
</thead>
</table>