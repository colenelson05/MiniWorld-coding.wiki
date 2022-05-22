Welcome to the MiniWorld-coding wiki!
The purpose of this assignment was to create a maze using MiniWorld that contained 9 objects, all with different attributes. The manipulated code was the environment code for FourRooms, a pre-made map for MiniWorld with accessible code in Thonny. There are still a few errors in the code that will be delved into later in this text, but first I will explain what works and how it was coded. 
The first item that was coded was the "duckie" object. MiniWorld comes pre-loaded with a duckie mesh. There are actually few basic shapes in MiniWorld, with them mainly being the box, ball, and key, but what makes MiniWorld so customizable in its item variety is the ability to assign meshes to these shapes, which unlocks an infinite number of possibilities. The code to assign a normal box the duckie mesh looks like this: self.box = self.place_entity( MeshEnt(
          mesh_name='duckie', #creates the duckie object
          height=.5) 
First, the box is defined after being imported from the entity code (also pre-loaded onto MiniWorld) and then instead of the box being given a color, it is given a mesh entity, or MeshEnt as it is written in Python. The MeshEnt command transfers the mesh file into the Python code and gives the box a skin overlay that makes it appear as a duck. The height of the duck is also editable with the chosen height being derivative of a real life rubber duckie. 

The rest of the basic objects have very similar code to eachother. "self.box = self.place_entity(
    Box(color=('green'),
          )" 
Simply put, the shape, be it box, ball, or key, is brought in from the entity code, then it is given color. 

The next object was helpful in practicing with textures and coordinates in a 3D plane. The window appears as a PNG of a window on a flat rectangle inside of the four rooms of the maze, what makes it different from the other objects is that it hovers above the ground and is always in the same place. 
It's code appears as such:  "self.entities.append(ImageFrame(
        pos=[3, 2, 6],
        dir=math.pi/2,
        width=1.8,
        tex_name='window'
        ))"
Much like MeshEnt, ImageFrame is another defined entity that communicates with other code to draw an object from a file, this one coming from the texture file. pos is short for position and the three coordinates given place the window close to a wall so that is always visible when you are in the same room with it. The position is definable for all objects in MiniWorld but I chose to leave the other objects in FourRooms random so that the game can have some superficial challenge. The code extracts the PNG from the texture file using the command "tex_name" and then writing the name of the PNG, in this case it was "window". 