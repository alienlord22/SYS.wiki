- Control C will stop a program from running
- Hit the windows key BEFORE the print screen key


to help troubleshoot system performance, you can use iotop to see if the system is struggling with disk throughput and I/O is actually processing. from there, you might be able to use iostat to see how much of the CPU is being used and how to see if something might be running that isn't supposed to, you can use sysbench to see what is going on with the RAM, and you can use ioping to see if things are traveling slower than usual/test the latency of the disk.