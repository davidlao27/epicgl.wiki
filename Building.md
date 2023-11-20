Hello! Welcome to the very first page of the wiki/documentation for the original EpicGL designed for Linux.
<br><br>
# Install requirements
First off, you'll need a compatible Linux distro (generally any) with build tools (g++), a 64-bit computer (amd64) and the following libraries:
<br>
`sudo apt-get install -y libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev libglew-dev libsoil-dev freeglut3-dev`
<br><i>(also install OpenGL if you dont have it)</i><br><br>
Please do keep in mind some other libraries may be required, the library list should be up to date for the latest code BUT I may have missed some.

# Building
You can now execute the following:<br>
`g++ main.cpp -o EpicGL_Linux64 -static-libstdc++ -static-libgcc -lGLEW -lGLU -lSOIL -lglut -lGL`ç
<br><br>
Finally, you should at this point now find yourself with a 64 bit build for Linux EpicGL, the very original! :D