# Welcome to the NDetect wiki!
## Table of Contents
1. [Links to other pages](https://github.com/CSCI150Fall18Team5/NDetect/wiki#10-links)
2. [Introduction](https://github.com/CSCI150Fall18Team5/NDetect/wiki#20-introduction)
3. [Description](https://github.com/CSCI150Fall18Team5/NDetect/wiki#30-description)
4. [Diagrams](https://github.com/CSCI150Fall18Team5/NDetect/wiki#40-diagrams)
5. [Requirements](https://github.com/CSCI150Fall18Team5/NDetect/wiki#50-requirements)
6. [Timeline](https://github.com/CSCI150Fall18Team5/NDetect/wiki#60-timeline)

# 1.0 Links
1. [Roadmap](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Project-Roadmap)
2. [Getting WinPCap to work with Visual Studio](https://github.com/CSCI150Fall18Team5/NDetect/wiki/Getting-WinPCap-to-work-with-Visual-Studio)
3. [UML Diagram (Alpha Version)](https://www.lucidchart.com/invitations/accept/fef54faf-50d2-4b94-acea-1c36213cfbe8)
4. [WireFrame](https://wireframepro.mockflow.com/view/M65448d0f1a06643f5c560a413f49a0ee1537916559115)

# 2.0 Introduction
## 2.1 Overview
This wiki first covers an in-depth description of the aspects of the project's scope. Sections are broken down to better illustrate the purpose and concept behind the application. In the next section requirements are given. This section serves as a reference for the developers to follow during development. Finally, a breakdown of our planned sprints are given, showing the flow of development and testing phases.

## 2.2 Scope
With the growing use of Cloud systems, there is an increased need to have insight on how these cloud servers are operating. IT Admins, Site Reliability Engineers, and Hobbyists alike need tools to provide insight into just how their Windows machines are connecting to the Internet. Our computers are able to handle thousands of simultaneous connections, and sorting through them with tools like Wireshark or Snort can be overwhelming. Shouldn't there be a tool that focuses on the Macro level of network connections?

## 2.3 Our Goal
Traditional packet capture software is tailored for inspecting packet structure and the data inside. NDetect is designed to give the operator a unique view of the network traffic by presenting it in a circular graph. This allows the user to focus less on the individual packets, and instead visualize trends of connections. NDetect is built on the same powerful WinPCap framework found in Wireshark, but instead focuses on visualization, trends of traffic, and information on the fly.

# 3.0 Description
### 3.1 Features
1. Capture packets from Network cards on the Host System. 
2. Set the capture mode as either packets destined for the host machine, or promiscuous mode, which can capture all packets on the network.  
3. Display statistics about the current collection of packets.
4. Provide a live stream of the packets being captured. This will show the packet as { Time_Stamp } [Source_IP (Host)]:[Port#] -> [Destination_IP]:[Port]. The {,},:,[, and ] are literals in that display. The source/destination may swap along with the arrow when packets are destined for the host machine.
5. Display the connections as a graph surrounding the host. May be extended to other visual forms in the future.
6. Filter the traffic presented in either Live Stream mode, or Graph Mode.
* By IP Address (To/From)
* By Protocol (HTTP, UDP, TCP)
7. Configure various options related to performance, output, and visualization.
* Set Limit of packets held per session
* Set the timeout per connection (Drops node from view after x seconds of no packets from that IP)
* Set the Console Display ( Statistics, Live Packet Feed, Both )
8. More to come...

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


# 4.0 Diagrams

## 4.1 UML Diagram
![UML Diagram](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/UML/NDetect_UML.jpeg)

## 4.2 WireFrame
### 4.2.1 Page 1:
![Wireframe](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/WireFrame/Page_1.png)
### 4.2.2 Page 2:
![Wireframe](https://github.com/CSCI150Fall18Team5/NDetect/blob/master/WireFrame/Page_2.png)


# 5.0 Requirements
### You will need the following libraries in order to use this product.
1. [WinPCap](https://www.winpcap.org/)
2. [GLUT Framework](https://www.opengl.org/resources/libraries/glut/glut_downloads.php)
3. [C++ Thread Library](http://www.cplusplus.com/reference/thread/thread/)

# 6.0 Timeline
<table>
 <tr>
    <th> Week 5-6</th>
    <th> 1. Ensure prototype is working for all Team Members.</th>
  </tr>
</table>
Timeline uses week count since the start of the semester. Subject to change with class progression.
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


