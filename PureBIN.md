[LINK TO CODEBASE](https://github.com/mtkimmins/LTSDM_hack/tree/main/PureBin)

### **Keywords**
* Dump = a singular instance of data scraped from a particular cartridge chip.
* Mutation = a difference in byte data between one or more dumps of the same cartridge.

___

### **Purpose**
It was difficult to identify significant data during initial analysis of cartridge data dumps.
Repeated data dumps of the same cartridges revealed variance in binary, suggesting faulty data.
Data required to be cleaned to accurately represent what was on the flash chip.
Manually consolidating over 5.2 million bytes per cartridge copy consumed a large amount of time.
From initial hand-consolidation, it was revealed that most variances were several small chunks of mutations unique to 1 of 5 dumps sorted through.
PureBIN was created to automate the consolidative cleaning of isolated mutations.

### **How it Works**
PureBIN was a makeshift application created to allow the automatic consolidation of binary into a democratically agreed upon "gold standard" from 5 successive dump copies of a single instance of a cartridge. It takes an input of 5 .bin files of 1MB in length. It outputs a new .bin file correcting all the isolated mutations varying in ONLY 1 of the dumps analyzed. Other mutations that varied in 2+ dumps analyzes were flagged and the cleaning process abandoned.

### **Future Direction**
I would like to make this application with a proper GUI, variance in the number of .bin inputs allowed, flagging complex mutations is replaced with an action decision (correct to mutation A or mutation B, or abandon process).