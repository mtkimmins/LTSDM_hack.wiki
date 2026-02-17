# Knowledge Base -- A1800 Codec
The aim of this page is to help explain complex concepts used in this project complete will illustrations.
For a technical reference of the audio compression steps, please refer to [John K's a1800 repository](https://github.com/John-K/a1800_codec/blob/main/Codec.md); This knowledge base is to compliment the information therein.

## The Decoding Process (From compressed .bin data to uncompressed .WAV)
The overall process is as John K outlines:  
> Bitstream → Gain Decode → Bit Allocation → Subframe Decode → Inverse Filterbank → Synthesis  

### Where we Begin
Each cartridge holds electronic data in a P25D80SH integrated circuit (chip). The chip sits on a plastic board (printed circuit board, or "PCB") that helps interface the chip with the projector's reader. This board is what properly aligns the electric currents that run through the small arms of the chip into the proper channels of the projector input. You can see the "gold fingers" of the board when inspecting a cartridge from the side that goes directly into the projector. These gold fingers conduct electricity from the projector, into the cartridge, and back into the projector in pulses the computer understands as playable data. Projector sends power -> cartridge returns electric pulse patterns back to projector. Thinking of this as a river that picks up certain branches, leaves, or other objects while it flows may be useful for imagining this function.
This project started with uncovering what these chips contained -- the data instructions for playing the cartridge's respective narrative. For a technical explanation of its contents, refer to [File Structure](https://github.com/mtkimmins/LTSDM_hack/wiki/File-Structure-Analysis). Essentially, there are 12 frames for each cartridge, and each frame's audio is represented within the chip in a compressed audio format so more information can fit on the chip. Each frame's instructions to the projector is referred to as a "Region" in this repository. The process of compressing and decompressing audio data happens through the "A1800 Codec" -- a series of steps taken to shrink the data without losing its meaning.  
Each Region is made up of bytes that represent variables and audio data. The structure of a Region is the .a18 file format along with a trailing representation of the light sequences to be played alongside the audio. For compressing audio, we are only interested in this intial .a18 section of data. Each of these sections starts with four bytes that represent the length of the audio compression (Image 1: "42 88 00 00") . Followed, are two bytes denoting the bitrate (Image 1: "80 3E" or translated, "16000").The remainder of data is the compressed audio as a result of the A1800 codec "audio squisher."
##### Image 1. The beginning of Region 1 (first frame) of Big Shark Little Shark Baby Shark.
<img width="545" height="245" alt="image" src="https://github.com/user-attachments/assets/f05d9bcd-abf1-4351-a893-0afb9b99461f" />

### Framing



### Gain Decode

### Bit Allocation

### Subframe Decode

### Inverse Filterbank

### Putting the Pieces Together (Synthesis)