## Welcome to the Team Elders wiki!

# Finding neurons in very large, time-series image datasets. 

The details are given in the below link:
http://neurofinder.codeneuro.org/

This can best be described as object-finding or image segmentation, where the goal is to design a model whose output is the coordinates to regions of interest in an image. There’s no discrete label; rather, your model needs to learn segments in a continuous two-dimensional plane; relevant information to learning these segments, however, may be strewn over a third dimension of time. This makes for a very high-dimensional, large-scale problem: the data are height-by-width-by-time, and your model needs to learn a height-by-width mapping of pixels, where each pixel is either part of a neuron, or isn’t. Each folder of training and testing images is a single plane, and the images are numbered according to their temporal ordering. The neurons in the images will “flicker” on and off, as calcium (Ca 2+ ) is added, activating the action potential gates. We’ll have to use this information in order to locate the neurons and segment them out from the surrounding