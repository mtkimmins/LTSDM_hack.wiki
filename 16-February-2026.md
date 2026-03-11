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

Titrating the time to 15.5 MiB under uncompressed WAV, I can get to 2 hours 15 minutes (135 minutes). Prima facie, this looks really impressive. However, logically, this makes little sense -- so I am assuming I did it wrong. From previous analyses of byte length, ~10 minute capacity is much different than 135 minutes, over 10x the last prediction. 

### Accounting for Light Tables
Of course, we have omitted the light tables, which would proportionally reduce the space for each segment 3 region. We can estimate the amount of space the light tables will occupy by taking the ratio between the lengths of the payload and table for each region 1-12. Based on BSLSBS regions, these are the percentage of space each region dedicates to light tables (in kiB).
* 0.320312/34.39 = 0.00931410293 = 1%
* 0.138672/7.64 = 0.01815078534 = 2%
* 0.298828/23.04 = 0.01296996527 = 1%
* 0.363281/23.22 = 0.01564517657 = 2%
* 0.285156/18.53 = 0.01538888289 = 2%
* 0.482422/18.96 = 0.02544419831 = 3%
* 0.294922/13.66 = 0.02159019033 = 2%
* 0.232422/13.83 = 0.01680563991 = 2%
* 0.21875/11.20 = 0.01953125 = 2%
* 1.09/28.21 = 0.03863878057 = 4%
* 0.398438/16.85 = 0.0236461721 = 2%
* 0.179688/13.58 = 0.01323181148 = 1%

It is observable that the amount of light information is not proportional to the audio payload length of each corresponding region. This is validated when one thinks about the light intensity of Big Shark Little Shark Baby Shark -- as it rapidly changes colours during some regions. This would be a moderate estimate, I think. The average percent would be 2%. This uses the assumption that each region will have the same amount of light commands throughout the entire cartridge.  
15.5591430664 MiB * 0.98 = 15.2479602051 MiB.  
This new estimate would still suggest that the maximum length of a book with average amounts of light commands could be 2 hours, 13 minutes. I am still unconvinced. I will have to make a more precise estimate later.

### Understanding Encoding
I feel a great weight lifted now that John K has made an encoder. However, it has become increasingly apparent to me that such a jump of progress has largely left me behind. My understanding of the intricacies of the project has become shadowed by my ignorance, and I feel like my potential to contribute meaningfully to this project has diminished because of it. At the present moment, I do not understand how the encoding works. Historically, I believe this feeling of insurmountability has often acted like a deterrant when pursuing ideas such as this -- this would normally be curtains. Contrarily, I aim to surpass this hurdle of understanding by picking apart the encoder in a way that I understand at the required pace. I resolve to take as long as it takes. Such a task feels quite daunting, and my mind immediately defaults to "you are way out of your league." Perhaps true at this moment, but I want to restore my ability to make meaningful contribution to this project. So, my current aim is to reliably reconstruct the concept of what John K has done in python scripts of my own.

### First Steps -- Attack Plan
Alrighty, so in order to understand this, I will have to stratify the process as granularly as I can right now, then slowly dissolve each piece further until all is known. Right now, I know that data goes into an equation, and different-shaped data comes out and is stored on the P25D80SH. When played, I assume the algorithm in question reverses these encoding steps and plays it over a speaker. First things to do is validate this pathway and define some of the items described. I will document my understanding within this new [Knowledge Base](https://github.com/mtkimmins/LTSDM_hack/wiki/Knowledge-Base-%E2%80%90%E2%80%90-A1800-Codec) page in the wiki.

#### "Data goes into..."
It seems that pulse-code modulation data are the datatype converted by the algorithm as explained by John Kelly in [his repo](https://github.com/John-K/a1800_codec/blob/main/Codec.md). Files of type .WAV are wrappers (or established patterns) for representing PCM data. WAV files may also have other regions, like "metadata," but WAV readers must at least read the cannonical three regions aforementioned. ChatGPT describes a WAV file as a RIFF container. Additionally, its explanation highlights that the assumptions of WAV structure for compression includes being **mono** and **16-bit PCM**.

#### "Data comes out..."
It seems that there is a filetype of .a18, which is the representation of our compressed data. Each region 1-12 is essentially an .a18 file plus a trailing light instruction set.

#### "...Algorithm..."
It seems that this is a series of conversions that the data undergoes. As illustrated by John K, the encoding pipeline is as follows:
> PCM → Analysis Filter → Gain Encode → Bit Allocation → Subframe Encode → Bitstream Pack  
Similarly, the decoding process is simply the reverse. "PCM" is the .WAV file format of sound that remains uncompressed. The "Bitstream Pack" is the data as we see in the dumped .bin files.

### Film Creation
The creation of custom film seems to be quite a mystery to me. I am unsure what approach would be effective, but it has crossed my mind to use transparencies. My father suggested perhaps the use of transparencies in a normal printer, and just ink-print the small images. However, I am unsure if this is even a thing. Something to catalogue and look into nonetheless.


<table align="center">
<thead>
<tr>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/9-February-2026">⟵ Older</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/Working-Developer-Log">Table of Contents</a></th>
<th><a href="https://github.com/mtkimmins/LTSDM_hack/wiki/10-March-2026">Newer ⟶</a></th>
</tr>
</thead>
</table>