YouTube video link: https://www.youtube.com/watch?v=Gfm1zTIp8BU

GMC topic: https://forum.yoyogames.com/index.php?threads/making-a-3d-path-system.85967/

GameMaker's path system is very useful, but it has a severe limitation if you want to use it for 3D games; it only works in two dimensions.
In this video I show you how you can recreate the built-in path system, and then extend it to work in any number of dimensions (though, I'm not sure why you'd need more than three).

It starts with the basics of quadratic interpolation, showing how it is the same as doing two levels of linear interpolation. Then it shows how to create a functional struct that will contain the entire path system.

One thing everyone who's ever tried making a custom quadratic interpolation path system will be familiar with, is that a point following the resulting path at a constant path speed will not actually move at a constant speed. Instead, it will speed up and slow down at different points in the path. This is courtesy of how quadratic interpolation works, and it's a suprisingly difficult problem to solve mathematically.
In the video I will show you an alternative way of solving this, by precalculating the curve of each segment of the path and mapping the path position to the actual distance travelled, and then searching for the correct segment when reading from the path. Some preprocessing is required, but it's a pretty good approximation.

Finally, it'll show how you can toggle between smooth and straight paths than can be either open-ended or closed.

The code for the path system has been cleaned up a bit after the video ends, and I've made a little demo with a minecart following a track, which you can download from the header of this post.

Feedback is always appreciated!
