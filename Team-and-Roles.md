
# Team
* Zachary Scott
* Fernando Molina Rodriguez 
* Ivan Vasquez
* Rabert Danyali

# Roles
## Rabert - Statistics
* Need to create a class that can crunch the data, and deliver the statistics
* Should design objects that can hold data in a stack/queue/array
* Create a manager class that uses these data objects to return a single number
* Consult with the Wiki page to find statistics to calculate
		
## Fernando - Threading
* Need to get the packet capture in the background
* Tasked with creating a small threaded program
* Create a small prototype that will increment a number and update the console
* Look into threading the entire Capture Engine so that it can run in the background.
		
## Ivan - Console Output
* Needs to figure out how to maintain the console output
* Create Multiple Console Views
1. Statistics Only
1. Live Stream
1. Combo (Stats on top, live stream below)
	
## Zachary - GUI Graphics and Packet Capture
* Create objects to contain the important data from packets captured
* Maintain those objects, maximum number of packets to hold in memory
* Drop older packets (FIFO)	
* Will create a GLUT prototype inside the NDetect project
* Create a workflow that starts the capture, and then opens the GUI window
* GUI Window will accept key commands to control both the GUI and the Console
		