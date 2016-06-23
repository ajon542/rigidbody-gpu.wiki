Welcome to my blog for this project! I will be providing weekly updates outlining my progress. This will contain many thoughts, achievements, failures and next steps - hopefully in accordance with the project plan. However, the project plan may change as I unravel the interesting topic of GPGPU.

#### June 20-26
This week I spent little time on this project as I have been bogged down looking into memory leak issues on another project. Additionally, hackerrank invited me to try a challenge that only 50 or so people have attempted. I found this to be quite interesting. The challenge is here: https://www.hackerrank.com/challenges/lazy-white-falcon

Initially, my implementation was based around an unrooted tree, performing a breadth-first-search for each query. Node value modifications were constant time since a map was kept to link each node to its identifier. On a 20000 node tree, my algorithm solved the problem in 24 seconds. This was much slower than the expected time of 3 seconds. After thinking about the path finding, I realized that a path could be found by finding the common ancestor of both nodes. This first involved turning the unrooted tree into a rooted tree which would be a one time conversion at the start. This is quite simple, just choose a node and breadth-first-search through, keeping track of the parent nodes. Now that each node knows of their parent, it is simple to find the common ancestor. With this method, the 20000 node problem was solved in 4 seconds. You can find the implementation so far at: https://github.com/ajon542/LazyWhiteFalcon

This however, is still not good enough for some of the larger test cases of 100000. This leads me to believe there is a more optimal algorithm that has a possible constant time query. Now I just need to think of it...

#### June 13-19
All weekend I worked on a programming challenge so I'm all programmed out. The specification for the programming challenge was private on hacker rank but for the most part was pretty straight forward. My initial implementation passed 5/10 of the assigned tests and the tests were hidden. There were a few ideas that I tried out based on some misunderstanding of the spec. None of these alternate ideas worked as well as I thought they may. There was only one further breakthrough that I had around midday on Sunday which allowed my program to pass 6/10 test cases. Overall, I enjoyed the challenge, though I'd definitely like to get some clarification and have the chance to improve the solution.

#### June 6-12
This week is going to be continuing with the lecture on the MIT OCW website for physics. They give a good description of the formulas along with plenty of insights into the history, derivations and applications.

By Tuesday I finally implemented the orientation integration example. The example now allows you to apply a force to a cube (and theoretically any other rigid body) at a given point and have that object rotate based on the inertia tensor. In order to get to this point, I needed to implement a number of methods including converting a quaternion to a rotation matrix, calculating the inverse of a matrix, multiplication of two quaternions and adding a vector3 to a quaternion. Once all these had been implemented it was pretty straight forward to integrate the rigid body orientation.

Quaternion multiplication seemed a little bit more involved than I first thought it would be. However, after brushing up on the mathematics of complex numbers, it all seems to make sense and I was able to derive the long formula seen in the compute shader. If we have quaternions q1 = (x1, y1, z1, w1) and q2 = (x2, y2, z2, w2) which are repesented as a linear combination of imaginary numbers i,j and k such that:

`q1 = (x1i + y1j + z1k + w1);`

`q2 = (x2i + y2j + z2k + w2);`

Then:

`q1 * q2 = (x1i + y1j + z1k + w1) * (x2i + y2j + z2k + w2);`

Applying the rules of complex numbers, the equation can be reduced to:

`result.w = w1*w2 - x1*x2 - y1*y2 - z1*z2;`

`result.i = w1*x2 + x1*w2 + y1*z2 - z1*y2;`

`result.j = w1*y2 + y1*w2 + z1*x2 - x1*z2;`

`result.k = w1*z2 + z1*w2 + x1*y2 - y1*x2;`

#### May 30-June 5
This week is going to be dedicated to refreshing my memory on 3 chapters in the book "Mathematics for Game Developers". The 3 chapters are:
- Vector Calculus (limits, differentiation and integration)
- Basic Physics (movement, force, momentum and energy)
- Advanced Physics (angular movement, oscillations, center of mass and angular forces)

The first thing I tackled was starting off having the acceleration as a constant value. You can integrate this function to get the equation of the velocity as a function of time. You can integrate further to get the equation of the position as a function of time. At this point you can construct a matrix representing the three equations to handle 3D vectors.

Wednesday and Thursday were pretty much a write-off as I was bogged down at work. I spent about 12 hours on Wednesday investigating why one of the distortion shaders was not running on target. It was fine in the Unity editor and standalone build. However, on target, the grab texture only contained the clear color. The part of the shader that seemed to be causing the issue was the blend mode: "One Zero" versus what seemed to be working, the "SrcAlpha OneMinusSrcAlpha". From the Unity documentation, the generated color is multiplied by the SrcFactor, and the current color on screen is multiplied by the DstFactor. My understanding is that we can generate any color we want from any combination of textures and this will be multiplied by the SrcFactor. The current color on screen will be multiplied by the DstFactor. Since blending happens after the pixel shader, my assumption is that the grab texture is given to the pixel prior to these factors taking effect. We can then sample the grab texture and pass the color on to be multiplied by the SrcFactor. Even if it the grab texture was affected by the blend mode "Zero" somehow, it doesn't explain why it contained the clear color and rather than black.

Back to the GPU simulation. I have been accumulating a number of shaders that I have been working on and playing around with so I decided to add a number of sample scenes to the project (Grab Pass Distortion shader and a Mesh Explode geometry shader). These shaders are unrelated to the project but will come in handy for future reference.

#### May 23-29
The Unity project contained a number of scenes and files which were poorly named mainly due to prototyping and experimentation in the first two weeks. These are now cleaned up and the project structure makes a little more sense.

The particle position is already demonstrated on the GPU, next up is the rotation. In order to understand the rotation formula completely (again), I return to my "Game Physics Engine Development" book by Ian Millington to refresh my memory. 

The first part of the chapter covers torque. I worked through a couple of example on paper of applying a force at a particular point on an object and making sure the answer made sense. The easiest way to demonstrate this was assuming the object was a cube of scale (1, 1, 1) with the its center of mass at (0, 0, 0). If we apply a force of (0, 0, 1) at point (0, 1, -1), you would expect the cube to rotate about the x-axis. That is exactly what we get, the torque is (1, 0, 0). Now if you applied the same force at point (0, -1, -1), you would expect the cube to rotate about the x-axis in the opposite direction. The torque is (-1, 0, 0) as expected. You can continue the logic to see how the cube rotates around all axes when applying forces at different points on the cube.

The second part of the chapter covers the moment of inertia and how to calculate the inertia tensor, or "mass matrix". I'm not going to spend much time on the details of the calculations here but it is quite interesting. The appendix references a number of inertia tensors for common shapes which will be used as a basis for the calculations. The moment of inertia section closes up by covering a subtle issue that needs to be resolved. Basically, the issue is what coordinate system is the torque expressed in - object or world. The inertia tensor is defined in terms of object coordinates but we want express the torque in world coordinates. That means the inertia tensor must be converted to world coordinates. Again, not going to go through the math involved but it might be worth thinking about why this is done in world coordinates and not in object coordinates. At first glance it looks like many of the equations operate in world coordinates and it would be easier to transform one inertia tensor to world coordinates rather than everything else to object coordinates.

The last part of the chapter touches on something that I was thinking about all along. That is, how does it all fit together. D'Alembert's principle allows us to accumulate any number of forces into a single force which we can then apply. Essentially, the effect of the single accumulated force is identical to the effect of all component forces. In addition to this, we can also accumulate all the torques. From here we can calculate the linear acceleration from the accumulated forces, and the angular acceleration from the accumulated torques to provide. This provides the new position and orientation of the rigidbody. That pretty much sums up the chapter so I'm going to let that sink in for the night.

Considering how interesting some of the math is, especially the rigidbody rotation parts, I have decided I want to spend another week or so just learning all the related formulas and some of their origins. It's all well and good trying to implement the formulas on the GPU but I want to have a good understanding of each.

Have a great weekend, I'm off to Nashville!

#### May 16-22
This week started off with investigating the debugging of DirectX 11 shaders with Visual Studio. I found out quickly that you cannot debug compute shaders. The example on their website was pretty straight forward and I was able to hit a break point in the shader however, I was unable to step through the code and many of the variables were null. Attaching the debugger was hit and miss, for some vertex shaders it would not attach and others it would. Maybe the one it attached to was the custom one written by me? Not sure, there were multiple vertex and fragment shaders in what is called the "Graphics Pixel History" and none of their names were familiar (VS-973 or PS-502). The entire process is a little confusing at the moment.

One interesting part of the debugging that I found a little more useful was the Frame Analysis feature. This feature includes the running time of every draw call made and where it was spending that time. This could definitely be useful in optimizing shaders down the line.

I managed to meet one of the goals set for this week to implement a simple particle physics example using compute shaders. The example uses a compute buffer full of particles. The particle structure is almost identical to what I used in the Cyclone physics engine port. The particle is integrated and the resulting information processed in Unity to generate the new position of the objects. This information should be kept on the GPU to maximize performance when the number of particles grow.

During the week I have been working on an additional task to provide some sort of post-processing shader to create the effect of looking through glass. We essentially have a scene full of many many objects and we want to add a screen effect over the top of a portion of the screen. For the most part the shader has been provided as-is and the task I am faced with is integrating it in a nice way to the Unity engine and making it easy for the artist and game developer to utilize in their game. Initially, a render to texture was attempted but this incurred much confusion in trying to get the texture coordinated matched up. The next idea was to try something called a "grab pass". This essentially grabs a texture of what is rendered behind a particular object. Almost exactly what we need here.

I finally had a chance to start thinking about the task at hand again and managed to set up a scene that contained numerous balls, much like the scene created before except that every particle was integrated on the GPU. The data was then copied back to the CPU where each ball game object was updated with the value. The scene that was set up contained a number of sphere game objects representing balls. All collision detection was turned off. The CPU tests were run using the stock Unity rigid body and the GPU tests were run using the simple particle physics integrator that I had written. Here is an overview of the basic tests I had run:

| Ball Count 	|  CPU FPS 	| GPU FPS |
|---	|---	|---	|---	|
| 1000  	|  60 	|  60 	| 
| 5000  	|  60 	|  57 	|
| 10000  	|  24 	|  30 	| 
| 20000  	|   7	|  14 	|
| 30000  	|   5	|  10 	| 
| 40000  	|   5	|   8	| 

Most of the time was obviously spent copying the data to CPU. This needed to be resolved. The first idea that I had to get around this was to generate the vertices from each of the particle positions in a geometry shader. We could pass the particle data into the shader and just start generating vertices. However, there is one limitation on the geometry shaders in that they can only generate a maximum of 32 vertices. How are we going to generate many thousands of vertices?

The second idea that I came up with was to generate a temporary mesh with the required number of vertices. This mesh would be sent to the vertex shader but not rendered. This way the geometry shader will be run many more times and we will be able to generate all the required geometry. This idea sounds like it would be feasible for a simulation only as I can't think of a way to be able to texture all the spheres etc.

The last part of the weekend was spent going over the shader lab documentation for the stencil buffer and trying to figure out exactly how it works.

#### May 9-15
For the first week of the project I made some good progress reading up on compute shaders managing to implement Conway’s Game of Life. Without going into too much detail, I implemented the game on the CPU a couple of months back and ran into performance issues as the texture size started to get into the 1024x1024 range. I was learning javascript and NodeJS at the time so my lack of knowledge may have had some impact on performance too. Implementing the same algorithm with the compute shaders I was able to process texture sizes upwards of 8192x8192 relatively quickly.

During the week I ran into multiple bugs which required some basic debugging techniques and got a good feel for developing compute shader programs. Additionally, I spent some time trying to optimize the shaders, though the only major breakthrough I had was changing the numthreads attribute.

    // From:
    [numthreads(32,32,1)]
    void CSMain (uint2 id : SV_DispatchThreadID)

    // To:
    [numthreads(8,8,1)]
    void CSMain (uint2 id : SV_DispatchThreadID)

This gave a substantial performance increase as indicated by the Unity GPU profiler tool. However, I need to do a bit more research on GPU behavior to understand what caused this performance increase.

The final day of the week was spent implementing a simple physics example using stock unity collision detection and rigid body physics. The scene was set such that 5000 spheres were dropped onto a plane while pushing the limits with up to 10000 spheres. As expected, the dropped considerably. I added a cube along with a drag-and-drop script that could be moved around the scene, interacting with the spheres. The balls need to have to be constrained from falling outside the allocated region of the plane.

Starting to think about the goals for next week and I can definitely see the need for some more advanced debugging techniques. Being able to attach a debugger and see the value of shader variables would be a huge plus but I have no idea if this is currently possible, especially with Unity being in the middle.

http://docs.unity3d.com/Manual/SL-DebuggingD3D11ShadersWithVS.html
This seemed promising until it prompted me to either install Internet Explorer 11 or Windows 8. May be able to run it at home on my Windows 8 box.

Another goal for next week would be to set up a simple particle physics example on the GPU. I could attempt to utilize some of the work I have already done when porting the Cyclone physics engine from C++ to C#. Ballistic.cs might be a good starting point for a simple example.