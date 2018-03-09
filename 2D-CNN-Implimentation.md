# Sigma RCN

## Why Sigma?
The images in the data set is all added together, Because if a neuron sparks up the the value of the pixels would be high compared to other pixels

## RCN
Trained an RCN to the regions provided by the dataset as a square bounding box

## What happens after that?
Once the network has the square bounding box we take the centroid of the square and draw a circle and that will be taken as the neuron.

### Disadvantages
Unlike the NMF this will only be able to get the a circle and would miss out some neuron