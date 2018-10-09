# Getting WinPCap to work with Visual studio

1. First, download and install [WinPCap](https://www.winpcap.org/install/default.htm). This will install the drivers that WinPCap uses to extract packets from the Operating System.
2. Then, you'll need the [Development Tools](https://www.winpcap.org/install/bin/WpdPack_4_1_2.zip), which give access to the underlying system. For our project, you can store this on the C:\ Drive.

## When you create the Solution File:
1. Right click the Project in the Solution Explorer, and select Properties
2. Go to C++ > General, and add "C:\WinPCap_Dev\WpdPack\Include" folder to "Additional Include Directories"
3. Under C++ > Preprocessor, add WPCAP and HAVE_REMOTE to that list
4. Go down to Linker > General , and add "C:\WinPCap_Dev\WpdPack\Lib" to "Additional Include Directories"
5. In Linker > Input, add "wpcap.lib;Packet.lib;ws2_32.lib" to "Additional Dependencies"
6. Be sure to add `#include <pcap.h>` to your pch.h file.