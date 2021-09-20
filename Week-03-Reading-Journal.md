Kevin Botsaris
9/19/2021
SYS-140-02


Memory Management 

Memory partitioning allows for the OS to multitask and multiprogram by splitting memory into sections, allocated for certain processes. In Fixed partitioning, the physical memory is split into sections.  Variable partitioning allows for change in size of sections of memory to prevent fragmentation, or inefficient use of memory. 

Virtual memory allows the OS to transfer data from RAM to disk storage to use RAM more efficiently.

Paging allows for physical memory to be divided into equal sized page frames along with the program. A program is loaded into available memory. A page fault occurs when a program accesses a page not mapped to RAM. The operating system takes steps invisible to the program to fix the page fault. 

Memory management steps include relocation of programs into various areas, protecting against unwanted interference by other processes, sharing accesses to other processes, organizing programs into modifiable and non-modifiable sequences, and organization of memory based on need vs available space. 

Memory segmentation is when the operating system divides the primary form of memory into segments with specific permissions and a specified length. The currently running program with the allocated permissions along with the offset within the segment is in the range specified by the length of the segment, it is permitted. A hardware exception is raised if not. 

Do different operating systems handle page faults differently?

Process Management 

A process is an executing program. These require resources from the CPU. A process can take the form of many different things, like an asynchronous activity or an instance of a program in execution. It is not the same as a program, which is a group of instructions vs a process being the activity. 

The OS works to track the active processes and allocate resources for them. A process requires resources like CPU time, memory and files. An OS needs a way to create and destroy processes. These include process creation, termination of processes, progress controlling, dispatching and other functions. For example, if a page fault occurs, the OS will block the state of a current process. This relates to the past section on memory management. 

A process as states of executing, waiting for a CPU to be available, Waiting on I/O, being suspended by the OS, and being actively ready. The OS has a table called the process control block with entries identifying a process with different forms of information. 

Threads are parts of a program that are independent, enabling programs to be split into separate pieces, and have those pieces run independently of each other. This allows for the sharing of resources to be more effective. 

Scheduling is the assignment of resources to tasks before they are used. It increases CPU utilization and allows for Throughput, the amount of work accomplished in a given time interval, to be maximized. There are different objectives of scheduling, including minimizing wasted resources, balancing resources, enforcing high priority processes and more. 

Technicians must understand memory terms, installation of memory, and ability to troubleshoot any problems that arise. There are different module types of memory. The motherboard needs a compatible chipset to support faster memory. These chipsets control the local bus, memory, cache memory and more. 

My computer personally uses two DDR4 16 gig memory sticks. My motherboard chipsets are not compatible with DDR3 or DDR2 RAM sticks. 

A swap file is a hard drive space that applications use as RAM. Keeping the hard drive clean of unneeded files and applications helps for efficient virtual memory usage and caching. I find this really interesting because it gives reason to why I keep my drives clean of unneeded applications and files that I didn’t think about before, and shows how disk management can lead to better virtual ram performance. 

The task manager is a performance utility that monitors memory usage. I have used the task manager religiously whenever a problem arises in terms of performance, internet speed or or if a background process is using too much power. I used task manager to make sure my SSD and RAM was installed correctly when I first built my PC. I also used it to check that my overclock on my CPU worked. It is a great tool that I have utilized for a long time. When looking at table 6.9, I can relate it to my current PC’s use of memory. How much is in use, available, committed etc. When writing this, I have 9.6 GB’s of memory in use and 22.1 GB available.

Flash memory is nonvolatile memory that holds data even when the computer is off, contrary to RAM. In smartphones and tablets, flash memory stores the OS. They work great for cheap and easy to use storage. 

Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?
    Yes, this happens a lot. Simply uninstalling or closing anything I haven’t touched for a while allows for me to keep my SSD high in storage space available. The task manager is great for showing which programs are using the most memory. Ending programs that are using unnecessarily high amounts of memory can help. 
 
 
 
Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)
 I don’t personally use flash drives/memory to store things, but I did use a flash drive to install windows OS on my newly built computer. I don;t think making hard drives out of flash memory is better because the flash drive or chip needs to be attached to the computer. If you have a two terabyte hard drive in the form of a flash drive, and you remove it, you now just have no storage on your computer unless you have an SSD or another hard drive. 

