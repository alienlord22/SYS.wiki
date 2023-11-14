quick notes:
- make sure to use every setting used in screenshots or else stuff doesn't work 
- open chrome or some kind of application other than process monitor to get the graphs to show visible movement
- to find stuff in admin folders and/or perflogs, go to the LOCAL DISK in file explorer.


---- 
- % Disk Read Time | Amount of time your disks are being read | Less than 15-20%
- % Disk Time | Amount of time your disks are in use | Less than 15-20%
- % Disk Write Time | Amount of time your disks are being written to | Less than 15-20%
- % Idle Time | Amount of time your disks are idle or not performing any action | Over 85%
- Current Disk Queue Length | Amount of time the Operating System must wait to access the disks | Less than 1**
- Disk Reads/sec | Overall rate of read operations on the disk (Can be used to determine IOP’s to evaluate hardware needs and as a benchmark for hardware upgrades.) | Less than 70-80%*
- Disk Writes/sec | Overall rate of write operations on the disk (Can be used to determine IOP’s to evaluate hardware needs and as a benchmark for hardware upgrades.) | Less than 70-80%*
- Split IO/sec | Overall rate at which the operating system divides I/O requests to the disk into multiple requests. | On single disk volumes, a high Split IO/sec value may indicate a badly fragmented drive. Defraying may increase performance.

