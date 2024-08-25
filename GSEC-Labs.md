## Lab 1.1

Common Commands for Tcpdump
| Command Line Parameter | Explanation                                                                                                                 |   |   |   |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|---|---|---|
| -n                     | Don't resolve hostnames or well-known port numbers to their service.                                                        |   |   |   |
| -r file                | Specify an existing pcap file to read from instead of a network interface.                                                  |   |   |   |
| -i interface           | Specify from which network interface you would like tcpdump to sniff. This generally requires administrative permissions.   |   |   |   |
| -D                     | Display interfaces                                                                                                          |   |   |   |
| -w file                | Specify a new pcap file to place filtered packets in.                                                                       |   |   |   |
| -s snaplen             | Snapshot length, or the number of bytes to capture per packet. Default is 262,144 bytes but this may vary across platforms. |   |   |   |
| -c count               | Number of packets to capture before tcpdump automatically exits.                                                            |   |   |   |
| -X                     | Show packet contents in hexadecimal and ASCII.                                                                              |   |   |   |
| -e                     | Display Ethernet header data.                                                                                               |   |   |   |
| -v                     | Display verbose output                                                                                                      |   |   |   |
| -#                     | Display line/packet number                                                                                                  |   |   |   |
| expression             | Specify a Berkeley Packet Filter (BPF) statement to filter traffic.                                                         |   |   |   |