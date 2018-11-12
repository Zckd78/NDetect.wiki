# Prerequisites 
First, you'll need to download the GLUT library.
[www.xmission.com/~nate/glut/glut-3.7.6-bin.zip](http://www.xmission.com/~nate/glut/glut-3.7.6-bin.zip)
Unzip this folder, and place the glut32.dll in NDetect/Debug folder. The other header and library files will be included when I merge the UIR3 branch.

# In Visual Studio
In the Visual Studio project properties:
1. VC++ Directories  > Include Directories: Add the NDetect\Include folder
2. VC++ Directories  > Library Directories: Add the NDetect\Lib folder	
3. Linker > Input Additional Dependencies: Add "opengl32.lib"