# How to Dump Cartridge Data
The data chip inside the cartridge contains the instructions for the projector to play timed audio, rotate the film carousel, and display certain colour lights. To access the data on this chip (p25d80sh), there are a number of invasive and non-invasive procedures to transfer the data to a computer. Once access to the internal chip is gained, there are several methods reverse-engineers have used to collect the data off LTSDM cartridges, however, these methods are invasive and destroy the cartridge casing and potentially the chip itself. Additionally, non-invasive procedures exist to retain the cartridge intact while still transferring desired data. This allows a cartridge to be played like normal on a projector even after data transfer has occurred.

## Invasive Procedures
### Integrated Circuit Extraction
One may carefully pull out the p25d80sh integrated circuit (the black box with wire legs on one side of the PCB). This IC can be then placed on a breadboard or directly interfaced with jumper wires to power and extract its data.

### Soldering Jumpers to Gold Pads of PCB
One may solder individual jumper wires to the gold fingers/pads of the PCB. Careful attention should be given to isolating connections between gold pads as to avoid short circuiting the chip.

## Non-Invasive Procedures
### Secondary Projector Dock Extraction
A second projector may be procured for the intent of disassembly. Within the projector, there is a black docking casing for cartridge insertion. Attached to this dock is a chip interface matching the gold pads on the cartridge chip. This interface sits on a breakout PCB that discretely separates each arm of the chip into individual wires that are then routed to the projector's MCU. Luckily, the wires connect to the main projector PBC (and its subsequent MCU) through a removable adapter. One may extract the whole cartridge docking unit while leaving the main PCB behind. Jumper wires can be then connected to the said wires at the female adapter end distal from the dock.

### Reduced Dock Extraction
Again, a second projector may be procured for the intent of disassembly. One may open the black docking casing by three or four screws to gain access to the chip interface itself (a small black port the chip physically contacts in the projector). Attached to this interface is a breakout PCB connecting each arm to a wire. The black interface itself can be unsoldered from the breakout board. It can be noted that this interface resembles an integrated circuit, allowing for its individual arms to slip into a breadboard.  
An unfortunate discovery is the fact that the width of the interface is too small to fit onto a typical breadboard nicely (it is one square short). Specific protoboard, breadboards, or soldering jumpers may be the solutions to this problem.