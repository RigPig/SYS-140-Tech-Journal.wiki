Kevin Botsaris
9/12/2021
SYS-140-02

Processor Overview

A processor is a required component of every computer. It performs instructions, coordinates operations and makes calculations and decisions for the computer. Some would call it the brain of a computer. 

Motherboards have chips that are designed to work with the CPU. These components need to have quality specifications at the level of the CPU to be able to keep up with it. This reminds me of when I built my PC in February, and taking into consideration the specifications of other components like the GPU to make sure nothing bottlenecks, or under performs. 

Intel and AMD are the leaders in CPU development for desktop and laptops, while other manufacturers like Apple and Motorola make CPU’s for mobile devices. 

Processor Basics

Processors perform their actions at speeds measured by gigahertz. They also process bits at one time to the processor's register size. 

When I built my PC, these were definitely things I looked at when buying my CPU. I have an i-7-10700k that runs at 3.80Ghz base speed. I overclocked it to run at around 5Ghz speed. My motherboard is only compatible with intel processors, but it will be able to upgrade to intels 11th generation processors if I ever feel the need. Otherwise, I would have gone with an amd processor. 

Buses in processors transfer data between computer components. The 8086 processor has an internal data bus with 16 with a 16 bit word size, while today's processors have 64 or 128 internal data bus lines. 

Doing research, I found that Intel has not used a system bus in their processors since the core 2 era. This really fascinated me because it seems that technology has already surpassed parts of this textbook, making it seem sort of outdated. From my understanding, they use PCIe lanes which are different from buses in that they are high-speed serial computer expansion buses that attach hardware devices to the computer. In my processor, if I wanted to print something, they travel on the PCIe lanes instead of a “bus”. 

Cache

The instructions/data that the CPU needs to operate can be found in one of three places: the cache memory, motherboard memory or the hard drive. Hard drive memory is the slowest of the three, while Cache memory is the fastest as it allows for data to continuously flow through the CPU. This memory is located on the processor, hence it is fastest as it doesn’t need to go to the hard drive or the motherboard to access data. 

On my PC, I don’t have a hard drive. My CPU has 16 Megabytes of “Intel Smart Cache”. It seems like Intel’s way of saying that it’s really, really fast. 

Clocking

Connecting earlier to the buses, the bus seems to act as the transfer tool and the clocking is the signal produced that mediates the transfer of the 1s and 0s to and from the processor. My question is, how does this work with an intel CPU that is past the second generation if it doesn’t utilize buses? Does it do the same with PCIe lanes, but just at a faster speed? 

GPU

People who want better video performance buy GPU’s. Integrated GPUs are present on Intel and AMD processors today, but most high spec modern games will run poorly on them without a separate GPU entirely. CPUs contain core processors, while GPUs contain hundreds of smaller core processors. 

Having an outside GPU that isn’t an integrated graphics processor can help reduce workload on the system. On my PC, I have an integrated Intel GPU, but I also have a geforce rtx 3070 so that I can edit videos in my free time and play higher end games. It lets me process more data at a faster speed than doing it all through the integrated GPU on my Intel processor. It’s really cool learning how all these different parts of my pc work together, as I built my pc from scratch. I can remember back to putting these individual parts in my PC and use this information now to understand how they are working today in my computer. 

Processor Cooling 

CPUs need to stay cool in order to work properly. AMD and Intel have built in technologies that turn off unused parts of the processor when they aren’t in use. 

My PC uses a liquid cooling system to keep the processor from overheating. Reading about it here is really amazing because I always had thought that it was just a liquid alone that cooled the processor. Seeing that it works similar to a refrigerator, converting gas to a liquid and then back to a gas is eye opening and gives me more insight into how my PC is running even as I write this. I remember applying the thermal paste and sticking the cooling unit on top, hoping I didn’t use too much or too little thermal paste. 

Chipsets

Chipsets are found all across the motherboard. PCIe slots can be used to plug in GPUs. I remember looking up what PCIe slot I should plug my GPU into to get the most efficiency, the x16 or x4 slot. PCI slots can allow for connection of network cards, modems and many other devices. 

Going into the device manager, I can see that my computer chipset is located in the PCI bus 0. 

 
"The chapter portrays pipelines as an unquestioned benefit, but can you think of any downsides to pipelining, or any scenarios where pipelining may not be effective?"
https://www.elprocus.com/pipelining-architecture-hazards-advantages-disadvantages/
I read this article to get a better understanding of pipelining. I really like the diagrams as they helped me understand a bit more about how pipelining works and how it executes each step per clock cycle of the processor. Some instructions are not suitable for pipelining, as they can stall the pipeline or flush it completely. I am struggling to understand the examples given of pipeline hazards. 
 
 
"Consider the tasks you typically use your personal computer for. Would you benefit more from increasing the amount of cache/RAM (faster access, but more expensive) or disk storage (slower, but cheaper)?"

It is hard to say. If I could swap over to a computer with disk storage valued over RAM, and try to edit a video and compare the speeds to editing a video on my current computer I could give a definite answer. Speculating now, I would say that I would benefit more from an increased amount of RAM as I use it for more than one thing. I don’t just have RAM to game, or only to edit videos, or only to have a lot happening at one time, I have it for all of these to be working multiple times a day to do what I enjoy.  
