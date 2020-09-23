Memory partitioning means you're splitting the memory into different groups or sections. These sections are called partitions. Operating systems use memory partitioning so your machine can multitask. This is either split into Fixed Partitioning or Variable Partitioning.

Fixed Partitioning is splitting up the physical memory into partitions so the process can use it.

Variable Partitioning is just like Fixed partitioning, but instead of having a fixed amount of memory upon creation, the partition size can be changed even after creation.

Virtual memory lies and tells the application program that it has grouped up working memory while the memory might actually be fragmented or located on the disk drive. Virtual memory helps make computing of large applications easier and uses RAM more efficiently. Both the OS and CPU share in the virtual memory management. 

Paging is a technique where the physical memory is divided into equal size frames called pages and the program is also divided into equal sized pages. The page frame and the program page are the exact same size so any page can exactly fit in a page frame. This allows for an extremely efficient way of processing tasks and memory. 

Segmentation assigns permissions to the chunks of memory so when the User tries to run a program, the Operating System checks to see if the User has matching permissions. If they don't, the process wont run.

Processes have multiple states. Executing (meaning the process is currently running), Waiting (the process is able to run, but must wait in line in order for a free CPU slot to be open), Blocked (the process is waiting on an input signal or an output signal from either the User or another program), Suspended (It's able to run, but for some reason the process wasn't placed on the Queue), and Ready (The process is ready to execute).

Threads are separate scheduled parts of a single program. When a task is multi-threaded, that means it has multiple independent sub-processes, which work on a similar task. Threads allow us to break up a process into multiple pieces so it can be processed faster.

Process Scheduling schedules processes in different states. Some processes could be in the ready state, while others are in the waiting state. Process scheduling creates a time interval so the CPU can continue to execute after each process. It essentially gives the CPU constant tasks to work on to help keep your computer running. 


RAM is divided into 2 different types. Dynamic RAM and Static RAM. DRAM is less expensive but slower while SRAM is more expensive but faster. DRAM has to refresh the 0's and 1's while SRAM doesn't.

DDR RAM sends twice as much data as the older RAM sticks because it has double the data and is transmitted on both sides of the clock signal. DDR2 RAM uses 240 pins and is not compatible with DDR RAM. DDR3 RAM is almost identical to DDR2 RAM except it has an 8-bit buffer and not a 4-bit buffer. It is not compatible with DDR2 RAM. DDR3L RAM operates at a lower voltage than DDR3 RAM. DDR4 RAM operates at a lower voltage than DDR3 RAM and also operates faster. It has 288 pins and cannot be compatible with DDR3 RAM. DDR4L RAM operates at a lower voltage than DDR4 RAM. The clock speeds of newer RAM sticks are significantly faster than its predecessors. 

Most motherboards today support dual-channel memory. Dual-channel means the motherboard handles processing of memory more efficiently by running two memory paths at the same time. That's why you would want to have two of the same RAM sticks spaced apart one slot, not right next to each other. And if you have 4 RAM sticks, to either make sure all 4 sticks are the same OR they are the same in pairs of two. For example, my computer has 4 identical RAM sticks of all the same size that take up all 4 slots. 

You can monitor memory usage in Command Prompt under the performance tab. You can also check other usages there. 

Unlike Hard Disk Drives that physically burn the information into the disk with a laser, Flash memory is a type of solid state memory that holds data even when there is no power going to it. USB flash drives can hold anywhere from a few megabytes to hundreds of gigabytes of data. 





Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?

Absolutely. There have been times Chrome has been stuck in some sort of memory usage loop and it ends up using a significant chunk of my RAM. There also have been cases where some of my video games have been stuck in a disk usage loop and would end up using 100% of my disk usage. I usually fix these problems by going into command prompt and force shutting down the tasks. 

Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)

I use USB Flash Drives all the time loaded with Linux .iso's to set up a new machine with Linux. I think making Hard Drives out of Flash Memory has its pro's of being super fast but maybe some cons of not being as precise.