![Infographic](https://github.com/mtkimmins/LTSDM_hack/blob/main/Images/Roadmap.png)
# MILESTONES:
- ~~Chip data dump~~
- ~~Identify modifiable data~~
- Create modified data
- Reupload mod data to chip
- Create new film
- 3D printing a new case

# CURRENT FOCUS
My focus is to isolate similarities between chip dumps and create a template for my own data
1) ~~start with making gold standard bins~~
2) ~~compare gold standard (GS) bins~~
3) ~~Stratify regions of code~~
4) Identify audio chunks
5) Identify light control chunks
6) Identify carousel turn chunks
7) Identify audio play/pause chunks (if exist)
8) Identify compression algorithm for audio
9) Identify pattern for light controls
10) Identify pattern for carousel turning controls
11) Identify pattern for on/off audio controls

# Questions to be Validated
* What is the significance of the first 4 bytes of Region 13?
* What does inter-Region comparison reveal about Region structures?
* Does the first 4 bytes of each Region match its Region's size?
* What is the significance of the conserved byte three and four of Segment 3?
* What is the significance of Segment 4's conservation between cartridges?
* (Double check) In what addresses are Segment 2 conserved?
* When does Segment 4 start? When does Region 13 start?
* What are the sizes of each segment and region (by cartridge)?