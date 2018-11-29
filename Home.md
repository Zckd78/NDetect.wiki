# Welcome to the NDetect wiki!
## Table of Contents
1. [Links to other pages](https://github.com/CSCI150Fall18Team5/NDetect/wiki#10-links)
2. [Introduction](https://github.com/CSCI150Fall18Team5/NDetect/wiki#20-introduction)
3. [Description](https://github.com/CSCI150Fall18Team5/NDetect/wiki#30-description)
3. [Formal Requirements](https://github.com/CSCI150Fall18Team5/NDetect/wiki#40-formal-requirements)
4. [Diagrams](https://github.com/CSCI150Fall18Team5/NDetect/wiki#50-diagrams)
5. [Usage Requirements](https://github.com/CSCI150Fall18Team5/NDetect/wiki#60-usage-requirements)
6. [Timeline](https://github.com/CSCI150Fall18Team5/NDetect/wiki#70-timeline)

# 1.0 Links
1. [Getting WinPCap to work with Visual Studio](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Getting-WinPCap-to-work-with-Visual-Studio)
2. [Including GLUT into the Visual Studio Project](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Including-GLUT-into-the-Visual-Studio-Project)
3. [Introduction to Computer Graphics](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Introduction-to-Computer-Graphics)
4. [Project Roadmap](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Project-Roadmap)
5. [UML Diagram (Alpha Version)](https://www.lucidchart.com/invitations/accept/fef54faf-50d2-4b94-acea-1c36213cfbe8)
6. [WireFrame](https://wireframepro.mockflow.com/view/M65448d0f1a06643f5c560a413f49a0ee1537916559115)

# 2.0 Introduction
## 2.1 Overview
This wiki first covers an in-depth description of the aspects of the project's scope. Sections are broken down to better illustrate the purpose and concept behind the application. In the next section requirements are given. This section serves as a reference for the developers to follow during development. Finally, a breakdown of our planned sprints are given, showing the flow of development and testing phases.

## 2.2 Scope
With the growing use of Cloud systems, there is an increased need to have insight on how these cloud servers are operating. IT Admins, Site Reliability Engineers, and Hobbyists alike need tools to provide insight into just how their Windows machines are connecting to the Internet. Our computers are able to handle thousands of simultaneous connections, and sorting through them with tools like Wireshark or Snort can be overwhelming. Shouldn't there be a tool that focuses on the Macro level of network connections?

## 2.3 Our Goal
Traditional packet capture software is tailored for inspecting packet structure and the data inside. NDetect is designed to give the operator a unique view of the network traffic by presenting it in a circular graph. This allows the user to focus less on the individual packets, and instead visualize trends of connections. NDetect is built on the same powerful WinPCap framework found in Wireshark, but instead focuses on visualization, trends of traffic, and information on the fly.

# 3.0 Description
### 3.1 Features
1. Select the Network Card Interface to begin capturing.
2. Capture packets from Network cards on the Host System. 
3. Set the capture mode as either packets destined for the host machine, or promiscuous mode, which can capture all packets on the network.  
4. Display statistics about the current collection of packets.
5. Provide a live stream of the packets being captured. This will show the packet as { Time_Stamp } [Source_IP (Host)]:[Port#] -> [Destination_IP]:[Port]. The {,},:,[, and ] are literals in that display. The source/destination may swap along with the arrow when packets are destined for the host machine.
6. Display the connections as a graph surrounding the host. May be extended to other visual forms in the future.
7. Filter the traffic presented in either Live Stream mode, or Graph Mode. 
   1. By IP Address (To/From)
   2. By Protocol (HTTP, UDP, TCP).
8. Configure various options related to performance, output, and visualization.
   1. Set Limit of packets held per session
   2. Set the timeout per connection (Drops node from view after x seconds of no packets from that IP)
   3. Set the Console Display ( Statistics, Live Packet Feed, Both )
9. More to come...

### 3.2 Components of the program
The application will be a stand-alone executable. The interface of the application will be split between a console window, and the GUI window. 
### 3.2.1 Console
The console will hold the statistics of all data collected through packet capture activities. This will include items such as:
1. Outgoing bandwidth
2. Incoming bandwidth
3. Number of packets captured (Total Packets)
4. Most prominent Protocol (HTTP, FTP, etc...)
5. More to come..
### 3.2.2 GUI Window
The GUI window will be rendered by the GLUT framework. GLUT provides abstract functions to access OpenGL features, such as drawing 2D and 3D objects in a window. This will be used to render our 2D graph of connections. With the framework, it's even possible to render the network graph in 3D, so that features such as zooming and panning are supported with fewer lines of code. 

# 4.0 Formal Requirements
## 4.1 User Interface Requirements

### UIR1
* Description: Choose the Network Interface
* Rationale: In order to select specific Wifi or Ethernet connection
* Dependancy: None

### UIR2
* Description: Display Statistics about the current capture
* Rationale: To give the operator useful information about the current connections
* Dependancy: FR1

### UIR3
* Description: Provide a visual graph of connections
* Rationale: To display the connections visually by using nodes and connecting lines.
* Dependancy: FR1

### UIR4
* Description: Enter the configuration menu
* Rationale: The operator needs to have a way to change the Capture Engine configuration
* Dependancy: FR1

### UIR5
* Description: Connection Statistics display in the console
* Rationale: The operator needs to view the connection statistics during a capture
* Dependancy: FR1

### UIR6
* Description: Live Packet stream displays in the console
* Rationale: The operator needs a view of the packets on the fly.
* Dependancy: FR1

### UIR7
* Description: Combination Connection Statistics/Live Packet stream displays in the console
* Rationale: The operator needs to view both statistics and smaller view of live packets
* Dependancy: FR1

## 4.2 Functional Requirements

### FR1
* Description: Start Network Capture Session
* Rationale: To provide a stream of packets from the Capture engine to provide live stream, statistics, and graph data.
* Dependancy: UIR1

### FR2
* Description: Set capture mode
* Rationale: To determine whether to capture packets to/from the host machine only, or promiscuous mode, which captures all packets intercepted.
* Dependancy: FR1

### FR3
* Description: Set a display filter
* Rationale: To limit the display of packets/connections to those matching the filter criteria.
* Dependancy: FR1

### FR4
* Description: Set a display filter by IP Address
* Rationale: To limit the display of packets to those containing the specific IP Address
* Dependancy: FR3

### FR5
* Description: Set a display filter by Protocol
* Rationale: To limit the display of packets to those of the desired Protocal
* Dependancy: FR3

### FR6
* Description: Set the Limit of packets held in a session
* Rationale: To manage the number of packets held in memory that will be the basis for the network graph.
* Dependancy: UIR4

### FR7
* Description: Set a connection timeout
* Rationale: To configure the time that a connection will stay in view on the graph.
* Dependancy: UIR4

### FR8
* Description: Set the console display mode
* Rationale: To change the mode in which the console displays
* Dependancy: UIR4

## 4.3 Non-Functional Requirements

### NFR1
* Description: Application needs to capture capture packets from the network interface. WinPCap library provides this interface.
* Rationale: Program needs to capture packets.
* Dependancy: None

### NFR2
* Description: Application needs to display the connection graph.GLUT will provide this
* Rationale: Program needs to have a framework for displaying the visual graph. 
* Dependancy: None

### NFR3
* Description: Application captures packets in the background
* Rationale: Program needs to maintains responsive while packets are captured.
* Dependancy: None


# 5.0 Diagrams

## 4.1 UML Diagram
![UML Diagram](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/UML/NDetect_UML.jpeg)

## 4.2 WireFrame
### 4.2.1 Page 1:
![Wireframe](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/WireFrame/Page_1.png)
### 4.2.2 Page 2:
![Wireframe](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/WireFrame/Page_2.png)

## 4.3 Class Diagram
![Class Diagram](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/ClassDiagram/NDetectClassDiagram.jpeg)

## 4.4 Sequence Diagram 
![Class Diagram](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/SequenceDiagram/Sequence.png)

# 6.0 Usage Requirements
### You will need the following libraries in order to use this product.
1. [WinPCap](https://www.winpcap.org/)
2. [GLUT Framework](https://www.opengl.org/resources/libraries/glut/glut_downloads.php)
3. [C++ Thread Library](http://www.cplusplus.com/reference/thread/thread/)

# 7.0 Timeline
Timeline uses week count since the start of the semester. THIS IS OUT OF DATE!
### Week 5-6
1. Ensure prototype is working for all Team Members.
2. Solidify the features and requirements.
3. Assign team member roles 
4. Create a GitHub Policy for code changes.

### Week 7-8
1. Design prototype of our Console output, and possibly GUI.
2. Begin threading prototyping in separate program.
3. Have a Sprint planning for bugs and features.
4. Create a console user interface diagram to use in designing the output.

### Week 9-10
1. Begin using DTO's (Data Transfer Objects) from Capture Engine to derive statistics during capture session.
2. Attempt to integrate threading into project.
3. Start researching/implementing our GUI interface. Create UI diagrams for requirements.

### Week 11-12
1. Try for feature complete on our Console output at this point.
2. Continue tuning the GUI for better usability.
3. Start researching the Alerting feature. May require mutex or conditional variable.
4. Test other networks, other modes. Make a Test Plan.

### Week 12-14
1. Bug Fix Sprint, work on fixing any edge cases.
2. Code Cleanup
3. Optimizations

### Week 15-16
1. Prepare Presentation for last week.
2. Test Test TEST!
3. Finalize the code, compile for Release. 
4. Make sure the application can be loaded onto another machine. Make libraries static?


