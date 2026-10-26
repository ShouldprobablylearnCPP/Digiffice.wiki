# Current Testing Results

## Digiffice Allnote

### General

21/04/2026:

| Metric | Digiffice Allnote (Note-Taker) | Industry Standard |
| :--- | :--- | :--- |
| **Boot from Homepage** | < 0.5 seconds | ~1.5 seconds - 3.0 seconds |
| **RAM Usage (idle)** | ~30MB | ~80-90MB |
| **RAM Usage (imported image)** | ~65-70MB (~90MB if also including homepage RAM usage) | ~100MB |
| **Install Size** | ~20MB | 500MB - 2GB |
| **File size (~100 words text)** | ~0.9KB (.dgan) | ~4.2KB (.onepkg) |
| **File size (1080p image)** | ~420KB (.dgan) | ~640KB (.onepkg) |

Specs of tested computer: Ryzen 7 5700X (8 cores, 16 threads), 32GB DDR4 Memory, Nvidia RTX 3060, Tested on Windows 11

27/08/2026:

Install size of Digiffice is ~8.6MB, not including setup files. Setup.exe and DigifficeInstaller.msi equate to 12.3M.

26/10/2026:

* Install size is now roughly 9MB, with the Installer being about 12MB.
* DGAN files are the same size.
* Memory is difficult to measure, but it is about 100-110MB of RAM on a 720p image, and can be anywhere between 110MB-150MB using a 1080p image. This is an increase, however, usage does decrease overtime, especially when idle. This is because of how .NET's garbage collector behaves. Despite this, after a little bit of usage, memory stays fairly stable. If you compare to Microsoft OneNote, it actually uses less memory - using the same test, Microsoft OneNote uses ~190MB of RAM.
* Performance has taken a minor hit - optimisations will come.

Specs of tested computer: Ryzen 7 5700X (8 cores, 16 threads), 32GB DDR4 Memory, Nvidia RTX 3060, Tested on Windows 11

### File Writing/Reading

**29/04/2026:**

Partial file reading - reads header and structure of default DGAN file (1 chapter, 1 page) in 0.1-0.2 seconds. File size ~0.8KB.

Specs of tested computer: Ryzen 7 5700X (8 cores, 16 threads), 32GB DDR4 Memory, Nvidia RTX 3060, Tested on Windows 11

**24/05/2026:**

Full file reading - Read the header, structure and elements of a DGAN file (1 chapter, 1 page, 1 textbox) in ~0.2 seconds. File size 537 bytes (~0.5KB).

Specs of tested computer: Ryzen 7 5700X (8 cores, 16 threads), 32GB DDR4 Memory, Nvidia RTX 3060, Tested on Windows 11

**1/06/2026:**

Full file reading - Read the header, structure and elements of a DGAN file (1 chapter, 1 page, 1 textbox, 1 JPEG image (~42.1KB)) in 0.25-0.3 seconds. File size ~37.1KB.

Specs of tested computer: Ryzen 7 5700X (8 cores, 16 threads), 32GB DDR4 Memory, Nvidia RTX 3060, Tested on Windows 11

## Digiffice Peercompute

### Establishing connections

**24/08/2026:**

Using TCP/IPv4, a connection between 2 instances of Peercompute can be established very quickly.

In my testing, I used my host computer and a virtual machine. If you look in the code (specifically P2PNode.cs) you can find the connection code - it is very basic and not at all the final framework, which will pull the information from the database. In my test the connection was established by the virtual machine. I inputed the required information and immediately it began to transfer information. The only concern with this currently is that the VM doesn't respond to the host if the host establishes the connection. I'm guesing this is to do with NAT, so I may need to implement NAT traversal, depending on future testing results.

At this point the command system between peers is not finished, but when done will allow for synchronisation, collaboration and a simple chat system. I also plan to implement audio/video calling and image sending but I have not yet thought of how I will go about doing it. The image sending will probably be similar to how Allnote handles file writing/reading, and send the raw binary data. This method works perfectly fine for images, and I'm guessing will also work with audio, but video calling will be challenging because of the amount of data required to send.

The host computer had a network speed of ~6-7MB/s download speed, and the virtual machine was slightly slower at ~5MB/s download speed

# NOTES

1: File writing/reading can use more CPU resources due to the use of brotli compression. Whilst it reduces file sizes, it is more complex than standard zip compression. Despite this, almost any CPU can perform these tasks quickly.

2: Due to the interop structure, the first instance of WPF will take a few seconds to initiate, but once it is intiated causes no extra issues.