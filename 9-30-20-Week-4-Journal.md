Contiguous Allocation is when you determine a files maximum storage capacity before the file even reaches it. Once the file is created, It cannot exceed its max limit. 

Linked-List Allocation is creating multiple file blocks that point to each other so files can grow dynamically by adding additional blocks.

Segment-based allocation uses a segment table to allocate several areas of contiguous blocks. The file header then points to a table with beginning to end block pairs.

Indexed allocation uses an index to track all of the file blocks located on the computer. the user determines the maximum file size, and the file system allocates a file header with a bunch of pointers big enough to point to all of the blocks.

Multilevel indexed allocation uses certain index entries that point to index blocks instead of data blocks. The file header holds 15 index pointers. The first 12 pointers point to data blocks. The 13th pointer points to a single indirect block. The 14th pointer in the file header points to a double indirect block, and the 15th pointer points to a triple indirect block.

Inverted allocation allocates a disk block by hashing the file block content to a different disk block location.

Disk bandwidth is the total amount of bytes that have been transferred, and then its divided by the total time between the first request for service and the completion of the last transfer.

SSDs (or Solid State Drives) are storage devices that use nonvolatile flash memory instead of the traditional mechanical hard drive. SSDs eliminates the use for moving parts, making them significantly more reliable.

SSDs have something called a NAND structure, where 1 bit means there is no data stored in a particular location, and 0 bit indicating that there is data stored. NAND flash memory retains data even when the device is powered off. 

SSDs can also use Non-Volatile Memory Express, which allows for faster performance when accessing the flash memory in Solid State Drives.

SATA is a point-to-point interface, meaning that each device connects to the host through a specified link. SATA cables have a 7-pin cable that is more like a network cable than the traditional IDE cables used. SATA supports both internal and external devices. SATA has been used as sort of the "Industry Standard" for quite some time now.

When installing a new hard drive in a computer, you have to partition the drive and format it. This will allow for the drive to accept all of the operating system data.

Partitioning is when you divide the drive into separate sections so the computer can view it as multiple drives and not just one.

RAID Levels:
RAID 0: Data is written on two or more hard drives, which increases system performance. The hard drives are viewed as one.
RAID 1: Mirrors all of the current data on the first hard drive and backs it up to a secondary hard drive just in case the original hard drive fails.
RAID 0+1: Requires at least 4 hard drives. Combines the mirroring of RAID 1 with the data being written on multiple drives in RAID 0.
RAID 1+0 (or RAID 10): Just like RAID 0+1 but has a striped set from a set of mirrored drives. 


 