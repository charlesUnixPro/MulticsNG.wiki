The specifications for the OR1K architecture can be found at [OR1K](http://openrisc.github.io/)

#General notes

## Number of general registers

From the OR1K 1.1 architecture reference manual:

>Thirty-two or sixteen 32/64-bit general-purpose registers – OpenRISC 1000
>implementations optimized for use in FPGAs and ASICs in embedded and similar
>environments may implement only the first sixteen of the possible thirty-two
>registers.

Therefore, this specification will be intended to cover both the 32 and 16 general register cases; the specification will, in general assume the 32 register case, but should not be interpreted as requiring them.

## Indirect chains

The DPS8-M supported arbitrary length indirect chains; I am not convinced that that feature is needed.

To support link snapping, it seems that an IPS/IPX style data structure is needed, with the ability to tag the structure as containing an unsnapped link

## New instructions

The OR1K has reserved space in the operation code set for 8 custom instructions. Each instruction uses 6 bits for the opcode, and has 26 bits available for operands and sub-codes.

## Strategy for append unit

I am envisioning that any instruction that uses a GPR as an address (when in appending mode), causes the GPR and the associated PR to be used by the append unit to generate the effective address.

## New registers

(Cribbing from the "Multics Differences Manual")

An "Append mode bit" is needed.

The page table structures will need to be modified to accommodate the the ring bracket, possibly the directed fault number and the R/E/W/P/U/G/C bits. (Cf. Segment Descriptor Word)
RCU/SCU the OR1K instructions and systems that manage machine state will need to be extended to support the append unit state data and any additional registers.

Pointer registers, containing: Segment number, ring number. In the DPS8M, the ITS tag is not in the pointer register; only in a ITS/ITP pair. I need to think about this. The DPS8M takes advantage of the fact that the word size (36 bits) was larger then the segment offset size (18 bits); this allowed tags to be stored in address. I am unsure how to emulate this behavior properly. I am thinking that a 'Load ITx' instruction is needed, which will fetch an ITx pair, and place the tag into the pointer register. So, e.g., loading a word through would look like:

>l.lits foo,r0
>l.ld r2,r0

The l.lits fetchs the ITS pair from memory, loading R0 and PR0 with the decoded ITS fields, and the l.ld 
uses PR0 and R0 to from the address and load r2 and r3 with the double word pointed to by the ITS pair at foo. Note that the 'link snap' fault must occur during the l.lits instruction, as the address of the ITS pair will have been load by the time the l.ld instruction executes.


# Instructions that use GPRs as addresses

Scanning the architecture manual for "effective address" yields:

* l.j Jump
* l.jal Jump And Link
* l.jalr Jump And Link Register
* l.jr Jump Register
* l.lbs Load Byte and Extend with Sign
* l.lbz Load Byte and Extend with Zero
* l.ld Load Double Word
* l.lhs Load Half Word and Extend with Sign
* l.lhz Load Half Word and Extend with Zero
* l.lwa Load Single Word Atomic
* l.lws Load Single Word and Extend with Sign 
* l.lwz Load Single Word and Extend with Zero
* l.sb Store Byte
* l.sd Store Double Word
* l.sh Store Half Word 
* l.sw Store Single Word
* l.swa Store Single Word Atomic 

