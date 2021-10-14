Kevin Botsaris
9/26/2021
SYS-140-02


File Allocation

Contiguous Allocation has files occupying a contiguous space with each other, and the file can not grow beyond the size of which it was created. 

Linked-List Allocation actually allows for files to grow with allocation of blocks. Each file block is given a file header. They are linked through the file header, and thus not contiguous. This means they can be anywhere in the disk. Reading this from my view, it seems that it is susceptible to fragmentation easily. 

Segment-Based Allocation splits the blocks into segments, and the file header goes to begin and end blocks. Random accesses are not as fast as contiguous allocation, as the begin block and end block need to be located that contains the targeted byte. 

Index Allocation has one block, the index block, containing all the pointers that lead to files. The user declares the max file size and a header is allocated for all pointers. A downside is that file blocks can be scattered all around the disk. 

Multilevel Indexed Allocation is a storage method used by the Linux OS. Index entries point to index blocks instead of data blocks. The file header holds 15 index pointers, with the first 12 pointers pointing to the data blocks. The 13th pointer points to one block with 1,024 additional pointers to data blocks (this is confusing!). The 15th pointer points to a triple indirect block with another 1,024 pointers to double indirect blocks. 

Inverted Allocation is great for things like backups where storage capacity is the biggest concern, with the speed not really mattering. A disk block is allocated by hashing the file block content to a disk block location. 

Secondary Storage

Computers need to store the data they have. In a perfect world, all this would be done on main memory, but main memory is too small and is volatile. Secondary storage is what is used to store large amounts of data permanently. 

Disks can be used to store data. They have different platters which are divided into several tracks, and each track has several sectors. Each platter also has two surfaces. These parts are read/written to on a block device. 

The OS dictates the efficient use of hardware. Disk drives need to have a fast access time and disk bandwidth. Disk bandwidth is the total number of bytes transferred divided by the total time between the first request for service and completion of the last transfer. Seek time is the time taken to move the read/write head to the track/cylinder on the storage device. Latency time is the time taken for the disk to spin around for the sector. Transfer time is the time taken to perform the data transfer between the disk and main memory. 

Storage Devices Overview

Storage devices hold all the data we want on our computer. Data can be stored on a physical server that is carried around, like a flashdrive, or it can be stored through a storage device on the internet. Big companies like Microsoft or Google allow for its recipients to buy cloud storage. 

Hard Drive Overview

Hard drives are popular for storing data. They can be mounted in the computer or connected externally. Hard drives can store multiple terabytes worth of data, and come in different form factors. They can also be placed in an external enclosure. 

SSD Overview

SSD’s eliminate the need of moving parts that hard drives have. This makes them much faster when accessing data. They are used in PC’s, laptops and are common in tablets. They are used in multiple industries, like the automotive industry and medical field. Data is also written differently between SSDs and hard drives. SSDs may have to erase or move data and then write the information to memory. SSDs can fall victim to write amplification and wear leveling. Since SSDs are overall faster than hard drives, the biggest disadvantage is the cost. 

Hard Drive Interfaces Overview 

An interface is used to govern the set of rules a hard drive uses to operate. There are two major hard drive interfaces, integrated drive electronics and Small Computer System Interface. They both allow for multiple devices to attach to the same bus. Today, serial architecture is favored. This consists of SATA and SAS devices. 

A cluster is the smallest amount of space reserved for one file, made up of a specific number of sectors. A hard drive has a certain number of sectors per track. A cylinder is all the tracks on a hard drive. 

Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.

I have used cloud storage, but I prefer storing things locally. This is because I can structure everything how I want to, and also store games and videos/pictures that I don’t need to access on the internet. I don’t even know how cloud storage would work with video games. It sounds like it wouldn’t work. 

Based on the storage management handout, do you think contiguous, chained, or indexed allocation is the best method for allocating hard drive space?
From reading, it seems that fragmentation is a big problem that can be encountered with multiple of these storage methods. I feel like contiguous allocation can suffer the least from fragmentation because the pointer will be stored on an index block. 
