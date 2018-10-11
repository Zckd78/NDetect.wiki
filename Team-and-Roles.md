
# Team
* Zachary Scott
* Fernando Molina Rodriguez 
* Ivan Vasquez
* Rabert Danyali

# Roles
## Rabert - Statistics
* Need to create a class that can crunch the data, and deliver the statistics
* Will use the Packet objects from the Capture Engine
* Create a manager class that uses these data objects to return each statistic
* Consults with the Wiki page to find statistics to calculate
		
## Fernando - Threading
* Need to get the packet capture in the background
* Tasked with creating a small threaded program as a prototype
* Will eventually integrate the threading into the project
* Look into threading the entire Capture Engine so that it can run in the background.

## Ivan - Console Output
* Needs to figure out how to maintain the console output
* Create methods to handle clearing the screen and displaying everything.
* Create Multiple Console Views
1. Statistics Only
1. Live Stream
1. Combo (Stats on top, live stream below)

## Zachary - GUI Graphics and Packet Capture
* Create the CaptureEngine to handle grabbing packets from the network
* Maintain Packet objects in memory, maximum number of packets to hold
* Will create a GLUT prototype inside the NDetect project for the graphical display
* Create a workflow that starts the capture, and then opens the GUI window
* Code the GUI Window will accept key commands to control both the GUI and the Console
		